This example is used to remove duplicate rows from listen_mbid_mapping:

First create a temp table:

    CREATE TABLE tmp_duplicate_recording_mbids AS
          SELECT recording_mbid
                       FROM listen_mbid_mapping
                     EXCEPT ALL
                     SELECT DISTINCT recording_mbid
                       FROM listen_mbid_mapping
                  ;

Now delete items that are duplicate:

    DELETE FROM listen_mbid_mapping
          WHERE id IN (
                 SELECT id FROM (
                          SELECT l.recording_mbid
                               , last_updated
                               , id
                               , ROW_NUMBER() OVER(PARTITION BY l.recording_mbid ORDER BY last_updated DESC) AS row
                            FROM listen_mbid_mapping l
                            JOIN tmp_duplicate_recording_mbids t
                              ON t.recording_mbid = l.recording_mbid
                        GROUP BY t.recording_mbid, last_updated, id
                               ) AS innr
                  WHERE row > 1
                  );
