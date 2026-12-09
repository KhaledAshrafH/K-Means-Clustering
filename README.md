<div align="center">

<img src="K-Means-Clustering-cover-rounded.png" alt="K-Means Clustering cover" width="100%" />

# K-Means Clustering

**Lloyd's K-Means for 2-D points in C with OpenMP: one thread per cluster computes that cluster's distances and its new centroid in parallel.**

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/OpenMP-4B8BBE?style=for-the-badge" alt="OpenMP" />
</p>

<a href="https://khaledashraf.vercel.app/en/projects/k-means-clustering"><b>Portfolio</b></a> &nbsp;•&nbsp; <a href="https://github.com/KhaledAshrafH/K-Means-Clustering/issues"><b>Report an Issue</b></a>

</div>

---

## 📖 About

**K-Means** partitions *n* points into *k* clusters so that every point belongs to the cluster with the nearest mean (its **centroid**). This program runs **Lloyd's algorithm** on the 2-D points in `points.txt` and parallelises it with **OpenMP** in C.

The parallel design maps clusters to threads: **k is the number of OpenMP threads**, so with a static schedule each thread owns exactly one cluster. It computes that cluster's row of the distance matrix and then recomputes that cluster's centroid. The assignment brief behind it asked for OpenMP only (no MPI), input read from `points.txt`, and one thread per cluster.

## ✨ Highlights

- **Lloyd's algorithm**: assign every point to its nearest centroid, move each centroid to the mean of its points, and repeat until no centroid moves (or 7 iterations).
- **One thread per cluster**: `#pragma omp parallel` + `#pragma omp for schedule(static)` over the *k* clusters, in both parallel phases.
- **k × n distance matrix** (`diff[k][n]`, a C99 variable-length array) filled in parallel with the Euclidean distance.
- **Exact convergence test**: the loop stops as soon as every new centroid equals the previous one.
- **Random initial centroids**: the point indices are shuffled (Fisher–Yates) and the first *k* points become the centroids. `k` is capped at the number of points.

## 🧠 How It Works

```mermaid
flowchart LR
    R["Read points.txt"] --> K["k = number of threads<br/>shuffle → k initial centroids"]
    K --> D["Parallel: thread i fills<br/>row i of diff[k][n]"]
    D --> A["Serial: each point →<br/>nearest centroid"]
    A --> U["Parallel: thread i averages<br/>the points of cluster i"]
    U -- "a centroid moved<br/>(max 7 iterations)" --> D
    U --> P["Print the clusters"]
```

| Phase | Runs on | Work per iteration |
|---|---|---|
| Distances to centroids | *k* threads, one row of `diff` each | O(k · n) distance evaluations |
| Assignment to the nearest centroid | master thread, scans each column of `diff` | O(k · n) comparisons |
| Centroid update | *k* threads, each scans the *n* points for its own cluster | O(n) per thread |
| Convergence check | master thread | O(k) |

Each thread writes only its own row `diff[i][*]` and its own `centroid[i]`, so with private loop indices (see the Roadmap) the parallel phases need no locks or atomics.

## 🖥️ Example

`points.txt` holds the 8 points of a well-known K-Means exercise, one `x y` pair per line: (2, 10), (2, 5), (8, 4), (5, 8), (7, 5), (6, 4), (1, 2), (4, 9).

Run with **3 threads, so k = 3**:

```console
$ OMP_NUM_THREADS=3 ./kmeans
Cluster 1:
(2,5)
(1,2)
Cluster 2:
(8,4)
(7,5)
(6,4)
Cluster 3:
(2,10)
(5,8)
(4,9)
```

With glibc's default (unseeded) `rand()`, the shuffle picks **(1,2)**, **(5,8)** and **(2,10)** as the starting centroids, the same starting centroids the exercise uses. Printing the centroids after each iteration shows Lloyd's algorithm converging:

| Iteration | Centroid 1 | Centroid 2 | Centroid 3 |
|:-:|:-:|:-:|:-:|
| start | (1, 2) | (5, 8) | (2, 10) |
| 1 | (1.50, 3.50) | (6.00, 6.00) | (2.00, 10.00) |
| 2 | (1.50, 3.50) | (6.50, 5.25) | (3.00, 9.50) |
| 3 | (1.50, 3.50) | (7.00, 4.33) | (3.67, 9.00) |
| 4 | unchanged | unchanged | unchanged → stop |

Changing the thread count changes *k*:

| Threads (= k) | Clusters printed |
|:-:|---|
| 2 | {(2,5) (1,2)} · {(2,10) (8,4) (5,8) (7,5) (6,4) (4,9)} |
| 3 | {(2,5) (1,2)} · {(8,4) (7,5) (6,4)} · {(2,10) (5,8) (4,9)} |
| 4 | {(2,5) (1,2)} · {(5,8) (4,9)} · {(2,10)} · {(8,4) (7,5) (6,4)} |

## 🛠️ Tech Stack

| Area | Technologies |
|---|---|
| **Language** | C99 |
| **Parallelism** | OpenMP: parallel regions, omp for with a static schedule, private clauses |
| **Build** | gcc -fopenmp, CMakeLists.txt (CLion project) |
| **Concepts** | K-Means (Lloyd's algorithm), Euclidean distance matrix, Fisher–Yates shuffle, Shared-memory parallelism |

## 📁 Project Structure

```text
K-Means-Clustering
├── main.c           # input, shuffle, Lloyd iterations with OpenMP, output
├── points.txt       # input points: integer "x y" pairs, whitespace-separated
└── CMakeLists.txt   # CLion project (C99)
```

## 🚀 Getting Started

**Prerequisites:** GCC or Clang with OpenMP support.

```bash
git clone https://github.com/KhaledAshrafH/K-Means-Clustering.git
cd K-Means-Clustering
gcc -std=c99 -O2 -fopenmp main.c -o kmeans -lm
OMP_NUM_THREADS=3 ./kmeans          # 3 threads → 3 clusters
```

Run it from the folder that contains `points.txt`. Coordinates are read as integers separated by spaces or newlines (no commas), and up to 100 points are supported.

> [!NOTE]
> `CMakeLists.txt` does not link OpenMP or the math library yet, so a plain CMake build fails at link time (`omp_get_num_threads`, `sqrt`). Use the `gcc` command above, or add `find_package(OpenMP REQUIRED)` and `target_link_libraries(pASS PRIVATE OpenMP::OpenMP_C m)`.

## 👥 Team

| Name | GitHub |
|---|---|
| Khaled Ashraf Hanafy | [@KhaledAshrafH](https://github.com/KhaledAshrafH) |
| Ahmed Sayed Hassan | [@AhmedSayed117](https://github.com/AhmedSayed117) |
| Samah Moustafa Hussien | [@SamahMoustafa](https://github.com/SamahMoustafa) |

## 📄 License

Distributed under the **MIT License**. See [`LICENSE.md`](LICENSE.md) for details.

---

<div align="center">
  <sub>Built by <a href="https://github.com/KhaledAshrafH">Khaled Ashraf</a> &nbsp;·&nbsp; <a href="https://khaledashraf.vercel.app/en">Portfolio</a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/5aleda4rf">LinkedIn</a></sub>
  <br />
  <sub>If you find this project useful, consider giving it a ⭐</sub>
</div>
