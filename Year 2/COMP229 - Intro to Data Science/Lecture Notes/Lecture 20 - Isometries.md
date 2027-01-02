## Why Linear Maps?
The **expected value** $E$ of a random variable is linear. Meaning that, for any random variables $X$ and $Y$
$$
E[X+Y] = E[X] + E[Y],\; E[aX]=aE[X]
$$
The **variance** of a random variable, however, is not linear.

**Differentiation** is a linear map from the space of all differentiable functions to the space of all functions:
$$
\frac{d}{dx}(af(x)+bg(x))=a\frac{df(x)}{dx}+b\frac{dg(x)}{dx}
$$

The derivative at a point is a linear approximation of the function at that point.

The **definite integral** is a linear map from the space of all real valued integrable functions to $\mathbb R$
$$
\int^v_u(af(x)+bg(x))dx=a\int^v_uf(x)dx + b\int^v_ug(x)dx
$$

Essentially the point here is that many very important maps are linear maps, making understanding linear maps exceedingly useful to do.
## Isometries
A **rigid** body is a body for which the distance between any of the points which make it up is preserved. 

Crystals, atoms, hard solids are rigid, for example. A human body is not rigid, because a hand can move closer to your face.

Movements which preserve the distances of these points, and therefore could be be done to rigid bodies, are called **rigid motions**.

Car or other machine parts are often classified up to rigid motion.

An **isometry** (also called **congruence**) of $\mathbb R^m$ is any map $f:\mathbb R^m\to\mathbb R^m$ that is defined on the whole of $\mathbb R^m$ and preserves the Euclidean $L_2$-metric for any two points.
$$
L_2(p,q)=L_2(f(p),f(q))
$$

Isometries can also be called **rigid motions**, although they are not limited to things that are conceivable as continuous motions in the plane.

For example, a **reflection** in a line is an isometry but is a sudden movement rather than a continuous motion.

A **translation** by a vector $\vec u$ however is both an isometry and can be considered as a continuous motion by considering the smaller translations 
$$
t\vec u,\; t\in[0, 1]
$$

Any isometry $f:\mathbb R^m\to\mathbb R^m$ is **bijective** by definition. This means that any different points $\vec p$ and $\vec q$ have different images under $f$, and every point in $\mathbb R^m$ is mapped to.

>As noted below, isometries are not surjective in general, so are not bijective in general. However the slides define them as bijective so I am going to consider them as such. 

The first half of this (injectivity) is relatively easy to prove using the metric axiom **identity**. 

Since $L_2$ is a metric,
$$
L_2(\vec p, \vec q)= 0 \iff \vec p = \vec q
$$

Now if we assume that $f(\vec p)=f(\vec q)$ then 
$$
L_2(f(\vec p), f(\vec q)) = 0
$$
Since isometries preserve the distances between points, and $L_2(\vec p, \vec q)=0$ means that $p$ and $q$ must be the same this means that 
$$
f(\vec p) = f(\vec q) \implies \vec p = \vec q
$$
and $f$ is therefore injective.

The slides say "Surjectivity is harder; this year, a proof isn’t needed for the exam." but when looking for a proof I could link I found proofs that Isometries are not surjective in general and they actually require further assumptions.

