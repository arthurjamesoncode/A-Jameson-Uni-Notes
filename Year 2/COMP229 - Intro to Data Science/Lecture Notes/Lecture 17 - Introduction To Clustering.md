## Clustering
Clustering is grouping a set of objects in such a way that the objects in the same group (called a cluster) are more similar to each other than to those in other groups.

For example if we look at the image below we can see 3 clusters
![[clusters.png]]

All of the objects in each cluster are closer to each other than they are to the objects in the other clusters. These clusters are quite easy to see for humans but a computer has a more difficult job recognising them.

The problem of clustering needs a few things to be exact or specific:
- We need to define in what sense the objects are close
- We need to add conditions on things such as the number of clusters, or a cost function to minimise

There are thousands of algorithms that solve specific instances of clustering problems. 

>The slides give a link to a 2015 paper which provides an overview of many clustering algorithms which is [this](https://link.springer.com/article/10.1007/s40745-015-0040-1). That link wasn't working for me when I wrote this (I think it was a temporary site issue) so I am also adding [this one](https://scixplorer.org/abs/2015AnDS....2..165X/abstract).

Without a universal clustering algorithm, clustering algorithms are often re-invented for new data.

The general principles of clustering are:
- Instances in the same cluster must be similar
- Instances in different clusters must be different
- Measurements of similarity and dissimilarity must be clear, and have a practical meaning

The standard process is:
- **Feature extraction and selection**: choose the most representative features from the dataset.
- **Clustering algorithm design:** done to fit the problem.
- **Result evaluation**: evaluate the clustering result and judge how valid the algorithm is.
- **Result explanation**: give a practical explanation for the clusters.
## Types of Clustering Algorithms and Their Inputs
There are many different types of clustering algorithms defined by what they output or how they generate the clusters.

**Hierarchical** clustering outputs a hierarchy of many outputs. Something like a tree or [dendrogram](https://en.wikipedia.org/wiki/Dendrogram) (basically a binary tree with weights to show how different certain branches are). This sort of clustering is similar to the classification of biological species.

**Centroid-based** clustering optimises the centres of clusters. For example [k-means clustering](https://en.wikipedia.org/wiki/K-means_clustering). That link is to Wikipedia but this is also covered [[Lecture 18 - Lloyds K-Means Clustering|next lecture]].

**Density-based** clustering defines clusters as areas of higher density. For example [DBSCAN](https://en.wikipedia.org/wiki/DBSCAN). 

>DBSCAN is a algorithm that is covered in a bonus lecture at the end of the semester so depending on how much time I have as I get through these notes I will maybe add a link here to my own notes on it.

**Distribution-based** clustering which uses defined probability distributions as part of their algorithms. For example, using a continuous normal density around points.

Often data points are given by coordinates, so an input can be considered as a cloud of points in $\mathbb R^m$.

Some algorithms concern themselves with the points themselves, while other ones will only use the similarities/distances between the points.

If points are numbered from 1 to n, then we can represent the distances as an $n\times n$ distance matrix $d$ where $d_{i,j}$ is the distance from point $i$ to point $j$. If the full matrix is too large to small then we can keep a smaller graph with lengths/weights on its edges. 

There may be other conditions such as a threshold for closeness, or a number of clusters which is given into the algorithm as an input.
## Hierarchical Agglomerative Clustering
Hierarchical clustering can be **divisive** (top down) or **agglomerative** (bottom up). 

The difference being is essentially in a **divisive** algorithm you assume that everything is part of the same cluster and then separate them as it becomes clear they are different, while in **agglomerative** algorithm you assume everything is different and them create new categories when its clear that items are similar.

The input to these algorithms is a **normalised distance matrix**. We have to normalise all values so to avoid situations such as the difference between 
$$
A= (6\text{ft}, 75\text{kg}) \text{ and } B= (6\text{ft}, 77\text{kg})
$$
being seen as the same as
$$
A= (6\text{ft}, 75\text{kg}) \text{ and } C= (8\text{ft}, 75\text{kg})
$$
because a 2ft difference is height is obviously much a much bigger difference than a 2kg difference in weight.

Once the data is normalised you can calculate the pairwise distances to come up with the distance matrix.

So the full **hierarchical agglomeration clustering** algorithm is below

Input:
- The normalised distance matrix
- A threshold $t\in\mathbb R$ (optional)
- A number of desired clusters $k$ (optional)

Algorithm steps:
- Assign each item to its own cluster
- Merge the closest pair of clusters (as long as they are below $t$ if applicable) into a single cluster
- Repeat until one of the conditions below is true
	- There are exactly $k$ clusters. Each merge creates 1 more cluster since they all become part of the hierarchy
	- There are no two clusters that are less than $t$ distance apart
	- All the items are clustered into a single cluster

As you can see from the above algorithm, the optional parameters $t$ and $k$ actually form an early stopping criteria, aside from this they don't change the algorithm.

This algorithm also depends on how clusters are compared. There are multiple possibilities for how we calculate the distance between clusters:
- **Single linkage** is when you take the smallest distance between the items in two clusters
- **Complete linkage** is when you take the largest distance between the items in two clusters
- **Average linkage** is when you take the average distance between the items in two clusters

You can see these all pictured below
![[cluster_linkage.png]]

Which one you pick changes the shape of the clusters the algorithm will find.

If we know the clusters we need, we can simply stop when we reach this number (pass in $k$).

If we don't know what we need we can examine the **dendrogram output** from the algorithm to determine the relevant clusters. 

A dendrogram is basically a binary tree except that each node has a height. In this case, the height is the linkage distance, dependant on the linkage method chosen, between the two clusters which form the larger one.

Now to find our clusters what we do is to find the largest gap between merges and we cut there. The resulting group of unbroken subtrees is our group of clusters, as seen below.

![[cluster_choosing_dendrogram.png]]

We choose the largest distance point because this is when the clusters are most stable.
## Distance Metrics & Similarity Measures
Another parameter that defines what the results of clustering algorithms is the distance metric.

On method used in image recognition is Jaccard index, which compares the ground truth bounding box to the predicted bounding box. It then takes the area of the intersection of these bounding boxes and divides that by the area of the union of the two bounding boxes.

![[jaccard_index.png]]

This is also used in comparing molecules under the name Tanimoto similarity.

Formally this doesn't need to be images or molecules, they simply have to be sets. 

The Jaccard index is defined by
$$
T(A, B)=\frac{|A\cap B|}{|A\cup B|}
$$

The problem with this, is that is it not a distance metric because it fails the triangle inequality, and the identity axioms.

However this doesn't mean it cannot be used in clustering algorithms.

Measures such as this, which aren't **distance metrics** but still measure similarity are called similarity measures.

In 2022, [Rass et Al](https://arxiv.org/abs/2211.03674) proved that popular clustering algorithms, including $k$-means ([[Lecture 18 - Lloyds K-Means Clustering|next lecture]]) can output any predetermined clusters using similarity measures instead of distance metrics.

The **Jaccard distance** is given by
$$
J(A, B)= 1 - T(A, B)
$$
and **is a distance metric**.

**Problem:** Let $|A|$ be the area of a subset $A \subset \mathbb{R}^{2}$. Find $J(A,B)$ if $A = [-1,1]^{2}$ and $B = [0,2]^{2}$.

Given this problem we first need to find which $A\cap B$ and $A\cup B$ which $T(A, B)$ depends on.
$$
\begin{split}
A \cap B &= [0, 1]^2 \\
|A \cap B| &= 1 \\
\\
|A| &= (1--1)^2 \\ &= 4 \\
|B| &= (2-0)^2 \\ &= 4 \\
|A\cup B| &= 4 + 4 - 1 \\ &= 7 
\end{split}
$$
Using this we can find the Jaccard distance
$$
\begin{split}
J(A, B) &= 1 - \frac17 \\
&= \frac67
\end{split}
$$

While many clustering algorithms will work on a similarity measure and don't strictly require a metric, there are many clustering algorithms, such as **fast $k$-means** (covered [[Lecture 18 - Lloyds K-Means Clustering|next lecture]]) that assume input distances satisfy the metric axioms. 

For these algorithms, it's important that a metric be used.
### Dynamic Time Warping (DTW)
DTW is a dissimilarity measure used to between two **time series** $x$ and $y$. We say dissimilarity measure since the higher it is the more different they are.

A time series, for the sake of the algorithm, is 2 finite sequences of potentially different lengths.
$$
x=(x_1,...,x_n),\; y=(y_1,...,y_m)
$$

A **match** $M$ is a set of pairs $(x_i, y_j)$ including $(x_1,y_1)$ and $(x_n, y_m)$ such that every $x_i$ is paired with some $y_j$ and vice versa in a **monotone way**.

A monotone way means there are no intersecting pairs $(x_i, y_j)$ and $(x_k, y_l)$ with $i<k$ and $j>l$. Another way to view this is that none of the lines on the diagram below are allowed to cross each other.
![[dtw_graphed.png]]

The cost of a match $M$ is
$$
\text{cost}(M) = \sum_{(x_i, y_i\in M)}|x_i-y_j|
$$

DTW calculates the minimum cost of all the matches $M$ that exist for both $x$ and $y$.
$$
DTW(x, y) = \min_M \text{cost}(M)
$$
If we take the sequences
$$
x=(0,2),\; y=(0, 1), \text{ and } z=(0,1,1)
$$
We can compute the pairwise DTW distances between these sequences.
![[DTW_1.png]]

Gives us
$$
DTW(x, y)= 1
$$
The optimal matches for the other two pairs are
![[DTW_2.png]]

We can see that since $DTW(y, z)=0$ that DTW fails the identity axiom and is not a metric. 

The triangle inequality also fails since
$$
DTW(x, y) + DTW(y, z) = DTW(x, z)
$$

A benefit of this measure however is that it can be computed efficiently in $O(nm)$ despite the fact that number of possible matches grows exponentially.

## Closing Problem
Problem: In how many ways can we split $n$ points into $k$ subsets containing $n_1, . . . , n_k$ points?

$$
\frac{n!}{n_1! \cdot n_2! \cdots n_k!}
$$

