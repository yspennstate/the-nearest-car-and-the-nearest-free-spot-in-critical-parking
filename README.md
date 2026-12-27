# The nearest car and the nearest free spot in critical parking

[Paper (PDF)](paper/main.pdf)

Zenodo: [doi:10.5281/zenodo.25627203](https://doi.org/10.5281/zenodo.25627203) (all versions).

Yitzchak Shmalo

In the critical parking model every site of Z^d has a car or a parking spot, each with probability 1/2. The cars move as independent
simple random walks and park in the first free spot they find. Damron, Gravner, Junge, Lyu and Sivakoff
([Parking on transitive unimodular graphs](https://doi.org/10.1214/18-AAP1443), Open Question 3) asked whether the probability that the
origin is closer to a free spot than to a driving car tends to 0. Bou-Rabee and Panagiotis ([arXiv:2609.02820](https://arxiv.org/abs/2609.02820))
proved this for d ≤ 3, and found sparse initial laws for which it fails when d ≥ 5.

- For d = 4 the probability tends to 0. This holds for all nonconstant independent integer-valued initial laws of mean zero with an
  exponential moment.
- For d ≥ 5 it does not tend to 0 in the parking model, nor for any such law whose lower tail is thinner than every exponential.
- For d ≥ 5 there are other such laws for which it tends to 0 along a sequence of times.

The second half of the question, the rate of convergence, stays open.

The paper is `paper/main.pdf`, with source `paper/main.tex`.
