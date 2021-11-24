Query to find all the users who have listened to a particular MBID:

      SELECT user_name, count(*) AS cnt
        FROM listen
        JOIN mbid_mapping m
          ON data->'track_metadata'->'additional_info'->>'recording_msid' = m.recording_msid::TEXT
       WHERE recording_mbid = :mbid
         AND listened_at >= :timestamp
    GROUP BY user_name
    ORDER BY cnt DESC
