This creates a table off all artists that have a known origin country:

```
SELECT * INTO artist_country FROM (  
    (SELECT artist.gid AS artist,
            area.gid AS area 
       FROM artist
       JOIN area ON artist.area = area.id
      WHERE area.type = 1)
    UNION
    (SELECT artist.gid AS artist,
            area.gid AS area 
       FROM artist
       JOIN area_containment ac ON artist.area = ac.descendant
       JOIN area ON ac.parent = area.id
      WHERE area.type = 1) 
    ) AS alias; 
```