
## Did the children take the shortest path to school?
The identified GPS tracks and shortest routes were compared using Google API, Mapbox API, and OSRM API. If the two routes do not overlap, the error rate is 100%, whereas if they perfectly match, the difference is 0%. 

In Figure (below), only 11%, 8%, and 4.9% of the 227 children in the Mapbox, Google, and OSRM trip results, respectively, took the shortest path to school (<10%). Relaxing the error to 30%, more than a quarter of the participants took the shortest path from all navigation services but some variation was seen in between. 

![Error](https://user-images.githubusercontent.com/25252172/236171823-8a5334e2-d248-4ff1-8aba-4271072636ab.jpg)
![Error1](https://user-images.githubusercontent.com/25252172/236174180-ad499014-e44c-440c-a70d-3a593efdaa01.jpg)
![Error2](https://user-images.githubusercontent.com/25252172/236173959-d8753d5e-b465-4643-9615-095e53ba5f52.jpg)

## Any relationship with socioeconomic indicators?
**Kruskal–Wallis one-way analysis of variance**

| Gender        | Navigation | H (or χ2) | P-value |
|---------------|------------|-----------|---------|
| Boys vs Girls | Mapbox     | 3.33      | 0.06    |
|               | Google     | 2.42      | 0.12    |
|               | OSM        | 0.927     | 0.33    |
| SIMD          | Mapbox     | 6.69      | 0.15    |
|               | Google     | 1.49      | 0.82    |
|               | OSM        | 2.36      | 0.67    |
