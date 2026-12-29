## The Centre of A Cloud in $\mathbb R^n$
For any cloud (or cluster) $C\subset\mathbb R^m$ of $|C|$ points its centre is given by:
$$
\vec c = \frac1{|C|}\sum_{\vec p\in C}\vec p
$$
This centre is functions as a high dimensional analogue of the mean of the cloud.

The centre $\vec c$ of $C\subset R^m$ is the point with the minimum sum of squared distances to all of the points in $\mathbb R^m$.

This makes sense intuitively but we can prove this by looking at differentiation.

First lets look at the formula for the squared distance $f(\vec x)$ from an arbitrary point $x$ and a constant point $\vec p$
$$
|\vec x - \vec p|^2 = \sum_{j=1}^m(c_j - p_j)^2
$$
This lets us write the formula for the sum of squared distances from all points in $C$ as
$$
\begin{split}
f(\vec x) &= \sum_{\vec p \in C}|\vec x - \vec p|^2 \\
&= \sum_{\vec p \in C}\sum^m_{j=1}(c_j - p_j)^2
\end{split}
$$

In optimisation problems we are looking for points at where there are local minimum or maximum. To do that we need to find the place where the derivative of the function is 0. 

Technically this function has $m$ variables, all the different coordinates of $\vec x$.  We don't treat $C$ as a variable, we consider it a constant. This is because we are optimising in terms of $C$.

Because of this, we need to use partial differentiation to try and prove this. Picking a single coordinate of $x$ and treating everything else as constant we get

$$
\frac{\partial f}{\partial x_j}f(\vec x) = \sum_{\vec p \in C}2(c_j-p_j)
$$
This is because every other element of the inner sum is treated as a constant and removed, and so we are just left with the outer sum.

We can then set this to 0 and solve it for $x_j$.
$$
\begin{split}
\sum_{\vec p \in C}2(x_j-p_j) &= 0 \\
\sum_{\vec p \in C}(x_j-p_j) &= 0 \\
\sum_{\vec p \in C}x_j-\sum_{\vec p \in C}p_j &= 0 \\
|C|x_j - \sum_{\vec p \in C}p_j &= 0 \\
|C|x_j &= \sum_{\vec p \in C}p_j \\
x_j &=\frac{1}{|C|}{\sum_{\vec p \in C}p_j}
\end{split}
$$

Since this is for an arbitrary coordinate in $\vec x$ we know that it works for all coordinates in $\vec x$ and therefore the critical point is actually at 
$$
\vec x = \frac1{|C|}\sum_{\vec p\in C}\vec p
$$
Giving us our formula for the centre, the mean of the cloud.

>Technically to prove this is a minimum and not just a critical point we need to go in the second derivatives, but I think what I have already done is overkill to be honest.

This means that any 2 point cloud $C=\{\vec p, \vec q\}\subset\mathbb R^m$ has its centre at the midpoint 
$$
\frac{\vec p + \vec q}{2}
$$
Any 3 point cloud $C=\{\vec p, \vec q\}\subset\mathbb R^m$ has it's centre at the barycentre of the triangle
$$
\frac{\vec p + \vec q + \vec r}{2}
$$
And so on.

## The $k$-means clustering problem. 
For any given $k$, $k$-means clustering aims to split a cloud $C\in \mathbb R^m$ into disjoint clusters $C_1, ..., C_k$ to minimise
$$
\sum^k_{i=1}\sum_{p\in C_i}|\vec c_i - \vec p|^2
$$
Where $\vec c_i$ is the centre of the $i$-th cluster $C_i\in C$.

This is an optimisation problem. The goal is to find an optimal splitting of $n$ points into $k$ disjoint subsets. Since there are many possible splittings, finding an optimal solution is computationally expensive.

