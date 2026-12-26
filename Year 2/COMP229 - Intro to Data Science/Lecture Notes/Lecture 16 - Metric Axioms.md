## The Euclidean Metric
If data is given as a collection of points in $\mathbb R^n$, one way to measure the similarity or distance between two of these points $p$ and $q$ is the **Euclidean distance** metric $L_2$, defined below.

If:
- $p = (p_1,...,p_n)$
- $q=(q_1,...,q_n)$
Then:
$$
L_2(p, q) = \sqrt{\sum^n_{i=1}(p_i-q_i)^2}
$$

This is the standard measure of distance that people should generally be familiar with from as early as GCSE maths. 

This lecture's goal is to make clear that there are infinitely many ways to measure distance, called **distance metrics**. Which of these metrics we use depends on the specific use case.

>Many distance metrics have been covered before in [[Lecture 4 - Vectors and Operations]] from the COMP116 module. This module will go into much more detail. 
## Axioms for a Distance Metric
For any set $C$, a **distance metric** is a real valued function $d:C\times C\to \mathbb R$ which satisfies the axioms:
1. **Identity**: $d(p,q) = 0 \iff p=q$
2. **Symmetry**: $d(p, q)=d(q, p)\;\forall p,q\in C$
3. **Triangle inequality**: $d(p,q)+d(q,r)\geq d(p,r)\;\forall p,q,r\in C$

To explain axiom 3 in plain terms, if you have 3 points that are not part of the same line and use them to form a triangle, any single side will be shorter than the sum of the other two.

If the three points are in the same line then a triangle is not possible. This is the only time the sum of the distance from $p$ to $q$ and the distance from $q$ to $r$ can be **equal** to the distance between $p$ and $r$. This happens when $q$ is between $p$ and $r$ on a straight line.

Any metric that satisfies the above axioms will always satisfy **positivity**: 
$$
d(p,q)\geq 0\;\forall p,q\in C
$$

To prove this, take the triangle inequality with the points $p,q,p$. From this we get
$$
d(p,q) + d(q, p) \geq d(p, p)
$$
Since by identity, $d(p,p) = 0$ this means that
$$
d(p,q) + d(q, p) \geq 0
$$
Since by symmetry, $d(p,q)=d(q,p)$ this means that 
$$
2d(p,q)\geq 0 \therefore d(p,q) \geq 0 \forall\; p, q\in C
$$
## Examples of Metrics and Non-Metrics
The following part this note will be spent going over potential candidate metrics in different dimensions and showing whether they satisfy the axioms, and therefore are actual metrics.
### 1 Dimensional Case
Is $d(p, q)=p-q$ a metric on $\mathbb R$?

No, it isn't. This is because, while satisfying identity, it fails symmetry:
$$
1-0 = 1 \neq -1 = 0-1 
$$

Is $d(p,q)=(p-q)^2$ a metric?

No it isn't. This is because while satisfying identity and symmetry, it fails at the triangle equality.
$$
(-1-0)^2+(0-1)^2=2\leq 4 = (-1-1)^2
$$
What about $|p-q|$?

This **is** a metric, which we can see by checking the axioms:
1. Identity: $|p-q|=0 \iff p = q$ 
2. Symmetry: $|p-q|=|q-p|$
3. Triangle Inequality: $|p-r|+|r-q|\geq |p-r|$

We know identity is true because $p-p$ and therefore $|p-p|$ is always 0 regardless of the value of $p$. If $|p-q|$ is not 0 that implies that $p\neq q$.

We know symmetry is true because $p-q=-(q-p)$ since $|x|$ makes $x$ positive no matter what $|q-p|=|p-q|$ is always true.

As for the triangle equality if we take the case that:
$$
p \geq q \geq r
$$
Then $p-q\geq0$, $p-r\geq0$ and $q-r\geq 0$ meaning that
- $|p-q|=p-q$
- $|p-r|=p-r$
- $|q-r|=q-r$

From this we can get
$$
\begin{split}
|p - q| + |q-r| 
&= p + (-q + q) - r \\
&= p-r \\
&= |p-r|
\end{split}
$$
Which satisfies the inequality.

There are a number of other cases, which are all about as easy to show the same thing for. So we know that this works as an inequality.

