## 1. Comparison between OSM, Mapbox, and Google: Statistics
We discovered that **OSM** had the highest accuracy to GPS data at 56.8%, followed by Mapbox and Google at 55.3% and 51.3%, respectively. 
The point here is that the differences between algorithms are minor, but the figures vary significantly according to the standard deviation.

```
  mean_osm sd_osm mean_mapbox sd_mapbox mean_google sd_google
     0.568  0.281       0.553     0.284       0.513     0.281
```
<img src="https://user-images.githubusercontent.com/25252172/236195524-179c3f34-0f59-43ab-9873-ac27c285c482.jpg" width="500" height="400">

<br><br>

Here is what you can see when you distinguish the above result by gender (0 = boy, 1 = girl):

```
  Gender mean_osm mean_mapbox mean_google     n
1      0    0.608       0.592       0.544    97
2      1    0.540       0.527       0.491   128
```
<img src="https://user-images.githubusercontent.com/25252172/236196904-6286b481-ec04-4c1c-846d-42c3ae6cc2e3.jpg" width="600" height="400">


and by SIMD Quintile (1: More Deprived, 5: Less Deprived):

```
  SIMDQ mean_osm mean_mapbox mean_google     n
1     1    0.499       0.467       0.491    19
2     2    0.546       0.526       0.505    37
3     3    0.592       0.589       0.529    38
4     4    0.619       0.612       0.538    53
5     5    0.553       0.535       0.501    78
```

and a combo of Gender and SIMDQ (Mean Accuracy):

```
   SIMDQ Gender Mapbox Google osm     n
 1     1      0  0.487  0.468 0.569   9
 2     1      1  0.45   0.512 0.437  10
 3     2      0  0.617  0.57  0.664  12
 4     2      1  0.483  0.474 0.489  25
 5     3      0  0.585  0.615 0.606  15
 6     3      1  0.591  0.473 0.583  23
 7     4      0  0.588  0.453 0.570  23
 8     4      1  0.629  0.604 0.657  30
 9     5      0  0.613  0.582 0.624  38
10     5      1  0.460  0.424 0.485  40
```

<br><br>

We used Kruskal-Wallis statistics to see if there were any statistical differences between algorithms. We used K-W because the data did not conform to the normal distribution assumption. The p-value is higher than 0.05, indicating that there is no statistical difference between the methods.

```
  .y.         n statistic    df      p method        
1 perform   675      4.99     2 0.0824 Kruskal-Wallis
```

## 2. Do we see any individual effects that wasn't captured by the group effect (i.e. ecological fallacy issue)?
However, we used another method to check what the figures look like. 

`difference index = abs(per_osm - per_mapbox) + abs(per_osm - per_google) + abs(per_mapbox - per_google)`

If the numbers are 0, that means there is no difference between algorithms. <br>
If the numbers are above 0.2 or way higher (>1.0), that means there is a significant difference between methods.

Among the 227 participants, 66 had journeys with less than 0.1, meaning that no difference was identified between methods. For the others, there were apparent differences from one or two methods. Following a face validation we found the reasons as:

:bulb:: Home location distance error <br>
:bulb:: Went into the other gate (rear) <br>
:bulb:: Taking more or less turns at corners <br>
:bulb:: Choosing a different road <br>