**Lloyd's algorithm** is the simplest algorithm which attempts to do this. This is a fast, heuristic algorithm which has no guarantee of optimality. Improvements to it are still being researched.
## Lloyd's Algorithm
The general flow of the algorithm goes like this:
- **Input**: A cloud $C\in\mathbb R^m$ and a number $k$
- **Initialisation**: Choose initial centres
- **Iteration**: Assign points to be in the neighbourhood of each centre, and then update the centres.
- **Termination**: Depending on a specific criteria such as: centres no longer updating, maximum number of iterations, etc.
- **Output**: $k$ clusters

### Initialisation
There are a few common methods for initialisation of points in Lloyd's algorithm. Here are 2. 

The **Forgy** method chooses $k$ random points of $C$ as the initial centres. To spread them out, it may use the $k$ farthest points by:
- Choosing a random *seed* point in $C$
- 1st centre is the farthest point from $C$
- 2nd centre is the farthest point from the 1st
- and so on

The **random partition** method randomly splits the cloud into $k$ subsets and takes their centres. These centres often turn out to be close to the centre of $C$ itself.
### Iteration
After the initial centres are chosen the clusters are formed as **neighbourhoods** of these centres.

The neighbourhood of a centre is the collection of points which are closer to it than any other centre.

Formally, for a cloud in $C\in\mathbb R^m$ and given centres $c_1, ..., c_k\in\mathbb R^m$ the neighbourhood of $c_i$ is
$$
N(c_i) = \{p\in C |\; |\vec c_i -\vec p|\leq|\vec c_j-\vec p|\; \forall j\neq i\}
$$
If a point is equidistant from $c_i$ and $c_j$ we can make a random choice for which neighbourhood $p$ is in.

Generally this considers Euclidean distances, though other choices are also possible.

The iteration stage consists of the two steps:
- For the current centres $c_1,...,c_k$ split the cloud $C$ into their neighbourhoods $N(c_1),...,N(c_k)$
- For each cluster $N_i$ update its centre as the mean point using the formula
$$
\vec c_i = \frac{1}{|N_i|}\sum_{\vec p \in C_i}\vec p
$$

We can stop after a predetermined number of iterations, or we can stop when the centres/clusters no longer change.

This process is not optimal, there is no guarantee that the final clustering minimises the function
$$
\sum^k_{i=1}\sum_{p\in C_i}|\vec c_i - \vec p|^2
$$
### Example Neighbourhood Computation
Given centres $(1, -1)$ and $(-1, 1)$ find the neighbourhoods from the points:
- $(3, 2)$
- $(-4, -1)$
- $(1, -5)$
- $(-1, -4)$
- $(2, -3)$
- $(4, 1)$
- $(-5, 4)$
- $(-3, 5)$
- $(5, -2)$
- $(-2, 3)$

To do the above problem we just need to find all the Euclidean distances from each centre and see which one they are closest too:
- $(3, 2)$
	- $\sqrt{2^2+3^2}=\sqrt{13}$
	- $\sqrt{4^2+1^2}=\sqrt{17}$
	- Closer to $(1,-1)$
- $(-4, -1)$
	- $\sqrt{5^2+0^2}=\sqrt{25}=5$
	- $\sqrt{3^2+2^2}=\sqrt{13}$
	- Closer to $(-1, 1)$
- $(1, -5)$
	- $\sqrt{0^2+4^2}=\sqrt{16}=4$
	- $\sqrt{2^2+6^2}=\sqrt{40}=2\sqrt{10}$
	- Closer to $(1,-1)$
- $(-1, -4)$
	- $\sqrt{2^2+3^2}=\sqrt{13}$
	- $\sqrt{0^2+5^2}=\sqrt{25}=5$
	- Closer to $(1, -1)$
- $(2, -3)$
	- $\sqrt{1^2+2^2}=\sqrt{5}$
	- $\sqrt{3^2+4^2}=\sqrt{25}=5$
	- Closer to $(1, -1)$
- $(4, 1)$
	- $\sqrt{3^2+2^2}=\sqrt{13}$
	- $\sqrt{5^2+0^2}=\sqrt{25}=5$
	- Closer to $(1, -1)$
