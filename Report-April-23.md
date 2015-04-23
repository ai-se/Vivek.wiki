NSGA3 debugging still in progress. The IGD values that I get is orders of magnitude more than the values reported in the paper.

| Models_objectives | Paper       | myImplementation | Models_objectives | Paper       | myImplementation |
|-------------------|-------------|------------------|-------------------|-------------|------------------|
| DTLZ1_3           | 4.88x10^-3  | 2.084            | DTLZ3_8           | 9.649x10^-2 | 0.63             |
| DTLZ1_5           | 1.979x10^-3 | 0.193            | DTLZ3_10          | 2.083x10^-2 | 0.795            |
| DTLZ1_8           | 8.721x10^-3 | 0.27             | DTLZ3_15          | 4.195x10^-2 | 0.897            |
| DTLZ1_10          | 6.689x10^-3 | 0.351            | DTLZ4_3           | 4.286x10^-2 | 1.16             |
| DTLZ1_15          | 1.123x10^-2 | 0.379            | DTLZ4_5           | 1.721x10^-2 | 0.879            |
| DTLZ2_3           | 2.114x10^-3 | 0.701            | DTLZ4_8           | 6.051x10^-2 | 0.85             |
| DTLZ2_5           | 5.862x10^-3 | 0.59             | DTLZ4_10          | 1.076x10^-2 | 1.28             |
| DTLZ2_8           | 1.811x10^-2 | 0.72             | DTLZ4_15          | 1.073       | 0.841            |
| DTLZ2_10          | 1.697x10^-2 | 0.719            |                   |             |                  |
| DTLZ2_15          | 2.114x10^-2 | 0.857            |                   |             |                  |
| DTLZ3_3           | 6.665x10^-3 | 1.8              |                   |             |                  |
| DTLZ3_5           | 1.196x10^-2 | 0.55             |                   |             |                  |


```
def IGD(approximation_points, original_points):
    summ = 0
    for o in original_points:
        min_distance = 1e32
        for a in approximation_points:
            min_distance = min(min_distance, euclidean_distance(o, a))
        summ += min_distance
    return summ/len(original_points)
```