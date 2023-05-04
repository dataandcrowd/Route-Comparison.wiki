## Performance Comparison
We discovered that **OSM** had the highest accuracy to GPS data at 56.8%, followed by Mapbox and Google at 55.3% and 51.3%, respectively. 
The point here is that the differences between algorithms are minor, but the figures vary significantly according to the standard deviation.

```
  mean_osm sd_osm mean_mapbox sd_mapbox mean_google sd_google
     0.568  0.281       0.553     0.284       0.513     0.281
```
<br><br>

Here is what you can see when you distinguish the above result by gender (0 = boy, 1 = girl):

```
  Gender mean_osm mean_mapbox mean_google
1      0    0.608       0.592       0.544
2      1    0.540       0.527       0.491
```
<br><br>

and by SIMD Quintile (1: More Deprived, 5: Less Deprived):

```
  SIMDQ mean_osm mean_mapbox mean_google
1     1    0.499       0.467       0.491
2     2    0.546       0.526       0.505
3     3    0.592       0.589       0.529
4     4    0.619       0.612       0.538
5     5    0.553       0.535       0.501
```


