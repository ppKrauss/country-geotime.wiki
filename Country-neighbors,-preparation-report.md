Natural Earth have free [vector  map data at 1:10m](http://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/), with contry polygions and contry-codes: [ne_10m_admin_0_countries.zip](http://www.naturalearthdata.com/http//www.naturalearthdata.com/download/10m/cultural/ne_10m_admin_0_countries.zip). After download and analysis with "first try", we discover that is not so good about topology, and we can't to use `ST_Touches()` as planed (for a rigorous derivation from the semantic definition)... An equivalent but no so reliable technic to extract neighbors information is the  `ST_dwithin()` function, which  led us to sucess in the "second try".

## First try

```sql
SELECT 
    m.iso_a2 AS ref_country, array_agg(scan.iso_a2) AS neighbor_list 
FROM mundi AS m INNER JOIN mundi AS scan 
     ON (m.geom && scan.geom) AND ST_Touches(m.geom, scan.geom)
WHERE m.gid>scan.gid
GROUP BY 1
ORDER BY 1
```
Produced a wrong (incomplete lists) map: see [data/neighbor_list-try1.csv](https://github.com/ppKrauss/country-geotime/blob/master/data/neighbor_list-try1.csv)

## Second try

A "not so reliable" technic to extract neighbors information is the  `ST_dwithin()` function. Testing the minimal and maximal reliable parameter (100 to 1000), we found that the map have reliable "interpreted topology".

```sql
  SELECT ref_country, array_agg(neighbor) AS neighbor_list
  FROM (
    SELECT DISTINCT
        m.iso_a2 AS ref_country, scan.iso_a2 AS neighbor
    FROM mundi AS m INNER JOIN mundi AS scan
         ON ST_dwithin(m.geog, scan.geog, 100)
    WHERE m.gid > scan.gid
    ORDER BY 1, 2
  ) source
  GROUP BY ref_country
  ```
This query is not fast, need somo hours to run. See *raw result* [data/neighbor_list-try2.csv](https://github.com/ppKrauss/country-geotime/blob/master/data/neighbor_list-try2.csv).

## ... preparing the third try
There are problems with France (mixed with "French Departments and Territories in the Indian Ocean"?) and others, so, three possibilities: 1) the polygon is with a position or delimitation bug; 2) more than one polygon was classified with the same `iso_a2`;  3) the polygon is not a simple and convex polygon, is a multipolygon.  We can ignore the first  hypothesis, and the other two  can be checked by the following single query:
```sql
SELECT  iso_a2 AS ref_country, 
        array_agg(ST_GeometryType(geom)) as type, 
        count(geom) as n_polygons 
FROM mundi
GROUP BY 1
```

## format and join
...