- $(-5, 4)$
	- $\sqrt{6^2+5^2}=\sqrt{61}$
	- $\sqrt{4^2+3^2}=\sqrt{25}=5$
	- Closer to $(-1, 1)$
- $(-3, 5)$
	- $\sqrt{4^2+6^2}=\sqrt{40}=2\sqrt{10}$
	- $\sqrt{2^2+4^2}=\sqrt{20}=2\sqrt{5}$
	- Closer to $(-1,1)$
- $(5, -2)$
	- $\sqrt{4^2+1^2}=\sqrt{17}$
	- $\sqrt{6^2+3^2}=\sqrt{45}=3\sqrt{5}$
	- Closer to $(1, -1)$
- $(-2, 3)$
	- $\sqrt{3^2 + 4^2}=\sqrt{25}=5$
	- $\sqrt{1^2+2^2}=\sqrt{5}$
	- Closer to $(-1,1)

So the neighbourhood of $(1, -1)$ is
$$
(3,2), (1, -5), (-1, -4), (2, -3), (4, 1), (5, -2)
$$
and the neighbourhood of $(-1, 1)$ is
$$
(-4, -1), (-5, 4), (-3, 5), (-2, 3)
$$


### Arbitrarily Bad Output From the Algorithm
Different initial centres may lead to different outputs so $k$-means clustering is often run with different initialisations. 

For example, in a 2-means clustering algorithm if the cloud is the four vertices of a rectangle, and the chosen centres are the midpoints of parallel sides of the rectangle then the algorithm will choose these two centres with no iterations. 

If the sides chosen are shorter than the other sides then this gives an optimal solution, however if the sides chosen are longer this will not.

This can be true even if there is a massive difference in side length.

![[arbitraily_bad_lloyds.png]]

## Voronoi Cells
The assignment step of Lloyd's algorithm splits the data cloud into neighbourhoods of the cluster centres. You can see this partitioning below.

![[Voronoi Cells.png]]

The black lines are the boundaries between centres that show how far a point can be from any centre before it changes neighbourhood. They are lines that show all the equidistant points from either centre.

These black lines split the $\mathbb R^m$ plane into **Voronoi cells**.

For centres $C=\{c_1,...,c_k\}\subset \mathbb R^m$, the **Voronoi cell** of a specific centre $c_i$ is
$$
V(c_i)=\{q\in\mathbb R^m |\;|\vec c_i - \vec q| \leq |\vec c_j - \vec q|\;\forall 1 \leq j\leq k,\; j\neq i\}
$$

The Voronoi cell $V(c_i)$ covers the neighbourhood of a centre $c_i$ but is a larger and possibly infinite subset of $\mathbb R^m$.

To draw Voronoi cells we need to find the equations of the line which is equidistant from two points. We can do this by finding the line which both:
- Is perpendicular to the line between these two points
- Runs through the midpoint of this line

>This isn't gone over in detail in the lecture slides so I'm not going to cover it in detail. 
>
>It should be said that you can do this in 2d by using the dot product at 0, and then substituting to find the version of that line which goes through the midpoint.

You can see below some simple to split examples of Voronoi cells.
![[voronoi_cells_example.png]]

The full splitting of a cloud into Voronoi cells is called the **Voronoi diagram**. These have a number of uses in various fields:
- Biology/Medicine - Modelling cells and tissues
- Ecology - Studying the growth patterns of forests
- Computational chemistry - Computing atomic charges from positions of nuclei in a molecule
- Networking - Structuring wireless networks
- Autonomous robot navigation - Finding routes by setting obstacles as centres and the edges being the routes furthest from collisions
- Graphics - Voronoi partitions in films

## Choosing a Good $k$
The main problem with $k$ means clustering is that we need a good value of $k$.

Below you can see an image which has 3 high density regions, but since a 2 means clustering algorithm was used it results in 2 relatively unstable clusters.

![[bad_k_choice.png]]

So how do we choose a good $k$? 

First lets ask which value of $k$ minimises 
$$
\sum^k_{i=1}\sum_{\vec p \in C}|c_i - p|^2
$$