[Here](https://math.stackexchange.com/questions/1507700/is-an-isometry-necessarily-surjective) is the page which showed me that they aren't necessarily surjective.

[Wikipedia](https://en.wikipedia.org/wiki/Isometry) says that bijective isometries are global isometries, isometric isomorphism or congruence mappings. 

After doing more reading on Wikipedia I found that the reason's isometries, as taught on this course, are necessarily bijective is because of the assumptions:
- Same domain and codomain: $\mathbb R^m\to\mathbb R^m$
- Full domain: $f$ covers the whole of $\mathbb R^m$ not a subset
- $f$ is defined using the Euclidean metric $L_2$

You don't need to understand non-surjective isometries, or at least I assume you don't since they aren't taught, but I feel it is worthwhile to know that the above assumptions is why we can rule them out for this module.
## Proving Isometries
Problem: "Which of these maps are isometries of $\mathbb{R}^2$?

1. $\begin{pmatrix} x \\ y \end{pmatrix} \mapsto \begin{pmatrix} -2x \\ 3y \end{pmatrix}$
2. $\begin{pmatrix} x \\ y \end{pmatrix} \mapsto \begin{pmatrix} 2 - x \\ y + 3 \end{pmatrix}$

If yes, prove it. If not, give a counter-example."

**1:** $f=\begin{pmatrix} x \\ y \end{pmatrix} \mapsto \begin{pmatrix} -2x \\ 3y \end{pmatrix}$

We can prove this isn't an isometry by looking at a counter example. $\vec p = (1,1),\; (1,2)=\vec q$.

$$
\begin{split}
L_2(\vec p, \vec q) 
&= \sqrt{0^2 + 1^2}=1 \\
\\
f(\vec p)
&= \binom{-2}{3} \\
f(\vec q)
&= \binom{-2}{6} \\
\\
L_2(f(\vec p), f(\vec u)) 
&= \sqrt{0^2+3^2}=3
\end{split}
$$
**2:** $\begin{pmatrix} x \\ y \end{pmatrix} \mapsto \begin{pmatrix} 2 - x \\ y + 3 \end{pmatrix}$

This one is an isometry. To prove this we need arbitrary points
$$
\vec p = \binom ab, \vec q = \binom cd
$$
Now we can show that the Euclidean distance between them doesn't change after applying the map. 
$$
\begin{split}
L_2(\vec p, \vec q) 
&= \sqrt{(a-c)^2 + (b-d)^2} \\
\\
f(\vec p)
&= \binom{2-a}{b+3} \\
f(\vec q)
&= \binom{2-c}{d+3} \\
\\
L_2(f(\vec p), f(\vec u)) 
&= \sqrt{((2-a)-(2-c))^2+((b+3)-(d+3))^2} \\
&= \sqrt{(-a+c)^2 + (b-d)^2} \\
&= \sqrt{(a-c)^2 + (b-d)^2}
\end{split}
$$
## Example Isometries
Most operations that affect a whole entity are isometries. These include:
- Translations
- Rotations
- Reflections

This section is spent going over these in detail, formalising how exactly these map points, and adding extra context.
### Translations
For any fixed vector $\vec u\in\mathbb R^m$ the *translation* 
$$
t_{\vec u}(\vec p)=\vec p + u
$$
is an isometry. 

Shown algebraically, where
$$
\vec u = \binom st
$$
This means that any function of the form
$$
\binom xy \to \binom{x+s}{x+t}
$$
is an isometry.
### Rotations
The *anticlockwise rotation* about a point $O\in\mathbb R^2$ through an angle $\beta\in[0,2\pi)$ maps $\vec p$ to the point $\vec q$ such that $\angle \vec pO\vec q=\beta$ and $|O\vec p| = |O\vec q|$.

This section in the lecture also reiterates the very useful tip that the anticlockwise rotation about $\vec 0\in\mathbb R^m$ through an angle $\beta$ is $\vec v\to A\vec v$ with the matrix
$$
A= \pmatrix{\cos\beta & -\sin\beta \\ \sin\beta & \cos\beta}
$$

Which you can check by considering where the basis vectors end up upon a rotation.
### Composition of Maps
The *composition* $f\circ g$ of *isometries* $f,g:\mathbb R^m \to \mathbb R^m$ is also an isometry.

This follows from our definition of isometry. If $g$ preserves a distance between two points and so does $f$ then it follows that $f\circ g$ would also preserve a distance between two points.

This is a fairly obvious consequence but worth spelling out explicitly before we cover reflections.
### Reflections
The *reflection* in a line $L$ maps any point $p \in \mathbb{R}^2$ to the point $q$ such that $L$ is the perpendicular bisector of the line segment $[p, q]$.

You can see this illustrated below.
![[reflection_example.png]]

It has also been proven that any isometry $f:\mathbb R^m\to\mathbb R^m$ decomposes into at most $m+1$ reflections.

Below you can see an example illustrating how a rotation can be decomposed into two reflections.
![[rotation_composed_reflections.png]]

The full theorem that shows this is [here](https://en.wikipedia.org/wiki/Cartan%E2%80%93Dieudonn%C3%A9_theorem) and also forms part of the basis for why we can say that all isometries this course is concerned with are bijective.

But how can we write a vector/matrix form for this operation? Let's keep it simpler and just work on lines which pass through $\vec 0\in\mathbb R^2$.

So, for a line $L$ passing through $\vec 0\in\mathbb R^2$, how does the reflection $R_L$ map any point $q\in\mathbb R^2$?

Well any vector $\vec q\in\mathbb R^2$ is going to be the sum of two vectors:
- $\vec q_L:$ A vector parallel to the line $L$
- $\vec q_v:$ A vector perpendicular to $L$, parallel to another vector $\vec v$ 

You can see this illustrated below
![[2vector_reflection.png]]

We can find the projection of $\vec q$ onto $L$ with
$$
\vec q_v = (\vec q \cdot \vec v)\vec v = |\vec q|\cos(\alpha\vec v)
$$
where $\alpha$ is the angle between $\vec q$ and $\vec v$.

Once $\vec q_v$ has been found, you can use it to find $\vec q_L$ and then use both of them to find the result since
$$
\begin{split}
R_L(\vec q) 
&= \vec q_L - \vec q_v
\end{split}
$$
We can then break this down further to get
$$
\begin{split}
R_L(\vec q) 
&= \vec q_L - \vec q_v \\
&= (\vec q - \vec q_v) - q_v \\
&= \vec q - 2\vec q_v \\
&= \vec q - 2(\vec q\cdot \vec v)\vec v
\end{split}
$$

This equation above is actually the general equation for any dimension, not just the $m=2$ case we are looking at as an example.

Now that we have gotten our operation into a single equation we need to try and get this into a matrix form.

In $\mathbb R^2$, let 
$$
\vec q=\binom xy,\; \vec v = \binom ab$$
Now we can define equations for the coordinates of $R_L(\vec q)$
$$
\begin{split}
x: x-2(ax+by)a &= (1-2a^2)x-(2ab)y \\
\\
y: y-2(ax+by)b &= -(2ab)x+(1-2b^2)y
\end{split}
$$

Since this is a reflection in a line which passes through $\vec 0$, this works as a linear map. By substituting 1 and 0 into $x$ and $y$ and vice versa, we can get the images of the standard basis vectors after this map is applied to them. This lets us use these images as the columns for our linear map matrix.

$$
R_L(\vec q) = \pmatrix{1-2a^2 & -2ab \\ -2ab & 1-2b^2}\vec q
$$

If we compute $\vec v\vec v^T$, we get the corresponding $2\times 2$ matrix
$$
\begin{split}
\vec v\vec v^T 
&= \pmatrix{ a \\ b}\pmatrix{a & b} \\
&= \pmatrix{a^2 & ab \\ ab & b^2}
\end{split}
$$

Combining this with our previous work we can start to see that
$$
\begin{split}
R_L(\vec q) 
&= \pmatrix{1-2a^2 & -2ab \\ -2ab & 1-2b^2}\vec q \\
&= (I - 2\vec v\vec v^T)\vec q
\end{split}
$$
## Affine Isometries
Any isometry of $\mathbb R^m$ is affine.

This is because any reflection is an affine map. If any reflection is an affine map, then any compositions of reflections must also be affine, and any isometry is a composition of reflections.

Affine maps are not always linear. However we can deal with them in a similar way. If a line $L$ doesn't pass through the origin $\vec 0$, we simply shift $L$ to the parallel line which does pass through $\vec 0$ and then shift it back.

>Rest of this lecture is a single example and the closing question. Should be able to finish it quite quickly hopefully.

Let's consider how we represent some of these isometries in matrix form.

Problem: "Write down in matrix form the reflection in the line $L$ given by $x+y=1$."

So to deal with this reflection we first need to ensure that $L$ travels through the origin. 

Since $x+y=1$ does not go through the origin, this requires us to translate from a point it does go through to the origin. This line goes through $(1,0)$ and $(0,1)$ and $(\frac12,\frac12)$, negating any of those gives us a vector $\vec u$ which we can use for this process.

The lecture slides choose $\vec u = -(\frac12,\frac12)$, for variety I will use $\vec u = -(1, 0)$.

If we label the line after translation $M$, then now we can break down $R_L$ into the combination of 3 operations:
$$
R_L(\vec p) = t_{-\vec u} \circ R_M\circ t_{\vec u}(\vec p)
$$

Where
$$
t_{-\vec u}(\vec p) = \vec p -\vec u,\; t_{\vec u} = \vec p + \vec u
$$

To get $R_m$ we need to consider $\vec v$, the normal unit vector to the line $L$. This won't change depending on any translations so it is also the normal unit vector to the line $M$. 

In this case the line $M$ is the same as $y=-x$ which means that the normal to it is $y = x$. A segment of this can be represented by any 2-vector where both parts are equal. The version of this which has length 1 is $\vec v^T=\frac1{\sqrt2}(1,1)$.

Now we can use this to get 
$$
\begin{split}
\vec v\vec v^T 
&= 
\pmatrix{\frac1{\sqrt2} \\ \frac1{\sqrt2}}
\pmatrix{\frac1{\sqrt2} & \frac1{\sqrt2}} \\
&= \pmatrix{\frac12 & \frac12 \\ \frac12 & \frac12} \\
&= \frac12\pmatrix{1 & 1 \\ 1 & 1}
\end{split}
$$

From this we can put everything together to get our $R_M$
$$
\begin{split}
R_M(\vec p) 
&= (I - 2\vec v \vec v^T)\vec p \\
&=\pmatrix{1-1 & 0-1 \\ 0-1 & 1-1}\vec p \\
&=\pmatrix{0 & -1 \\ -1 & 0}\vec p
\end{split}
$$

Putting this altogether we get
$$
\begin{split}
R_L(\vec p) 
&= t_{-\vec u} \circ R_M\circ t_{\vec u}(\vec p) \\
&=t_{-\vec u} \circ R_M\Big(\vec p - \binom 10\Big) \\
&=t_{-\vec u}\Big(\pmatrix{0 & -1 \\ -1 & -0}(\vec p - \binom 10)\Big) \\
&=\pmatrix{0 & -1 \\ -1 & -0}\Big(\vec p - \binom 10\Big) + \binom 10 \\
&=\pmatrix{0 & -1 \\ -1 & -0}\Big(\binom xy - \binom 10\Big) + \binom 10 \\
&=\pmatrix{0 & -1 \\ -1 & -0}\pmatrix{x-1 \\ y+ 0} + \binom 10 \\
&=\pmatrix{-y \\ -x + 1} + \binom 10 \\
&=\pmatrix{-y +1 \\ -x + 1 }
\end{split}
$$

Giving us the final function
$$
\begin{split}
R_L\Big(\binom xy\Big) &=\pmatrix{-y + 1 \\ -x + 1}
\end{split}
$$
## Closing Problem
**Problem:** Write an affine map from the triangle with vertices $(0,0)$, $(4,0)$, $(0,3)$ to the triangle with vertices $(4,3)$, $(0,3)$, $(4,0)$.

The first thing to do is write down/visualise these sets of points.
![[isometry_closing_problem_points.png]]

After doing this we can see that the operation to turn the red points to the blue points can be described as one of A rotation of $180\degree$ or $\pi$ around the midpoint of the line containing the points $(0,3),\;(4,0)$, which is $(2, \frac32)$

We can now understand this as the following composition
$$
t_{-\vec u} \circ r_\pi\circ t_{\vec u}
$$
Where $u=-(2, \frac32)$, $r_\pi$ represents a rotation around the origin of $\pi$ and $t$ represents a translation by the subscript vector.  

We can then get the rotation matrix by considering where the images of the standard basis vectors are
$$
r_\pi = \pmatrix{-1 & 0 \\ 0 & -1}
$$
So the full map $A$ is given by
$$
\begin{split}
A(\binom xy) 
&= \pmatrix{
-1 & 0 \\ 
0 & -1
}\big(\binom xy+ \binom{-2}{\frac32}\big) + \binom{2}{\frac32} \\
&= \pmatrix{
-1 & 0 \\ 
0 & -1
}\binom{x-2}{y-\frac32} + \binom{2}{\frac32} \\
&=\binom{-x+2}{-y+\frac32}+\binom{2}{\frac32} \\
&= \binom{-x+4}{-y + 3}
\end{split}
$$