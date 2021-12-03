In order to remove accented characters, spaces and only keep word-characters, use the following:

    SELECT lower(regexp_replace(unaccent('_Föhrist   新字体' COLLATE musicbrainz.musicbrainz), '[^[:alnum:]]+', '', 'g'));

which yields:

    fohrist新字体

As desired.