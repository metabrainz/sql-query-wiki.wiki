    SELECT recording_mbid
         , array_agg(tag) AS tags
      INTO mapping.recording_tags
      FROM (
          SELECT r.gid AS recording_mbid
               , lower(regexp_replace(unaccent(tg.name COLLATE musicbrainz.musicbrainz), '[^[:alnum:]]+', '', 'g')) AS tag
            FROM recording r
            JOIN track t
              ON t.recording = r.id
            JOIN medium m
              ON t.medium = m.id
            JOIN release rl
              ON m.release = rl.id
            JOIN release_tag rlt
              ON rl.id = rlt.release
            JOIN tag tg
              ON rlt.tag = tg.id
           WHERE rlt.count > 0
        GROUP BY r.gid, tg.name
     UNION
          SELECT r.gid AS recording_mbid
               , lower(regexp_replace(unaccent(tg.name COLLATE musicbrainz.musicbrainz), '[^[:alnum:]]+', '', 'g')) AS tag
            FROM recording r
            JOIN track t
              ON t.recording = r.id
            JOIN medium m
              ON t.medium = m.id
            JOIN release rl
              ON m.release = rl.id
            JOIN release_group rg
              ON rl.release_group = rg.id
            JOIN release_group_tag rlgt
              ON rg.id = rlgt.release_group
            JOIN tag tg
              ON rlgt.tag = tg.id
           WHERE rlgt.count > 0
        GROUP BY r.gid, tg.name
           ) AS sub
      GROUP BY recording_mbid
                 ;




