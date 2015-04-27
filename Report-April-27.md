Bugs:
1. Bug in how I was measuring IGD. I was measuring normalized value of the objectives, when I had to use the raw scores

2. Found a bug in Dr. Chiang's code (which he acknowledged)

3. Bugs in DTLZX implementation of JMOO code (Joe acknowledged)

Note: I am still not sure about the layered reference point scheme of the NSGA3

* Values in the Paper column are the worst values (table III)

| Models_objectives | Paper       | myImplementation | Models_objectives | Paper       | myImplementation |
|-------------------|-------------|------------------|-------------------|-------------|------------------|
| DTLZ1_3           | 4.88x10^-3  | 2x10^-2          | DTLZ3_8           | 9.649x10^-2 | 7.9x10-2         |
| DTLZ1_5           | 1.979x10^-3 | 4x10^-3          | DTLZ3_10          | 2.083x10^-2 | 0.53             |
| DTLZ1_8           | 8.721x10^-3 | 8x10^-2          | DTLZ3_15          | 4.195x10^-2 | 8x10-3           |
| DTLZ1_10          | 6.689x10^-3 | 3x10^-2          | DTLZ4_3           | 4.286x10^-2 | 0.53             |
| DTLZ1_15          | 1.123x10^-2 | 0.26             | DTLZ4_5           | 1.721x10^-2 | 8x10^-3          |
| DTLZ2_3           | 2.114x10^-3 | 1.7x10^-3        | DTLZ4_8           | 6.051x10^-2 | 7x10^-2          |
| DTLZ2_5           | 5.862x10^-3 | 6.9x10^-3        | DTLZ4_10          | 1.076x10^-2 | 6x10^-2          |
| DTLZ2_8           | 1.811x10^-2 | 8x10^-2          | DTLZ4_15          | 1.073       | 0.841            |
| DTLZ2_10          | 1.697x10^-2 | 0.307            |                   |             |                  |
| DTLZ2_15          | 2.114x10^-2 | 0.24             |                   |             |                  |
| DTLZ3_3           | 6.665x10^-3 | 6x10^-3          |                   |             |                  |
| DTLZ3_5           | 1.196x10^-2 | 4x10^-2          |                   |             |                  |

Scores of my implementation would improve but the code is till running and it would take insane amount of time(days) to complete.