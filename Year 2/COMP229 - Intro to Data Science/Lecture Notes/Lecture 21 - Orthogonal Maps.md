## Types of Maps
We have looked at a number of different sets of maps in this module and in the wider course as well.

**Bijections** are maps with are both injective and surjective. These are **one-to-one** maps.

**Linear maps** $\mathbb R^m\to\mathbb R^k$ preserve lines and the location of the origin, but can change lengths of and rotate vectors. All linear maps have the form
$$
\vec v \mapsto A\vec v
$$
where $A$ is a $k\times m$ matrix and $\vec v\in\mathbb R^m$

**Affine maps** $\mathbb R^m\to\mathbb R^k$ still preserve lines, but don't necessarily preserve the location of the origin. These all have the form
$$
\vec v \mapsto A\vec v + \vec u
$$
where $A$ is a $k\times m$ matrix, $\vec v\in\mathbb R^m$ and $\vec u\in\mathbb R^k$.

**Isometries** preserve distances. They are defined in any **metric space** (combination of vector space and metric). We looked at examples for $(\mathbb R^m, L_2)$.

Since this course only considers Euclidean isometries, we can consider isometries as necessarily bijective. 

If we consider how these maps are related we can notice something:
	Affine maps necessarily include all linear maps (since $\vec u$ can be $\vec 0$) and isometries (shown in [[Lecture 20 - Isometries|last lecture]])

If we look at the full Venn diagram we can see how they overlap![[map_ven_diagram.png]]

The next few slides ask us to come up with examples of various maps which fit into the colours above.

**(Yellow)** A non-bijective linear map: Projection onto the $x$-axis
$$
\binom xy \mapsto \binom x0
$$

**(Green)** A non-linear isometry: Any translation by $\vec u\neq \vec 0$
$$
\binom xy \mapsto \binom {x+a}{y+b}
$$
where $a\neq 0$ or $b\neq 0$

**(Cyan)** An affine, non-linear non-bijection: A projection onto the $x$-axis followed by a translation
$$
\binom xy \mapsto \binom {x+a}{b}
$$

**(Orange)** A linear bijection that isn't an isometry: Scaling by a constant factor $s\neq 1$.
$$
\binom xy \mapsto \binom{sx}{sy}
$$

**(Pink)** An affine, non-linear bijection that is not an isometry: scaling by a constant factor $s\neq 1$ and then translating by $\vec u\neq 0$.
$$
\binom xy \mapsto \binom {sx + a}{sx + b}
$$
where $a\neq 0$ or $b\neq 0$

**(Blue)** A bijection which is not affine: A bijection mapping the natural numbers to the integers.
$$
x 
\mapsto 
\cases{
\begin{split}
\frac x2 &\text{ if }x = 2a,\;a\in\mathbb N \\
-\frac{x-1}{2} &\text{ otherwise }
\end{split}
}
$$
The above mapping assumes that $0\notin\mathbb N$. You can get a different but still bijective mapping if $0\in\mathbb N$.

>The lecture slides give the example $x\mapsto x^3$ which probably a cleaner example that what I wrote above.

The slides give a simple way to remember the differences between these types of maps, and also show what changes to a map can be made to change it from type to type.

![[type_of_map_graph.png]]

The arrows in this diagram point from subsets to supersets.
## Orthogonal Maps
A linear map $\mathbb R^m\to\mathbb R^m$, $\vec v \mapsto A\vec v$ for a square $m\times m$ matrix $A$ is called orthogonal if it preserves the scalar product
$$
\vec u \cdot \vec v = (A\vec u)\cdot(A\vec v)
$$
In these cases we also call the matrix $A$ orthogonal.

We have already seen that any orthogonal map is an isometry, but we can we **prove** this with the above definition?

The distance between any two points $p,q\in\mathbb R^m$ is $|\vec p - \vec q|=|\vec v|$.

Knowing this observe
$$
\begin{split}
(A\vec v) \cdot (A\vec v) &= \vec v \cdot \vec v \\
|A\vec v|^2 &= |\vec v|^2 
\end{split}
$$

This shows us that the lengths of vectors and their scalar products are interconnected. Meaning that if the scalar product is preserved the vector lengths must be so as well. 

This means the distance between points is preserved and therefore orthogonal maps must be isometries.

We have also seen that any linear isometry is orthogonal. But can we also prove this with the definitions.

By definition an isometry preserves distances, and therefore also squared distances.

For any $\vec u, \vec v\in\mathbb R^m$
$$
\begin{split}
|\vec u + \vec v| 
&= (\vec u + \vec v)^2 \\
&= \vec u^2 + 2(\vec u\cdot \vec v) +\vec v^2 \\
&= |\vec u|^2 + 2(\vec u\cdot \vec v) + |\vec v|^2
\end{split}
$$
And, since we've shown any orthogonal map is an isometry, for any orthogonal matrix $A$
$$
\begin{split}
|A(\vec u + \vec v)|^2 
&= (A\vec u + A\vec v)^2 \\
&= |A\vec u|^2 + 2\big((A\vec u)\cdot (A\vec v)\big) + |A\vec v|^2
\end{split}
$$
By the definition of orthogonal we know
$$
\begin{split}
|\vec u|^2 + 2(\vec u\cdot \vec v) + |\vec v|^2 
&= |A\vec u|^2 + 2\big((A\vec u)\cdot (A\vec v)\big) + |A\vec v|^2 \\
\\
|\vec u|^2 &= |A\vec u|^2\\
\\
|\vec v|^2 &= |A\vec v|^2
\end{split}
$$

