# ⚽ Bundesliga Transfer Network

A network analysis of player transfers **between German Bundesliga clubs from 1992 to 2022**.
Clubs are nodes and transfers between them are edges. The project measures which clubs sit at the centre of the domestic transfer market, and checks whether the network's structure differs from what random chance would produce.

![Bundesliga transfer network](images/transfer_network.png)

*Node size shows the number of clubs a team traded players with (degree); edge width shows how many transfers happened between the two clubs.*

---

## 📁 Repository contents

| File | Description |
|---|---|
| `bundesliga_network.ipynb` | Jupyter notebook with the full analysis: data preparation, network construction, visualisation, centrality measures and comparison with random graph models |
| `1-bundesliga.csv` | Transfer records for Bundesliga clubs, seasons 1992/93 – 2022/23 (~14,000 rows) |
| `images/` | Plots exported from the notebook, used in this README |
| `LICENSE` | MIT License |

### Dataset

Each row in `1-bundesliga.csv` is one transfer involving a Bundesliga club:

| Column | Meaning |
|---|---|
| `club_name` | Bundesliga club making the transfer |
| `player_name`, `age`, `position` | The player |
| `club_involved_name` | The other club in the deal |
| `fee`, `fee_cleaned` | Transfer fee (raw text and in € millions) |
| `transfer_movement` | `in` or `out` |
| `transfer_period` | `Summer` or `Winter` window |
| `league_name`, `year`, `season`, `country` | Context |

The data covers **44 clubs** that played in the Bundesliga at some point between 1992 and 2022.

---

## 🔬 Methodology

1. **Data transformation.** Only transfers where *both* clubs appear in the dataset as Bundesliga clubs are kept, so the network shows German top-flight clubs trading with each other. Each club gets a numeric ID, and transfers are aggregated into an edge list where `weight` = number of transfers between two clubs.
2. **Network construction.** An undirected, weighted graph is built with `networkx`.
   - **44 nodes**, **391 edges**, average degree **≈ 17.8**
3. **Visualisation.** Fruchterman–Reingold layout, with and without degree- and weight-based sizing.
4. **Centrality measures.**
   - *Degree centrality*: how many different clubs a team has traded with.
   - *Weighted betweenness centrality*: how often a club lies on the shortest paths between other clubs.
5. **Global measures.** Average clustering coefficient and average shortest path length.
6. **Comparison with null models.** 100 random networks are generated from two models, and z-scores show how far the real network is from them:
   - **Erdős–Rényi (ER)** random graphs with the same number of nodes and a matching connection probability
   - **Configuration Model (CM)** graphs that keep the empirical degree sequence

---

## 📊 Key results

### Most connected clubs (degree centrality)

![Degree centrality](images/degree_centrality.png)

**Hamburger SV** and **Hertha BSC** (0.81) have traded with the widest range of Bundesliga clubs, followed by **FC Schalke 04**, **MSV Duisburg** and **VfB Stuttgart**.

### Brokers of the network (weighted betweenness centrality)

![Betweenness centrality](images/betweenness_centrality.png)

**RB Leipzig** stands out clearly (0.21), ahead of **MSV Duisburg**, **Karlsruher SC**, **Hamburger SV** and **FC St. Pauli**.

### Small-world structure

| Measure | Empirical | Erdős–Rényi (mean ± sd) | Configuration Model (mean ± sd) |
|---|---|---|---|
| Avg. clustering coefficient | **0.771** | 0.206 ± 0.023 | 0.439 ± 0.033 |
| Avg. shortest path length | **1.636** | 1.924 ± 0.044 | 1.838 ± 0.019 |

| Z-score | vs. ER | vs. CM |
|---|---|---|
| Clustering coefficient | +24.3 | +10.0 |
| Shortest path length | −6.6 | −10.8 |

<p float="left">
  <img src="images/clustering_comparison.png" width="49%" />
  <img src="images/path_length_comparison.png" width="49%" />
</p>

The real transfer network is **much more clustered** and has **shorter paths** than either random model. That is the signature of a **small-world network**: clubs form tight trading groups, yet any two clubs are on average fewer than two steps apart.

---

## 🚀 Getting started

```bash
git clone https://github.com/OKGabor/bundesliga_network.git
cd bundesliga_network
pip install pandas numpy networkx matplotlib jupyter
jupyter notebook bundesliga_network.ipynb
```

> **Version note:** the notebook was written for **networkx 2.x** and **matplotlib < 3.5**.
> On newer versions, two small changes are needed:
> - `nx.info(G)` was removed in networkx 3.0. Use `print(G)` instead.
> - `plt.grid(b=True, ...)` should be `plt.grid(visible=True, ...)` in matplotlib ≥ 3.5.
>
> Or pin the older versions: `pip install "networkx<3" "matplotlib<3.5"`.

---

## 🛠️ Built with

- [pandas](https://pandas.pydata.org/): data wrangling
- [NetworkX](https://networkx.org/): graph construction and network measures
- [NumPy](https://numpy.org/): simulations and statistics
- [Matplotlib](https://matplotlib.org/): visualisation

---

## 📄 License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

© 2023 Gábor Ótott-Kovács