Interestingly, the metric $d(p, q)=|p-q|$ is also what you get when you apply the Euclidean metric to $\mathbb R$. Consider $p,q\in\mathbb R$ then
$$
L_2(p,q) = \sqrt{(p-q)^2} = |p-q|
$$
### 2 Dimensions
Take the function $d(p, q) = |p_1-q_1|+|p_2-q_2|$ is this a metric on $\mathbb R^2$?

Yes. This is a metric known as Manhattan distance. The name comes from the streets of Manhattan where everything is laid out in a grid pattern.

Lets look at our axioms, starting with identity.

For $d(p,q)$ to be 0, both $|p_1-q_1|$ and $|p_2-q_2|$ must be 0. This can only be possible when $p_1=q_1$ and $p_2=q_2$ and therefore when $p=q$. Therefore it satisfies identity.

For symmetry this true since $|x-y|=|y-x|$ for all $x,y\in\mathbb R$.

For the triangle inequality it actually satisfies a stronger condition.
$$
d(p,q) + d(q,r) = d(p,r)
$$
This is true since, when you remove the ability to turn less or more than exactly 90$\degree$ while moving, there is no way to travel a shorter distance than following the outside of the triangle. 

This is shown clearly when you look at the image below
![[manhattan_triangle_equality.png]]

How about the Euclidean metric 
$$
L_2(p,q)=\sqrt{\sum^n_{i=1}(p_i-q_i)^2}
$$

Can we show this to be a metric using our axioms? Yes, of course.

First we can start with identity.

Since $(p_i-q_i)^2\geq 0$, the only way for $L_2(p,q)$ to be 0 is when $p_i=q_i$ for all $1\leq i \leq n$. This is only true when $p=q$.

Next lets move on to symmetry.

Since $p_i-q_i=-(q_i-p_i)$ then we know that $(p_i-q_i)^2=(q_i-p_i)^2$. Therefore $L_2(p,q)=L_2(q,p)$.

For the triangle inequality in $\mathbb R^2$ we can consider it in terms of vectors since $|\vec v|$ is the same as $L_2(\vec v, \vec 0)$. Specifically the vectors $\vec u = \overrightarrow{pq},\vec v = \overrightarrow{qr}$, and $\vec w=\overrightarrow{pr}$. We don't really even need $\vec w$ since 
$$
\vec w = \vec u + \vec v
$$
This means that showing the triangle inequality holds is the same as showing that 
$$
|\vec u + \vec v| \leq |\vec u|+ |\vec v|
$$

Now if we square both sides of the above equation we can get something that allows us to show that the left side is always less than or equal to the right using **Cauchy's inequality** which says
$$
\vec u \cdot \vec v \leq |\vec u|\cdot |\vec v|
$$

Remembering the formula for the dot product
$$
\vec u \cdot \vec v = |\vec u| \cdot |\vec v| \cdot \cos\alpha  
$$
and that any vector $\vec x$ has an angle of 0 with itself we can see that 
$$
\vec x \cdot \vec x = |\vec x|^2
$$

Starting with the left side of $|\vec u + \vec v| \leq |\vec u|+ |\vec v|$ we can get the term:
$$
\begin{split}
|\vec u + \vec v|^2
&= (\vec u + \vec v)\cdot (\vec u + \vec v) \\
&= \vec u \cdot \vec u + 2(\vec u \cdot \vec v) + \vec v \cdot \vec v \\
&= |\vec u|^2 + 2(\vec u\cdot \vec v) + |\vec v|^2
\end{split}
$$
Now if we do the same to the right side we can get the term:
$$
\begin{split}
(|\vec u| + |\vec v|)^2 
&= |\vec u|^2 + 2|\vec u||\vec v| + |\vec v|^2
\end{split}
$$
Noticing that $|\vec u|^2$ and $|\vec v|^2$ are common terms we can remove them from our inequality and just get an inequality with our middle terms
$$
\begin{split}
2(\vec u \cdot \vec v) &\leq 2|\vec u||\vec v| \\
\vec u \cdot \vec v &\leq |\vec u|\cdot|\vec v|
\end{split}
$$