We can substitute into and rearrange the first equation above to get
$$
\begin{split}
2(\vec u\cdot \vec v) &= 2\big((A\vec u)\cdot (A\vec v)\big) \\
\vec u \cdot \vec v &=  (A\vec u)\cdot (A\vec v)
\end{split}
$$
Therefore any isometry of the form
$$
\vec v \mapsto A\vec v
$$
is both linear and orthogonal by definition.
## Orthogonal Matrices
To understand orthogonal matrices we first need to understand the **transpose** of a matrix, which is a matrix which has had it's rows and columns swapped. In a square matrix this resembles being flipped over its diagonal.

Formally, for each element of a matrix $A$
$$
A^T_{ij} = A_{ji}
$$

The scalar product of vectors $\vec u\cdot \vec v$ is the same as the matrix product of the row vector by the column vector
$$
\vec u \cdot \vec v = \vec u^T\vec v
$$
Remembering the inner outer rule for matrix multiplication is useful here. The rule goes as follows:
- When multiplying matrices the inner dimensions must match
- When multiplying matrices the outer dimensions give you the dimensions of the resulting matrices

A row vector $u^T\in\mathbb R^m$ is a matrix with size $1\times m$, while a column vector $\vec v \in\mathbb R^T$ is a matrix with size $m\times 1$. As a result $\vec u^T\vec v$ is a $1\times 1$ matrix (just a scalar value), and $\vec v\vec u^T$ is an $m\times m$ matrix

Now let's consider the statement
$$
(A\vec u)^T = \vec u^TA^T
$$
for any $k\times m$ matrix $A$ and $\vec u \in \mathbb R^m$. How can we prove this.

We know that $A\vec u$ is a $k$ element column vector which makes $(A\vec u)^T$ an $k$ element row vector. We can get the $i$-th element of it with the following
$$
(A\vec u)^T_i = \sum^m_{j=1}a_{ij}u_j
$$

We also know that $\vec u^T$ is a $1\times m$ matrix, and $A^T$ is an $m\times k$ matrix so $\vec u^TA^T$ is a $k$ element row vector (1 row, k columns). We can get the $i$-th element with
$$
(\vec u^TA^T)_i = \sum^m_{j=1}u_j(A^T)_{ji}
$$

By the definition of transpose we can see
$$
(A\vec u)^T_i = \sum^m_{j=1}a_{ij}u_j=\sum^m_{j=1}u_j(A^T)_{ji}=(\vec u^TA^T)_i
$$

So we know that the statement below holds.
$$
(A\vec u)^T = \vec u^TA^T
$$

Something which follows from this statement is the assertion
$$
(A\vec u)\cdot(A\vec v) = \vec u^TA^TA\vec v
$$
which uses both the above assertion and, the rule about transposes and dot products we established earlier.

Now, a linear map $\vec v\to A\vec v$ is **orthogonal if and only if**
$$
A^TA=I
$$
where $I$ is the identity matrix.

This makes sense because, by the definition of orthogonal
$$
\begin{split}
(A\vec u)\cdot(A\vec v) 
&= \vec u\cdot\vec v \\
&= \vec u^T\vec v
\end{split}
$$
The only way this is possible for a linear map is if
$$
A^TA=I
$$
if it was anything other than $I$ then
$$
\vec u\cdot\vec v \neq (A\vec u)\cdot(A\vec v) 
$$
### Orthogonal Columns
The columns $\vec{v}_1, \dots, \vec{v}_m$ of any orthogonal matrix $A$ are orthogonal to each other and have length $1$, i.e. $\vec{v}_i \cdot \vec{v}_j = 1$ if $i = j$, and $0$ otherwise.

This is because orthogonal matrices are linear maps. This means that the columns of the matrix are all images of the standard basis vectors after the map has been applied to them.

Orthogonal maps are linear, and therefore do not move the origin or bend lines. This preserves the angle between the vectors, meaning that the images of the standard basis vectors all remain orthogonal to each other.

Similarly, orthogonal maps are isometries. This means they preserve distances between points and therefore don't allow for scaling. Since the magnitude of every standard basis vector is 1 before the transformation, and the transformation cannot include scaling this means the magnitude of each column is exactly 1.
## Closing Problem
Is the matrix of a rotation about $0 \in \mathbb{R}^2$,

$$A = \begin{pmatrix} \cos\beta & -\sin\beta \\ \sin\beta & \cos\beta \end{pmatrix},$$

orthogonal?

Yes. We know it is linear since it is a rotation about the origin. We know it is an isometry because it preserves distances between points. Therefore it is orthogonal.

Formally to prove this we need to show that 
$$
A^TA=I
$$
which we can do like so
$$
\begin{split}
A^TA
&= 
\pmatrix{
\cos\beta & \sin\beta \\ 
-\sin\beta & \cos\beta
}\pmatrix{
\cos\beta & -\sin\beta \\ 
\sin\beta & \cos\beta
} \\
&= \pmatrix{
\cos^2\beta +\sin^2\beta & -\cos\beta\sin\beta + \sin\beta\cos\beta \\
-\cos\beta\sin\beta + \sin\beta\cos\beta & \cos^2\beta +\sin^2\beta 
} \\
& = \pmatrix{1 & 0 \\ 0 & 1} 
\end{split}
$$