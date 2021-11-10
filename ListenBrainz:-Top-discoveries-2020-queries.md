For 2020, I used the following queries that created temp tables in our timescale DB:

Steps:
1. Find all of the tracks listened to in 2020.
2. For each of these tracks find when it was firsts listened to
3. If the listen is in 2020, save it.

# Queries

Find all the tracks listened to in 2020 and insert into `first_listened_2020`:

    select s.recording_msid, s.recording_name, s.artist_name, s.user_name, s.listened_at as first_listened_at
      into first_listened_2020
      from (
            select data->'track_metadata'->'additional_info'->>'recording_msid' AS recording_msid,
                   track_name AS recording_name,
                   data->'track_metadata'->>'artist_name' AS artist_name,
                   user_name,
                   listened_at,
                   ROW_NUMBER() OVER(PARTITION BY data->'track_metadata'->'additional_info'->>'recording_msid'
                                     ORDER BY listened_at) AS row
                from listen
               where data->'track_metadata'->'additional_info'->>'recording_msid' in (
                        select distinct data->'track_metadata'->'additional_info'->>'recording_msid' AS recording_msid
                                   from listen
                                  where extract(year from to_timestamp(listened_at)) = 2020
                        )
            group by recording_msid, listened_at, user_name, recording_name, artist_name
           ) as s
       where row = 1 and listened_at >= 1577836800

Now calculate listen counts for the track in the new table and insert into `first_listened_2020_count:

      select data->'track_metadata'->'additional_info'->>'recording_msid' AS recording_msid,
             l.user_name,
             count(listened_at) as listen_count
        into first_listened_2020_count
        from listen l
        join first_listened_2020 fl
          on fl.recording_msid = data->'track_metadata'->'additional_info'->>'recording_msid'
       where listened_at >= 1577836800
    group by data->'track_metadata'->'additional_info'->>'recording_msid', l.user_name;

Finally combine the two into results that can be queried by troi:

    SELECT f.recording_msid
         , recording_name
         , artist_name AS artist_credit_name
         , first_listened_at
         , listen_count
         , f.user_name
      INTO first_listened_2020_complete 
      FROM first_listened_2020 f 
      JOIN first_listened_2020_count c
        ON f.recording_msid = c.recording_msid 
       AND f.user_name = c.user_name 
     WHERE listen_count > 1;

