Invalidate all MBID mapping items for a user and a given timestamp (2021 in this example):

    UPDATE mbid_mapping
       SET last_updated = '1970-01-01'
     WHERE recording_msid::TEXT IN (
            SELECT data->'track_metadata'->'additional_info'->>'recording_msid'
              FROM listen
              JOIN mbid_mapping
                ON data->'track_metadata'->'additional_info'->>'recording_msid' = recording_msid::TEXT
             WHERE user_name = 'alastairp'
               AND listened_at > 1609459200
               AND match_type = 'no_match'
           )
       ;