We know this is true because of the Cauchy inequality. Therefore this function must satisfy the triangle inequality and is therefore a metric.
## Other Metrics on $\mathbb R^n$
For any real number $s\geq 1$ and $p,q\in\mathbb R^n$, the $L_s$-metric is
$$
L_s(p,q) = (\sum^n_{i=1}|p_i-q_i|^s)^{\frac1s}
$$
For $s=1$ this the Manhattan distance, as covered above
$$
L_1(p,q)=\sum^n_{i=1}{|p_i-q_i|}
$$
$L_2$ is the Euclidean metric as covered above
$$
L_2(p,q)=\sqrt{\sum^n_{i=1}(p_i-q_i)^2}
$$
As $s\to\infty$ the limit case gives the max, (or [Chebyshev](https://en.wikipedia.org/wiki/Chebyshev_distance)) metric.
$$
L_{\infty}(p, q) = \max_{i=1,...,n}|p_i-q_i|
$$
which measures the largest coordinate difference.

A **ball** is a generalisation of a sphere to any dimension. The **unit ball** is a ball of length 1 using a given metric.

Working in $\mathbb R^2$ the unit ball in $L_\infty$ is actually a square, since it contains any point where at the max coordinate is 1. So includes the point (1,1) and (-1,-1) etc which would be left out of the unit ball in $L_2$.

By contrast the unit ball in $L_1$ is also a square but is given by the equation
$$
|x\pm y| \leq 1
$$
This means is the square with corners at the points $(0, 1), (1,0), (-1, 0), (0, -1)$.

$L_\infty$ can also be thought of as chessboard distance sine is gives the minimum number of moves a king needs to move between two squares on a chessboard.

If you remember the incorrect proof that $\pi=4$ that was shown before, that proof actually does show that in $L_1$ the geometric analogue of $\pi$ was in fact 4.
![[pi=4_proof.png]]

## Graphs
A graph is a pair of two sets, vertices and edges, $(V, E)$. The vertices form a finite set of $|V|$ elements and the edges form a set $E$ of pairs of vertices.

A graph can be directed or undirected:
- In an directed graph the edge $(a, b)$ only implies a connection from $a\to b$ and not $b\to a$ and another edge $(b,a)$ would be required to show a connection from $b\to a$.
- In an undirected graph the edge $(a,b)$ would be equivalent to the edge $(b,a)$ and both would show the connections $a\to b$ and $b\to a$.

The slides only give the definition of an undirected (or unoriented) graph so I am assuming that is all that is relevant for this module.

>If you want a refresher on graphs you can look to [[Lecture 17 - Intro to Graphs]] and its successors from the COMP108 module.

If a graph has too vertices $\{1,2\}$ and has a single edge connected them it could be shown by the pair of sets
$$
(\{1,2\},\{(1,2)\})
$$
or by 
$$
(\{1,2\},\{(2,1)\})
$$
Sometimes only the number of vertices and a list of edges is used
$$
|V|=2, \{(1,2)\}
$$
This is a common way I've seen it represented in coding problems. 

A **connected graph** is a graph where every vertex in the graph there is a path (sequence of edges) that connects it to every other vertex.

If we give every edge a non-negative weight, and make the weight of a path the sum of the weights of each edge we can define the **shortest path** between two vertices as the path which connects them and has the shortest weight.
## Closing Problem
Problem "Is the shortest path distance between two vertices of a graph a distance metric on any connected graph?"

Let's look at our axioms.

For identity, we have $d(v,v)=0$ since if you are at a vertex $v$ you do not need to travel any edges to reach $v$ and therefore the shortest path from $v$ to $v$ is 0 assuming non-negative weights.

The caveat here is that, for identity to be satisfied, the edges of the graph must always be positive. If the edges can have weights of 0 then $d(v, u)=0$ does not imply $v=u$.

Now for symmetry this is simple. If the graph is undirected the shortest path between two vertices is a property those two vertices share.

For the triangle inequality we have a number of cases to consider. Consider the vertices $v$, $u$, $w$.

For them to satisfy the triangle inequality it must be true that:
$$
d(v, u) + d(u, w) \geq d(v, w)
$$

Case 1 - $u$ is part of the shortest path between $v$ and $w$:
	In this case it is true that 
$$
d(v,u)+d(u, w) = d(v,w)
$$
	which satisfies the inequality
Case 2 - $u$ is not part of the shortest path between $v$ and $w$:
	In this case, travelling from $v$ to $u$ means travelling off of the shortest path from $v$ to $w$. 
	This means that it must be true that the total journey afterwards takes longer than the shortest path from $v$ to $w$ or else the shortest path from $v$ to $w$ wouldn't be the shortest path.
Since it satisfies both of these cases, it must satisfy the triangle inequality.

Therefore the shortest distance between vertices is a distance metric on any undirected connected graph.

