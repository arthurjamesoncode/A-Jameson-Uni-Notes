## Basis Vectors
The symbol $\mathbb R^m$ denotes a **Euclidean space** (line, plane, hyperplane, etc.) that has a fixed basis of orthogonal vectors
$$
\vec e_1, ..., \vec e_m
$$

These are called the **standard basis vectors**. For each $\vec e_i$, the $i$-th coordinate is 1 and all the other coordinates are 0. 

For example in $\mathbb R^2$ the standard basis vectors are:
$$
\vec e_1=\binom10,\;\vec e_2=\binom01
$$

A combination of these vectors can be used to create any other vector in $\mathbb R^m$.

For example in $\mathbb R^2$
$$
\vec v = \binom xy = x\binom10 + y\binom01
$$

However sometimes, other vectors make more sense for exploring some samples of data.
![[noisy_data.png]]

For example the noise and signal vectors are much better suited to exploring the above data compared to the standard basis vectors.

>Note a lot of the content covered here was covered in [[Lecture 6 - Linear Transformations]] and the successive lectures from COMP116. 
>
>As a result it may not be covered in as much detail here.
## Linear Maps
A map (function) $f:\mathbb R^m\to\mathbb R^k$ is linear if
$$
f(s\vec v) = sf(\vec v)
$$
and
$$
f(\vec u + \vec v) = f(\vec u) + f(\vec v)
$$
for $s\in\mathbb R$ and $\vec u,\vec v\in\mathbb R^m$.

We can express linear maps as $k\times m$ matrices where the $m$ columns are the $k$-vector images
$$
f(\vec e_1),...,f(\vec e_m)
$$
of the linear basis vectors
$$
\vec e_1,....,\vec e_m
$$

So for $m=k=2$ if
$$
f(\vec e_1)=\binom ac,\;f(\vec e_2)=\binom bd
$$
then the $2\times 2$ matrix of $f$ is
$$
A=\pmatrix{a & b \\ c & d}
$$

If you have the matrix $A$ of a linear map $f$ and a vector $\vec v$ you can find $f(\vec v)$ by applying the matrix to the vector
$$
f(\vec v) = A\vec v
$$
### Example Linear Maps
The identity matrix $I$ is a linear map which essentially functions as the number 1, in that applying it does not change a vector.
$$
I\vec v = \vec v
$$

$I$ is always an $m\times m$ matrix which has a top-left diagonal made of only the number 1, and all other values being 0.
$$
I = \pmatrix{1 & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & 1}
$$

**Projections** onto the $i$-th axis are represented as matrices of all 0s except for $i$-th diagonal which is a 1.

For example a projection onto the $x$-axis in $\mathbb R^2$ is 
$$
\pmatrix{1 & 0 \\ 0 & 0}
$$

**Scaling** is done with a diagonal matrix where the $i$-th element of the diagonal is the value $\lambda_i$ by which the $i$-th coordinate should be scaled by.
$$
\pmatrix{\lambda_1 & \cdots & 0 \\ \vdots & \ddots & \vdots \\ 0 & \cdots & \lambda_m}
$$

**Reflections** are done by negating the ones in the diagonals.

For example, in $\mathbb R^2$ reflecting in the $y$ axis is none by negating the first element of the diagonal.
$$
\pmatrix{-1 & 0 \\ 0 & 1}
$$
## Affine Maps
An affine map is a map $f:\mathbb R^m\to\mathbb R^k$ which can be defined as
$$
f(\vec v) = A\vec v + \vec u
$$
for a fixed $k\times m$ matrix $A$ and a fixed vector $u\in\mathbb R^m$.

Essentially an affine map is a super set of linear maps that also allow for the translation of the result.

Affine maps are only considered linear if $\vec u=\vec 0$, and therefore the origin is preserved.

In 2D, affine maps always have the form
$$
\begin{split}
f\binom xy 
&= \pmatrix{a & b \\ c & d}\cdot \binom xy + \binom st \\
&= \binom {ax+by+s}{cx+dy+t}
\end{split}
$$

For $n=1$ we also call the transformation $f=ax + b$ linear since coincides with the equation for a straight line. However strictly speaking, in terms of linear algebra, this transformation is affine and not linear.
## Composition of Maps
The composition of linear maps $f:\mathbb R^m\to\mathbb R^k$ and $g:\mathbb R^k\to\mathbb R^n$ with corresponding matrices $A$ and $B$ is given by applying the matrix $B$ to the matrix $A$.
$$
g \circ f = BA
$$

You can also denote this with
$$
g(f(\vec v)) = BA\vec v
$$

## Closing Problem
Compute the square (the composition with itself) of the map given by 
$$
A = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}
$$

To do this we simply need to multiply the matrix
$$
\begin{split}
A^2 
&= \pmatrix{0 & -1 \\ 1 & 0}\pmatrix{0 & -1 \\ 1 & 0} \\
&= \pmatrix{0 - 1 & 0 + 0 \\ 0 + 0 & -1 + 0} \\
&= \pmatrix{-1 & 0 \\ 0 & -1}
\end{split}
$$