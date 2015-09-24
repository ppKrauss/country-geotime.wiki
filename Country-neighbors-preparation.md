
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
Produced a wrong (incomplete lists) map: see [xx](xx)