The answer is of course
$$
k = |C|
$$
because the above is minimal when each cluster is it's own isolated point, and therefore the centre is exactly overlapping with it.

What this tells us is that we should not be choosing $k$ to minimise this, since when $k$ minimises this distance function it removes any useful effects of clustering these points.

The **elbow method** is a simple heuristic for choosing a good $k$. 

Essentially you look at the resulting value of
$$
f(k)=\sum^k_{i=1}\sum_{\vec p \in C}|c_i - p|^2
$$
for a bunch of different values of $k$. You then choose the largest $k$ where $f(k)-f(k-1)$ is large enough.

Visually, this is the point where the rate of decline in variance changes the most. It gets the name elbow method because, if you view the graph as an arm, it looks like you are choosing the elbow.

![[Elbow-method.png]]

The main problem is that its hard to know if the clustering is any good. Especially in higher dimensions where we can't visualize the data.
## Pros/Cons of $k$-means Clustering
For a fixed dimension $m$ and a number $k$ of clusters, an optimal partition can be found in time $O(n^{mk+1})$.

Lloyd's algorithm, however, takes $O(nkmI)$ where $I$ is the number of iterations. 

In the worst case
$$I=2^{\Omega(n)}$$
Where $\Omega(n)$ is a function that grows proportionally to $n$ or faster. 

In practice however, $I$ is usually small for data that is split into well separated groups.

What this means is that, in practice, Lloyd's algorithm run's much much faster than an algorithm which finds an optimal clustering.

So let's look at the advantages of $k$-means:
- It's easy to implement
- It quickly converges in good cases
- Can be run multiple times with different starts due to a (in practice) small time complexity

However, the disadvantages of $k$-means are:
- Iterative, with non-uniform behaviour across runs
- Might not converge at all
- Depends on the initialisation
- Clusters should be convex (view below)
- Unclear how to choose $k$ or validate how well the algorithm has performed 

The slides say clusters should be convex without any explanation, but I think a little more is necessary. 

Essentially a convex set $S\subset\mathbb R^m$ is a set for which any 2 points $A, B\in S$ any points on the line between these points $\overrightarrow{AB}$ is also in the set.

**Voronoi cells**, which define which sets should be in which clusters by this algorithm, are convex by nature.

If a cluster were to have a non-convex shape, such as a horseshoe or a wave, Lloyds would never be able to find this cluster exactly.
## Hierarchical vs Centroid Clustering
Hierarchical clustering also has some pros and cons which weren't covered last lecture with the algorithm.

These algorithms output a tree or dendrogram.

Advantages:
- They are easy to interpret
- Only require a matrix of pairwise distances as input
- Any distance can be used

Disadvantages:
- Greedy algorithm, plus it is high in time and memory
- No guarantee of an optimal solution
- The optimal number of clusters is unclear

**Centroid** clustering optimises the centres of clusters. $k$-means clustering is an example of this.

Advantages:
- Can be interpreted geometrically
- Similar to the nearest neighbour idea in machine learning
- Similar to the facilities location as an optimisation problem

Disadvantages:
- Optimising is a NP-hard problem, so only an approximation is found.
- Can find unstable results, with strange borders.
- Requires a specific pre-specified number of clusters
### Closing Problem
Find the optimal $2$-means clusters for the cloud 
$$
C = \{(0,0), (x,0), (0,y), (x,y)\} \subset \mathbb{R}^{2}
$$

The defined cloud is a rectangle. The answer for this was discussed before in this lecture.

The ideal clustering depends on if $x>y$
- If $x > y$ then the optimal clusters are $\{(0, 0), (0, y)\}$ and $\{(x,0),(x,y)\}$
- If $x < y$ then the optimal clusters are $\{(0, 0), (x, 0)\}$ and $\{(0,y),(x,y)\}$
- If $x=y$ then the optimal clusters are any set of 2 element clusters where one cluster doesn't contain both $(0, 0)$ and $(x,y)$ or both $(x,0)$ and $(0,y)$
