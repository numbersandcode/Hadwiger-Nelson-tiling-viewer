# Six-color coverage in seven periodic tilings

Erik deNeve · 21 December 2026

[H-N Tiling Viewer v1.16](Beta_TilingViewer_v1.16.html)

Open **Compare all** for the seven rows in §1. Choose a tiling and press **R** or select **Base gap** to center its largest remaining region. Section 7 works through two area calculations and a unit-distance test.

The forbidden distance is one. Each drawing raises two questions. How much of the plane do six colors cover? Can the whole remainder take a single seventh color?

The facing tips of two base gaps in Sparse Seventh are exactly one unit apart. The tips themselves belong to ordinary tiles, so the boundary convention matters. In Levy Ezra’s PC6 the gaps contain two *interior* points a unit apart. No choice of boundary convention can remove that pair.

## 1. Area per period

Let $P$ be a fundamental region of area $A$ for a periodic coloring. Write $C_1,\ldots,C_6$ for six disjoint measurable color classes, each avoiding unit distance. The area left over in one period is $G=A-\sum_{i=1}^6 |C_i\cap P|$. In the viewer, red means that all of the remainder takes color seven. White marks gaps left unassigned. The boundaries have area zero in all seven examples.

**Base gap** (R) centers a region of largest area left by the first six colors. Compare individual regions by area, ignoring their boundaries. In a complete coloring the seventh color fills these regions. In Isbell’s tiling all the hexagons have equal area, and the viewer centers one of color seven. In Parts’ two-gap construction the base gap is type A. In PC6 and PC6∗ it lies between facing tile bases.

$$
u_{\rm gap}=G/A,\qquad c_6=1-u_{\rm gap},\qquad
\rho=\frac A G,\qquad
R_6=\frac{A-G}{G}=\rho-1,\qquad
c_6=\frac{R_6}{1+R_6}.
$$

The viewer gives the ratio $R_6$ of colored area to remaining area. The papers generally give $\rho$, the ratio of the whole area to the remainder. The difference is exactly one. For example, in PC6∗ each unit of white area corresponds to 17,005.19642663 units of colored area, or 17,006.19642663 units in all.

The comparison uses the six largest classes of each complete coloring and the six given classes of each partial coloring.

| Tiling | Remainder | $R_6$ | $\rho$ | Six colors (%) | Remainder (%) |
|:--|:--|--:|--:|--:|--:|
|PC6∗, circular arcs|Gaps|17,005.19642663|17,006.19642663|99.994119790370|0.005880209630|
|Ezra, PC6|Gaps|17,001.69575540|17,002.69575540|99.994118579698|0.005881420302|
|Sparse Seventh|Color 7|14,330.19907845|14,331.19907845|99.993022216812|0.006977783188|
|Parts, aligned 6+1|Color 7|6,042.11246788|6,043.11246788|99.983452235825|0.016547764175|
|Parts, two gaps (reconstructed)|Gaps|6,991.16549031|6,992.16549031|99.985698279004|0.014301720996|
|Pritikin, diamonds|Gaps|6,196.08338850|6,197.08338850|99.983863376732|0.016136623268|
|Isbell, regular hexagons|Color 7|6.00000000|7.00000000|85.714285714286|14.285714285714|

The two rows for Parts illustrate the tradeoff. In the aligned construction the small secondary gaps disappear, but the base gaps grow enough to increase the total area left by the six colors. Those base gaps can all take color seven. The two-gap row uses the rounded data in §3.3. Parts reports $\rho\simeq6992.16555$ for the original calculation.

### What the area implies for a finite set

Translate the tiling uniformly over one period. Each of $N$ specified points has probability $G/A$ of missing the six colors, so the expected number missed is $N/\rho$. The events need not be independent. If $N<\rho$, the expectation is less than one and some translate misses no points.

Thus any set of at most $\lceil\rho\rceil-1$ points admits a proper six-coloring. The cutoff is 17,002 for PC6 and 17,006 for the circular-arc variant PC6∗. The translate may depend on the point set.

## 2. Sparse Seventh

### 2.1 Coordinates and defining system

Both contact radii equal one in the stationary solution of *Sparse Seventh*. Let $t$ measure height and $x$ horizontal displacement from the center of the base gap. The two walls can lie on the same side of the vertical axis, so their $x$ coordinates are signed. Write

$$
S(z)=\sqrt{1-z^2},\quad S'(z)=-z/S(z),\qquad
L(z)=\tfrac12(zS(z)+\arcsin z).
$$

The ten parameters solve six contact equations and four stationarity equations. The following decimals are the centers of the intervals used to isolate the root. Each interval has radius $10^{-61}$.

~~~text
a   .86292399460858413607062055572868954110554627458746388058756260539
b   .96902067774523482388053270806078640473198025996291193077332194901
Y   .5168639589006727471679445219725707245900233420332414275840817799
d   .011580762897414365412611936282075874131283872705797591496029438972
p  -.0061669775918667486227913016072928524053590672193647676856838323619
h  -.0017814277712282243342141747337227672186870461566945131701372905611
k   .001548218220420986907623814723517522873209455686204033888540176367
j   .0077161680427423041273056692042232745341358405265259812623750802119
q   .013900206227370157558197434826962132436429436755405341066938687729
T   .016881407250210731498395702273850352786456601055403211304460919359
~~~

Define

$$
\begin{aligned}
D&=a+b,& H&=3Y/2,&u&=Y/2-d,& v&=Y-d,&V&=Y+d,\\
w&=k+q,&\alpha&=(H+w)/2,&\lambda&=w-T,&m&=S'(\alpha),\\
f&=S(u-T)-b,&e&=2S(\alpha)-D-f-m\lambda.
\end{aligned}
$$

For orientation, $D\simeq1.831944672353819$, $H\simeq0.775295938351009$, $f\simeq0.0041770857177083$, $m\simeq-0.4304443544395425$ and $\lambda\simeq-0.0014329828024196$. The height $u$ is local to this construction.

The elementary branches are

$$
\begin{aligned}
A(t)&=a-S(v-t), & U(t)&=S(v+t)-a,\\
B(t)&=b-S(u-t), & J(t)&=S(u+t)-b,\\
K(t)&=2S((H+t+T)/2)-D-f, & E(t)&=e+mt,\\
Z(t)&=a-S(V-t), & M(t)&=f+m(t-T).
\end{aligned}
$$

The six contacts are

$$
\begin{aligned}
A(p)&=U(p),& U(h)&=K(h),& E(k)&=J(k),\\
J(j)&=B(j),& Z(q)&=M(q),& (Y-T)^2+f^2&=1/4.
\end{aligned}
$$

The right wall follows eight pieces. At $t=\lambda$ the line $E$ is tangent to $K$. At $t=-d$ the two circular pieces agree because $v+d=V-d=Y$.

$$
X(t)=\begin{cases}
M(-t)&-T\le t\le-q,\\
Z(-t)&-q\le t\le-d,\\
A(t)&-d\le t\le p,\\
U(t)&p\le t\le h,\\
K(t)&h\le t\le\lambda,\\
E(t)&\lambda\le t\le k,\\
J(t)&k\le t\le j,\\
B(t)&j\le t\le T .
\end{cases}
$$

A half-turn gives the left wall. The closed base gap is $-T\le t\le T$, $-X(-t)\le x\le X(t)$.

The **thin waist** is particularly simple. For $|t|\le\min(k,-\lambda)$ both walls use $E$, so their equations are $x=mt-e$ and $x=mt+e$. The horizontal width is constant, $2e\simeq0.000606868516$.

At the upper tip $(-f,T)$ the right wall follows the unit circle $B$ and the left follows the line $-M$. Their slopes $dx/dt$ are $-(u-T)/r$ and $-m$, with $r=S(u-T)$. The included angle is $\arctan((u-T)/r)-\arctan(m)\simeq36.584482^\circ$. At the lower tip $(f,-T)$ the two walls exchange roles.

The area of the base gap is $2I_0$, where $I_0=\int_{-T}^T X(t)\,dt$. Put $\beta=(H+T+h)/2$, $\ell=\lambda-h$, $c=2p-k+q$. Integrating the eight pieces gives

$$
\begin{aligned}
I_0={}&ac+b(h+T-2j)-\ell f+2(T-q)S(\alpha)-2L(Y)\\
 &+L(v-p)+L(v+h)-L(v+p)+4[L(\alpha)-L(\beta)]\\
 &+L(u+j)-L(u+k)-L(u-j)+L(u-T)+L(V-q).
\end{aligned}
$$

For the last four equations define

$$
\begin{aligned}
s&=S'(u-T),\qquad \mu=(k-p-j)/f,\\
X_1&=S(v-p)+S(v+h)-S(v+p),\\
P_1&=S(u+j)-S(u+k)-S(u-j)+S(u-T)-\ell s,\\
M_1&=2[S(\alpha)-S(\beta)]+(T-q)m .
\end{aligned}
$$

The stationarity equations are

$$
\begin{aligned}
0={}& I_0-cD,\\
0={}&-2S(Y)+X_1+P_1/2+S(V-q)+3M_1/2-cD/Y
       +\mu[2(Y-T)+fs],\\
0={}&-X_1-P_1+S(V-q)-2\mu fs,\\
0={}&\ell s+2[S(\alpha)-S(\beta)]-2\mu(Y-T+fs).
\end{aligned}
$$

These equations come from varying the fraction of the period occupied by the base gaps, subject to the six contacts. Since the terms of $c$ nearly cancel, it is useful to evaluate $\rho$ in two ways. The first equation gives $\rho=DY/(2I_0)=Y/(2c)$. The distance checks are separate from the stationarity calculation.

### 2.2 Placing the tiles

Write $W(t)=K(t)$ up to $\lambda$ and $E(t)$ thereafter. For $u\le s_0\le v$, put

$$
z=\max(h,\min(k,\alpha-s_0,H+T-2s_0)),\qquad
C(s_0)=S(s_0+z)-W(z).
$$

Equivalently, $C(s_0)$ is the maximum of $S(s_0+t)-W(t)$ over $h\le t\le k$, with $C(u)=b$ and $C(v)=a$. The tile $\mathcal A$ consists of the horizontal intervals $I(y)\le x\le J_0(y)$ for $-d\le y\le v$, where

$$
I(y)=\begin{cases}
X(y)&-d\le y\le T,\\
f(2y-Y)/(Y-2T)&T\le y\le Y-T,\\
X(y-Y)&Y-T\le y\le v,
\end{cases}
\qquad
J_0(y)=\begin{cases}
D-C(y+Y/2)&-d\le y\le u,\\
C(y)&u\le y\le v .
\end{cases}
$$

Let $\mathcal B$ be the reflection $(x,y)\mapsto(x,Y-y)$ of $\mathcal A$, let $N(x,y)=(-x,y)$, and write $\mathcal P$ for the base gap. At every origin $O_{in}=(iD,iH+nY)$, $i,n\in\mathbb Z$, translate the shapes in the appropriate row of this table. Set $l=(-n)\bmod 3$ in $\{0,1,2\}$.

| Column | Label $1+l$ | Label $4+l$ | Label 7 |
|:--|:--|:--|:--|
| even $i$ | $\mathcal A$ | $N\mathcal B$ | $\mathcal P$ |
| odd $i$ | $\mathcal B$ | $N\mathcal A$ | $N\mathcal P$ |

The two halves of $J_0$ fit along the seam between adjacent columns. A rectangle of dimensions $2D$ by $3Y$ contains six base gaps. Each accounts for $0.00006607026883490231$ units of area out of $DY=0.94686617583979068476$.

**Boundary points.** Assign $z$ the eventual interior color of $z+\tau(2,1)$ as $\tau\downarrow0$. Local finiteness and transversality to the finitely many incident edges make the color well defined. For two points take the same sufficiently small $\tau$. Their distance is unchanged, and both colors are now realized in tile interiors. In particular, the two tips a unit apart belong to different ordinary colors.

**Distance checks.** The first checks after a parameter change concern the order of the pieces, the sign of the base gap width and the fit of the envelope. For the ordinary tiles the closed diameter must be at most one, and distinct copies of a color must be separated by at least one. Two columns already give the horizontal bound $2D-b-.009>1$. For the remaining comparisons, translate the shapes above by the stated periods. Keep only pairs whose bounding boxes are at most one unit apart. Check for overlap first. Then compare the line segments and circular arcs on the two boundaries. Check endpoint pairs, perpendiculars from each endpoint to the opposite piece, and common normals with both feet inside the pieces. In the parallel or concentric case one representative of each continuous family of common normals suffices.

Two consecutive base gaps together have diameter at most $\sqrt{(Y+2T)^2+.018^2}<1$. Different columns are separated by at least $D-.018>1$. For a difference of three or more rows the vertical distance is at least $3Y-2T>1$.

This leaves base gaps two rows apart. At the facing tips the absolute coordinate differences are $(2f,2(Y-T))$. Moving a combined vertical distance $s_0$ into the two base gaps increases the vertical difference by $s_0$ and can reduce the horizontal difference by at most $s_0$. Since $Y-T>f$, the minimum distance occurs at the tips. The last contact equation makes this minimum exactly one.

### 2.3 The four-variable calculation

The viewer solves for $(Y,d,k,q)$. For the local branch near the specified box, reconstruct all other variables by

$$
\begin{aligned}
z_1&=S(u+k),\quad z_2=S(V-q),\quad a=S(\alpha)+(z_2-z_1)/2,\\
c_0&=S(\alpha)-(z_1+z_2)/2+(Y-q)m,\quad
r_0=\frac{c_0m+\sqrt{(1+m^2)/4-c_0^2}}{1+m^2},\\
T&=Y-r_0,\quad f=c_0-mr_0,\quad r=S(u-T),\quad b=r-f,\\
A_0&=a^2+v^2,\quad B_0=b^2+u^2,\quad
p=-a\sqrt{(1-A_0)/A_0},\quad j=b\sqrt{(1-B_0)/B_0},\\
t_0&=Y/2+d+T,\quad W_0=r^2+t_0^2,\quad l_0=(3-W_0)/2,\\
h&=(t_0 l_0+r\sqrt{W_0-l_0^2})/W_0-v .
\end{aligned}
$$

Start Newton iteration at $(310,7,1,9)/600$ and substitute these expressions in the last four equations of §2.1.

The viewer also offers a finite iterate $x_7$. For updates $i=0,\ldots,6$ collect the terms $\sum n_z L(z)$ in $I_0$. Form $P=\prod_z(S(z)+{\rm i}z)^{n_z}$ and $t=\operatorname{Im}P/\operatorname{Re}P$. On this branch the angle sum is $\arctan t$. Replace it by $\sum_{j=0}^{2^i-1}(-1)^j t^{2j+1}/(2j+1)$, retaining the factor $1/2$ in $L$. For the Jacobian continue to use $L'=S$.

Both calculations give the same area to the precision in the table. The interval enclosure in §2.1 refers to the stationary root.

## 3. Aligned stacks

Reset $d=0$, $u=Y/2$, $H=3Y/2$, $D=a+b$. Keep the origins and ordinary label rule of §2.2. A right-facing ordinary tile has $0\le y\le Y$ with

$$
I(y)=\begin{cases}F(y)&0\le y\le T,\\0&T\le y\le Y-T,\\
F(Y-y)&Y-T\le y\le Y,\end{cases}
\qquad J_0(y)=C(\max(y,Y-y)).
$$

Reflect the tile across the vertical axis for its partner. The base gap has $|x|\le F(|y|)$ for $|y|\le T$ and area $A_{\rm base}=4\int_0^T F(t)\,dt$. In §3.3 a second gap occurs at each end of the outer seam.

For a straight edge joining $(l,x_l)$ to $(r,x_r)$ in $(t,x)$ coordinates, the integral is $(r-l)(x_l+x_r)/2$. For an arc $x(t)=a_0+\sigma\sqrt{R^2-(t-b_0)^2}$ it is

$$
a_0(r-l)+\sigma R^2\left[L((r-b_0)/R)-L((l-b_0)/R)\right].
$$

Write $\mathcal C_\sigma[(l,x_l),(r,x_r)]$ for an arc of radius $1/2$ through the two indicated points. Put $\Delta=(r-l,x_r-x_l)$, $s=\|\Delta\|$, $\nu=\sqrt{1-s^2}/(2s)$. In $(t,x)$ order its center is
$$
(b_0,a_0)=\tfrac12(l+r,x_l+x_r)+\sigma\nu(x_r-x_l,-(r-l)).
$$
Here $\sigma=\pm1$ has the same sign as in the integral formula.

### 3.1 Pritikin’s diamond-shaped base gaps

Use $Y=.5$, $T=.013622$, $M=2.49557$, $J=\sqrt{1+M^2}-T$. The heptagon and diamond follow from
$$
a=(J-Y)/M,\qquad b=(J-u)/M,\qquad
F(t)=(T-t)/M,\qquad C(y)=(J-y)/M.
$$

Thus $A_{\rm base}=2T^2/M$, $DY=0.92157212791110520820$ and $\rho=MDY/(2T^2)$. Pritikin includes the tile boundaries in the exceptional set, which does not change its area. The centers of diamonds two rows apart have distance $2Y=1$. The diamonds therefore cannot all take one color.

### 3.2 The outer seam in Parts’ two constructions

Use the symbols $n,m,p,q$ locally, independently of §2. The quadrant passes successively through $(0,r),(n,q),(m,p),(T,0)$ in $(t,x)$ order. The segment from $(n,q)$ to $(m,p)$ is straight. To define the outer seam set

$$
\alpha=(H+n+m)/2,\quad M=\alpha/S(\alpha),\quad
s_1=\alpha-m,\quad s_2=H-s_1,\quad c_1=D/2+M(m-n)/2 .
$$

On $[s_1,s_2]$ use $C(t)=c_1-M(t-s_1)$. For the circular continuation from a specified $(l,x_l)$ to $(s_1,c_1)$ let $d_x=x_l-c_1$, $d_t=l-s_1$, and
$$
R_c=-\frac{d_x^2+d_t^2}{2[S(\alpha)d_x+\alpha d_t]},\qquad
C(t)=c_1-R_c S(\alpha)+\sqrt{R_c^2-(t-s_1+R_c\alpha)^2}.
$$
Complete the seam by $C(H-t)=D-C(t)$ on $[s_2,H-l]$. The two arcs meet the middle segment tangentially. The area alone does not determine this seam.

### 3.3 Parts’ two gaps

The reconstruction treats the following rounded coordinates from §2.3 of Parts’ paper as exact inputs.

~~~text
Y = .5            x = .9220971880   z = .0500073975
T = .0133435475   n = .0033448254   m = .0099987220
r = .0054885277   q = .0035745405   p = .0008269367
cut = .0005758591                   tip = .0005111915
~~~

Put $a=x-z$, $b=x+z$. For $F$ take $\mathcal C_-$ through the first two points of §3.2 and $\mathcal C_-$ through the last two, with the indicated straight segment between them. Use $l=u+n$, $x_l=b-4zn/Y$. Add the two ends of the outer seam

$$
C_{\rm head}=\mathcal C_+[(u,b-{\rm tip}),(l,x_l)],\qquad
C_{\rm tail}=\mathcal C_+[(Y-n,D-x_l),(Y,a-{\rm cut})].
$$

At height $t$ relative to a site, $|t|\le n$, the secondary gap near $a$ has endpoints
$$
L_B(t)=C_{\rm tail}(Y-|t|),\qquad R_B(t)=D-C_{\rm head}(u+|t|).
$$
The second copy is $(x,t)\mapsto(D-x,u+t)$. Outside these end intervals the two seam pieces match. Consequently
$$
A_B=2\int_0^n(R_B-L_B)\,dt,\qquad
u_{\rm gap}=(A_{\rm base}+2A_B)/(DY).
$$
Each site has one base gap and two secondary gaps. Their individual areas are $A_{\rm base}\simeq.00012466920296476961$ and $A_B\simeq.00000360328208732260$, with $DY=.9220971880$. The rounded inputs suffice to reproduce the drawing and its area. They cannot certify strict inequalities for the unrounded construction.

### 3.4 Parts’ aligned 6+1 coloring

In §2.4 of Parts’ paper the secondary gaps close up. Set $l=u$, $x_l=b$. The viewer uses

~~~text
Y = .5143908363766207182309249511991505125118610433915935
n = .0038562708855350536567358487563887523556083684582002
m = .0115262525653350782754698678006993479503888547389019
~~~

Set $T=Y-1/2$, $b=S((1-Y)/2)$, $p=b-S(u-m)$, $q=p+M(m-n)$, $a=q+S(Y-n)$, $r=a-S(Y)$. Use
$$
F(t)=\begin{cases}
a-S(Y-t)&0\le t\le n,\\
p+M(m-t)&n\le t\le m,\\
b-S(u-t)&m\le t\le T .
\end{cases}
$$
The contact equation is $a+b+p+q=2S(\alpha)$. In the aligned limit the tips two rows apart satisfy $2(Y-T)=1$. Apply the common displacement rule of §2.2 to the boundaries. The area of the base gap is $0.00015610503351027775$ and the area per site is $DY=0.94336027430464850219$.

To recover the limiting parameters, solve for $(n,Y,\kappa)$ near the values above with $m=3n-\kappa Y$, $T=Y-1/2$ and $b=S((1-Y)/2)$. Define

$$
\begin{aligned}
\Psi={}&L(Y-n)-L(Y)+(m-n)S(\alpha)\\
 &+L(Y/2-T)-L(Y/2-m)+(T-4n+\kappa Y)b .
\end{aligned}
$$

Solve $\Psi=\partial_n\Psi=\partial_Y\Psi=0$ after making the substitutions above. Then $\rho=1/(2\kappa)$.

The viewer uses the circular seam. A quadratic alternative with the same base gap area is $c(t)=D/2-M(t-H/2)-\gamma(s_1-t)_+^2+\gamma(t-s_2)_+^2$, where $\gamma=(D/2+M(H/2-u)-b)/(s_1-u)^2$ and $x_+=\max(x,0)$. In either case the seam must satisfy $S(y+t)-F(t)\le C(y)\le S(y-t)+F(t)$ for $u\le y\le Y$, $0\le t\le T$.

For the circular seam $R_c\simeq5.12095990$. On the first arc $|C''|\le1/(R_c S(\alpha)^3)<1$ and reflection gives the same bound on the final arc. For fixed $t$, $C(y)-S(y-t)$ is convex, so its maximum occurs at an endpoint. This reduces the upper inequality to two endpoint tests.

For the lower inequality on $y<s_1$ the slope order places the maximum of $S(y+t)-F(t)$ at $t=m$. The tangent to $S(y+m)-p$ at $y=s_1$ agrees with the straight segment. Since $S''\le-1$, the graph of $S(y+m)-p$ lies below the first arc. For $y\ge s_1$ the seam lies on or above the extended straight segment and $F(t)\ge p+M(m-t)$. Adding these two lines gives the tangent upper bound on $S(y+t)$ at $\alpha$.

## 4. Isbell’s seven equal classes

Let $e_1=(1,0)$, $e_2=(1/2,\sqrt3/2)$ and $e_3=e_2-e_1$. For spacing $s$, center a regular hexagon at $s(ie_1+je_2)$, $i,j\in\mathbb Z$, by translating
$$
\{p: |p\cdot e_k|\le s/2,\ k=1,2,3\}.
$$
The hexagon has circumradius $s/\sqrt3$ and area $\sqrt3\,s^2/2$. Take $s=\sqrt3/2$ and give the cell at $(i,j)$ the label $1+((i+3j)\bmod7)$. For a nonzero same-label displacement $i=-3j+7k$, so $i^2+ij+j^2=7(j^2-5jk+7k^2)\ge7$. Distinct cells of one color are therefore separated by at least $\sqrt7\,s-1>1$.

Within one hexagon any two interior points are less than a unit apart. Assign boundary points by the common displacement of §2.2. The viewer centers the base gap at $(i,j)=(-1,0)$, which has label seven. All seven classes have the same area, giving $R_6=6$ and $\rho=7$.

## 5. Ezra’s alternating bands

PC6 denotes Levy Ezra’s polygonal construction. PC6∗ denotes the variant with circular arcs. Their common placement rule allows a separate comparison of base gaps and wave gaps.

### 5.1 The prototype and its twelve copies

Here $x$ runs along the base and $y$ measures height. The PC6 coordinates are integer multiples of $10^{-12}$ of the unit distance, called ticks. For PC6∗ the parameters in §6.2 are in unit lengths, with $H=P$ and $H_0=0$. The only role of $H_0$ is to set the vertical origin.

| Model | $h$ | $w=2h$ | Pitch $H$ | Offset $d$ | $H_0$ | Base / wave knots |
|:--|--:|--:|--:|--:|--:|--:|
| Levy Ezra PC6 |250000000001|500000000002|1843689543565|21565535028|921844771782|27 / 43|

For PC6, linearly interpolate each of the two lists in Appendix A by increasing $x$ to define the signed base $b(x)$ and the wave $f(x)$. Between consecutive knots $(x_i,y_i),(x_{i+1},y_{i+1})$ use $y_i+(y_{i+1}-y_i)(x-x_i)/(x_{i+1}-x_i)$. For PC6∗ replace the interpolants by the line and circle profiles of §6. Both use the same coordinate axes. The prototype is $0\le x\le w$, $b(x)\le y\le f(x)$.

For $r\in\{0,1\}$, $j\in\{0,1,2\}$, $\sigma\in\{1,-1\}$, let $e=(-1)^r\sigma$. The twelve copies have coordinates and labels

$$
\begin{aligned}
X&=(j-1)w+3rh+\mathbf1_{e<0}(w+d)+ex,\\
Y&=rH-H_0+\sigma y,\\
c&=j+1+3\mathbf1_{\sigma<0}.
\end{aligned}
$$

Repeat by $(3w,0)$ and $(0,2H)$. When moving a tile into the period rectangle, translate all its vertices by the same period vector. Reducing vertices separately modulo the period can introduce spurious edges. For counterclockwise output reverse the vertex cycle if $e\sigma<0$.

For PC6 the strict inequalities on closed polygons proved below allow a tie on a common boundary to go to the least incident label. Leave the rest of the plane uncolored.

### 5.2 Where the area changes

Write $B=\int_0^w b(x)\,dx$, $F=\int_0^w f(x)\,dx$. There are twelve tiles in area $6wH$. Thus

$$
u_A=\frac{2B}{wH},\qquad u_B=1-\frac{2F}{wH},\qquad
u_{\rm gap}=u_A+u_B=1-\frac{2(F-B)}{wH}.
$$

For PC6, twice the integral of a profile is the integer $\sum_i(x_{i+1}-x_i)(y_i+y_{i+1})$ in square ticks. For PC6∗ the circular pieces have the antiderivative given by $L$ in §2.1 after a shift and rescaling. The two calculations give

$$
u_{\rm PC6}=\frac{54217565558311843657}{921844771786187379087130},
\qquad
17006.1964266300385169347<1/u_{\rm PC6^*}<17006.1964266300385169348.
$$

| Percentage of period | PC6 | PC6∗ |
|:--|--:|--:|
| Base gaps |0.00555527518706|0.00555288672913|
| Wave gaps |0.00032614511468|0.00032732290102|
| All gaps |0.00588142030173|0.00588020963014|

The base gaps shrink by about $0.00000239$ percentage points of the plane. The increase in the wave gaps offsets about half of this saving. The net decrease is $0.00000121067159$ percentage points, or $0.02058468\%$ of the original uncovered area. This raises $\rho$ by $3.50067123$.

The viewer’s **P** and **Q** presets give a direct check on the seventh color. The table uses unit lengths in both rows, with the PC6∗ offset $d$ from §6.2.

| Model | $P_x$ | $Q_x$ | Common $y$ | Verification |
|:--|--:|--:|--:|:--|
| PC6 | $-.4995$ | $.5005$ | $-.9175$ | Ray crossing in integer ticks |
| PC6∗ | $d/2$ | $d/2+1$ | $0$ | Facing bases (§6.3) |

For PC6, multiply the coordinates by $10^{12}$ and form the polygons of §5.1 from Appendix A. For each point keep all period translates whose bounding boxes contain it. Check that the point lies on no segment. Count crossings of a rightward horizontal ray with each polygon, ignoring horizontal edges and counting a nonhorizontal edge only when the ray height lies in $[y_{\min},y_{\max})$. Compare the crossing abscissa to the point by clearing the positive height difference. Every count is even.

In each row $Q-P=(1,0)$ and both points lie in the interiors of gaps. Filling all the gaps with one color would therefore require changing at least one of the six original classes.

### 5.3 Distance tests

Convert all lengths to unit scale for the following formulas. Opposite rows must satisfy

$$
b(x)+b((d-x)\bmod w)\ge0\quad(0\le x\le w),
\qquad f(x)+f(x+h)\le H\quad(0\le x\le h).
$$

At a wrap, check both one-sided limits. For $0\le x,z\le w$ the two distance inequalities are

$$
\begin{aligned}
f(x)-b(z)&\le S(x-z) &&\text{(diameter)},\\
f(x)-b(z)&\le H-S\big(\min(h-d+x+z,5h+d-x-z)\big)
 &&\text{(neighbor separation)} .
\end{aligned}
$$

The first inequality compares the wave with its own base. The second compares it with the two nearest reflected bases of the same color in the next band. If the horizontal separation alone is at least one, that comparison needs no vertical clearance. The remaining copies can be checked by bounding boxes.

The base is signed. It can dip below zero if the facing base recedes far enough. For polygons, checking only the knots can miss a closest pair consisting of a vertex and a point inside an edge.

To check for overlap, split the twelve PC6 polygons into $x$-monotone chains. Include all translates meeting a common period rectangle. Cut vertical strips at the vertex abscissae and compare the vertical order of the chains at both ends of each strip. Linearity gives the order throughout each strip. The diameter of a polygon is the maximum distance between vertices, since taking its convex hull preserves diameter.

For distinct copies of a color, enumerate period shifts for which both coordinate gaps between boxes are less than or equal to one. For each candidate pair in PC6, the two boxes are disjoint in at least one coordinate. For disjoint polygons the minimum distance occurs between a vertex of one and a segment of the other. Check both orders. With vertex $p$, segment $[a,b]$, $v=b-a$ and $z=p-a$, an interior projection gives
$$
0<z\cdot v< v\cdot v,\qquad
\operatorname{dist}(p,[a,b])^2=\frac{\det(v,z)^2}{v\cdot v}.
$$
Otherwise use the nearer endpoint. Clear the denominator and compare the squared distances, in square ticks, with $10^{24}$. Each within-tile maximum lies strictly below this threshold and each between-copy minimum strictly above it. A shoelace sum independently reproduces the total uncovered area.

### 5.4 Locating the contacts

The optimization keeps Ezra’s placement rule fixed while varying the width, offset, pitch and both profiles together. The area calculation follows Parts in treating the two kinds of gap separately. As in Sparse Seventh, the intervals of tangency determine much of the shape. A polygonal approximation helps locate them before solving for the arcs in §6.

Fix $w,d$ and the horizontal positions of the knots. The ordinates and $H$ are then the unknowns. For a trial value $\tau$ of $\rho$, minimize $wH(1-1/\tau)+2(B-F)$. A feasible negative value gives $\rho>\tau$.

Start with both facing inequalities. Find any violations of the diameter and separation conditions, including extrema in segment interiors, and add the corresponding linear constraints. Insert knots where the active constraint changes. After rounding the vertices to ticks, repeat all distance tests on the rounded polygons.

### 5.5 A bound at two widths

The bound uses the alternating bands of §5 in Ezra’s paper. There are three columns with the signs and labels of §5.1, an even number of bands, horizontal positions repeating every two bands, $0\le d\le h$, and positive pitches of mean $H$. Each tile fills the vertical intervals between two integrable profiles. The profiles can vary from tile to tile.

Assume the facing rows stay in order, with the outward same-color base above the current wave. Each tile has diameter at most one and distinct tiles of one color are separated by at least one. The first two cases are $h=1/4$ and $h=0.250000000001$. Section 6.4 treats the full range $1/2\le w\le1$ under the same hypotheses.

Let $b,f$ now denote the average profiles and put $\mathcal L=hH+\int_0^w(b-f)$. The comparisons in §5.3 pair tiles by permutations, so summing them gives the same inequalities for the averages. The uncovered fraction is $\mathcal L/(hH)$. For Ezra’s seven interval pairings, listed in §6.4, set
$$
\lambda=h/17006.1965,\quad \ell=a+b_0-\lambda,\quad n=d/2+a-m,
\qquad J(r,s)=\tfrac12[L(r)-L(r-2s)] .
$$
Their unused base intervals have nonnegative integral by reflection. The unused wave intervals pair under half-width translation and contribute at most $H/2$ times their length. Integrating the selected inequalities gives
$$
\begin{aligned}
\mathcal L-\lambda H\ge{}&
(n-a)S(h-\lambda+2a-d/2+m)\\
&+(m-b_0)S(2h-d+m-b_0) + 2\ell S((3h-\lambda)/2+m+a)\\
&-J(2h,a)-J(2h,m)-J(h+\lambda-2m,n+b_0).
\end{aligned}
$$
For each of the two values of $h$, interpolate the twelve rows in Appendix B with $\lambda=h/17006.1965$. At order $N=19$ the lower polynomial has Bernstein coefficients greater than $10^{-13}$ on all eleven intervals. Hence $\mathcal L>\lambda H$ and $\rho<17006.1965$.

The half-width used for PC6∗ exceeds $1/4$ by $10^{-35}$. The two calculations above therefore do not by themselves bound the construction in §6.

<a id="pc6-star"></a>

## 6. PC6∗ with circular arcs

In the viewer the base gap runs diagonally between facing tile bases. The facing waves enclose chevrons. Here are their areas before division by $wP$.

| Region | Area per $wP$ |
|:--|--:|
| Site | 0.921844848911080147 |
| Base gaps | 0.000051189000278309 |
| Wave gaps | 0.000003017409302352 |
| Total gaps | 0.000054206409580661 |

### 6.1 Contact constraints

Use §5.1 with $H=P$, $H_0=0$ and $w=2h$. In this section $B$ and $F$ denote the base and wave *profiles*. In §5.2 the same letters denoted their integrals. Take the open regions between the graphs, omitting vertical joins and endpoints of area zero. As before, $S(t)=\sqrt{1-t^2}$.

The greatest height allowed by the two contact tests against a fixed base is
$$
U(x)=\min_{0\le z\le w}\left\{
 B(z)+S(x-z),\
 P+B(z)-S\left(\min(h-d+x+z,5h+d-x-z)\right)
\right\}.
$$
For $0\le x\le h$, let $E(x)=P-U(x)-U(x+h)$. On a pair of free wave intervals take
$$
F(x+h)=U(x+h),\qquad F(x)=\min\{U(x),P-U(x+h)\}.
$$
The sum is then $\min(P,U(x)+U(x+h))$, the largest value allowed by the two caps and the facing condition. If the whole wave is free, the wave gaps contribute $2\int_0^h\max(0,E(x))\,dx$ per site. On an interval where the two heights add to $P$, shifting the shared seam leaves the area unchanged.

For the parameters of §6.2, $|B|<.008$, $1/2<w<.52$ and $P>1.84$. In the diameter test, the more distant endpoint of the base is at least $w/2$ away horizontally, giving $U\le .008+S(w/2)<.99$. The lower bound is $\min(S(w)-.008,P-1-.008)>.80$. Trimming to $P-U(x+h)$ still leaves a height above $.80$. These bounds also hold for the explicit wave pieces below.

Thus $w^2+.19^2<1$ bounds the squared distance between two base points or two wave points of one tile. The mixed test takes care of the remaining pairs by convexity on vertical slices. In the same band, translates of one color have horizontal clearance $2w>1$. In the next band the two nearest horizontal offsets occur in $U$. Reverse the comparison for the band on the other side. At two or more bands of separation the vertical clearance is at least $2P-.008-1>1$. Taking interiors excludes equality at the boundary. The facing inequalities of §5.3 keep the interiors disjoint.

### 6.2 Defining PC6∗

Each side of the base gap consists of three circular arcs of radius $1/2$ and four straight segments. A half-turn exchanges the sides. A separate straight segment connects one base gap to the next. The areas above include an inward displacement of $10^{-29}$ on each profile.

The radius $1/2$ comes from the diameter condition. Suppose a contact persists over an interval with $z=2Z-x$. Then
$$
 F(x)-B(2Z-x)=S(2(x-Z)).
$$
At an interior contact, tangency gives $F'(x)=B'(2Z-x)=S'(2(x-Z))$. Integration gives $F=C+\tfrac12 S(2(x-Z))$ and $B=C-\tfrac12 S(2(x-Z))$ on the matched intervals. For a separation contact with $x+z$ constant the contact angle stays fixed, giving two straight segments. Section 6.3 also checks pairs outside the matched intervals.

The following six decimals are exact inputs. The length $b$ here is the parameter $b_0$ of §5.5.

~~~text
h     .25000000000000000000000000000000001
d     .0215645251889904464844702180041360678102323604863316
a     .0019423255815396238772469854071853145395984555350021
b     .0008423512190221130906562694820320250739885591712406
m     .0050748598272535373428648129620424538927073953993801
lam   .0000147005240753614063667993110289528570071539721674
~~~

Put $\lambda=\mathrm{lam}$ and
$$
\begin{aligned}
\ell&=a+b-\lambda,&p&=a+\ell,&n&=d/2+a-m,\\
L&=d+p-n-b,&K&=h-b+d+p,\\
X&=h-\lambda+2a-d/2+m,&Y&=2h-d+m-b,&Z&=(3h-\lambda)/2+m+a .
\end{aligned}
$$
Use $s(t)=-t/S(t)$ and $J_c(u)=\tfrac12 S(2(u-c))$. For a trial $A$ construct a continuous unpadded base $B_A$ starting at $B_A(0)=A$. Each line continues from the previous value. For $C-J_c$, choose $C$ to match the left endpoint. The connector goes linearly from $B_A(d+p)$ to its negative.

| Piece | Interval | Rule |
|:--|:--|:--|
| 1 | $[0,m]$ | $C_1-J_h$ |
| 2 | $[m,2m-b]$ | line of slope $s(Y)$ |
| 3 | $[2m-b,2m-b+\ell]$ | line of slope $s(Z)$ |
| 4 | $[2m-b+\ell,L]$ | line of slope $s(X)$ |
| 5 | $[L,d+p]$ | $C_5-J_{K/2}$ |
| 6 | $[d+p,w-p]$ | connector |
| 7 | $[w-p,w-a]$ | line of slope $-s(Z)$ |
| 8 | $[w-a,w]$ | $C_8-J_h$ |

With $B_0$ the trial for $A=0$, take
$$
\begin{aligned}
 P &= B_0(d+p)+S(K-2(d+p))-B_0(m)+S(Y),\\
 A &= \tfrac12[B_0(w-a)+S(w-2a)-B_0(L)-P+S(X)] .
\end{aligned}
$$
Numerically $P=1.843689697822160293211634877044\ldots$ and $A=.006055302971534341276335113611\ldots$. Rebuild the base at this $A$. With $U$ calculated on the unpadded $B_A$, define the unpadded wave as follows.

| Interval | Wave |
|:--|:--|
| $[0,a]$ | $C_8+J_h(x)$ |
| $[a,n]$ | $P+B_A(L+a-x)-S(X)$ |
| $[h-m,h-b]$ | $P+B_A(m+h-b-x)-S(Y)$ |
| $[h-b,h+n]$ | $C_5+J_{K/2}(x)$ |
| $[w-m,w]$ | $C_1+J_h(x)$ |
| $[n,h-m]$ and its translate by $h$ | free rule in §6.1 |

Finally raise $B_A$ by $\varepsilon=10^{-29}$ and lower both halves of the wave by $\varepsilon$. Leave ambiguous endpoints open. The interval tests in §6.3 include this allowance for rounding.

The **thin waist** lies on piece 3. The interval $[2m-b,2m-b+\ell]$ contains $d/2$ in its interior. Near $x=d/2$ the facing edges $B(x)$ and $-B(d-x)$ are therefore straight with the same slope $s(Z)$. In PC6 the corresponding check is to locate $d/2$ between the base knots at 9,480,714,598 and 12,084,820,430 ticks in Appendix A.

### 6.3 Verification of the arcs

Each base arc has signed radius $-1/2$. To compute $U$, first test the endpoints of every base piece against both constraints. For $C-J_c(z)$ the interior diameter candidate occurs at $z=2c-x$ and has value $C+J_c(x)$. A straight base piece needs just its endpoints for the diameter test.

For separation use $x+k+z$ with $k=h-d$ or $k=-5h-d$. On an arc the interior candidate satisfies $x=2c-3z-k$ and has height $P+C-\tfrac32 S((x+k+c)/(3/2))$. On a line $C+sz$ it satisfies $z=-s/\sqrt{1+s^2}-x-k$ and has height $P+C-s(x+k)-\sqrt{1+s^2}$. Keep each candidate only where its contact belongs to the base piece. The nearer horizontal offset has magnitude at most $3h<.8$. An offset of magnitude greater than $.8$ can therefore be discarded.

All comparisons now involve a line or a signed arc $C+R S((x-c)/|R|)$. For a sum of two arcs with signed radii $R_1,R_2$, the only possible isolated stationary point is
$$
 x=\frac{c_1 R_2+c_2 R_1}{R_1+R_2}.
$$
If $R_1+R_2=0$, the sum is monotone or constant. For the sum of an arc and a line of slope $s$ the candidate is $x=c+Rs/\sqrt{1+s^2}$. Include both endpoints of the common domain. For a difference, negate the second summand first. Each interval endpoint is rounded outwards to a multiple of $10^{-95}$.

The checks on unpadded profiles give both facing-base sums greater than $-\varepsilon$, every specified wave below $U+\varepsilon$, each specified facing wave sum below $P+\varepsilon$, and $U(x)+U(x+h)>P-\varepsilon$ throughout the free interval. Padding suffices for all constraints. The free interval contributes an additional deficit between zero and $2(h-m-n)\varepsilon$ to the area per site, beyond the uniform padding. Integrate the base and the five explicit wave sections using §2’s circular primitive. This gives
$$
17006.1964266300385169347 < \rho_{\rm PC6^*} < 17006.1964266300385169348.
$$
At $y=0$ the points with abscissae $d/2$ and $d/2+1$ are strictly between facing bases after reduction modulo $w$. This gives the PC6∗ pair in §5.2.

### 6.4 A bound for all widths in the alternating bands

Retain the hypotheses of §5.5 and allow $1/2\le w\le1$, $0\le d\le h=w/2$. The diameter bound gives $w\le1$. When the facing ends of horizontally repeated tiles of the same color overlap in height, separation gives $2w\ge1$. For general profiles the lower bound on $w$ is an explicit hypothesis.

Put $C_*=17006.1964266300385169348$, take $\lambda=h/C_*$ and denote the right side of the inequality in §5.5 by $\Phi$. Use $b=b_0$ and compute $\ell,p,n,L,X,Y,Z$ by the formulas of §6.2 for each interpolated row of Appendix B. Here $b$ denotes a scalar, distinct from the profile $b(x)$. Put $t=(h+\lambda)/2+d-m$. Ezra’s seven pairings are as follows. The variable $x$ runs over the interval in the first column.

| Wave abscissa | Base abscissa | Constraint |
|:--|:--|:--|
| $[0,a]$ | $w-x$ | diameter |
| $[a,n]$ | $L+a-x$ | separation |
| $[h-m,h-b]$ | $m+h-b-x$ | separation |
| $[h-b,h+n]$ | $d+p+h-b-x$ | diameter |
| $[w-m,w]$ | $w-x$ | diameter |
| $[t,t+\ell]$ | $2m-b+\ell+t-x$ | separation |
| $[t+h,t+h+\ell]$ | $w-a+t+h-x$ | separation |

These base images partition $[0,d+p]\cup[w-p,w]$. Unused intervals pair under reflection on the base and translation by $h$ on the wave. Their integrals give the facing bounds in §5.5. Use the first horizontal offset for the first three separation rows and the second for the last. The proof uses only the selected offsets, all at most one. Integration gives $\mathcal L-\lambda P\ge\Phi$ for mean pitch $P$.

Normalize to $h_0=1/4$ by dividing all lengths by $s=4h$. In these coordinates use $\lambda=h_0/C_*$ and the refined row in Appendix B. At $N=48$ the lower polynomial for $\Phi$ has Bernstein coefficients greater than $10^{-28}$ throughout the eleven intervals. It remains to account for the scale factor $1\le s\le2$.

For $i\ge1$ define $M_i$ by replacing the integrand $S(v)$ in each of the three $J$ terms by $v^{2i}$, adding the three resulting integrals and subtracting
$$
(n-a)X^{2i}+(m-b)Y^{2i}+2\ell Z^{2i}.
$$
Thus an integral of length $r$ with starting argument $q$ contributes $[q^{2i+1}-(q-2r)^{2i+1}]/[2(2i+1)]$. Let $M'_i$ omit the third integral. Exact polynomial Bernstein checks give $M_1>3.10\cdot10^{-5}$ and $M'_2>4.02\cdot10^{-5}$ on every interval.

To pass to all higher moments take $c=2/5$ on the intervals with $\ell$ not identically zero and $c=3/10$ on the last interval. The first two integral arguments are at least $c$. The first $m-b$ of the second integral has argument $u\ge Y\ge c$. Pair that portion with the negative $Y$ term. For $i\ge2$,
$$
 u^{2i}-Y^{2i}\ge c^{2i-4}(u^4-Y^4).
$$
All remaining positive arguments in these two integrals are at least $c$, while $X$ and the active $Z$ are in $[0,c]$. Hence $M_i\ge c^{2i-4}M'_2>0$. Each of these hypotheses is checked at both ends of the relevant affine intervals.

Write $S(v)=1-\sum_{i\ge1}c_i v^{2i}$ with $c_i>0$. The series converges absolutely even at one. After scaling by $s$ the difference $\Phi(s)/s-\Phi(1)$ is $\sum_{i\ge1}c_i(s^{2i}-1)M_i\ge0$. Hence $\mathcal L>\lambda P$ and $\rho<C_*$ throughout this class.

Let $\rho_{\rm sup}$ denote the supremum over the alternating bands specified here. Combining the last inequality with §6.3 gives $0\le\rho_{\rm sup}-\rho_{\rm PC6^*}<10^{-19}$. Whether equality holds at the lower end, and whether an extremal tiling is unique, remain open.

To recover the parameters numerically, take $h=1/4$ and solve $\Phi=\partial_d\Phi=\partial_a\Phi=\partial_b\Phi=\partial_m\Phi=0$ with $\lambda$ as the fifth unknown. Treat the five variables as independent and start near $(.021565,.001942,.000842,.005075,.0000147)$. The interval checks use the specified decimals and do not require the stationary point to be optimal.

## 7. Checking a drawing

### Sparse Seventh

Choose **Sparse Seventh** and center the base gap. The period rectangle in §2.2 contains six congruent gaps. Each has area $2I_0$ in a region of area $DY$. At the stationary solution $I_0=cD$, so the four entries in **Compare all** follow from just $Y,p,k,q$ in §2.1. Keeping the digits through the subtraction gives

$$
\begin{aligned}
c&=2p-k+q\simeq 0.000018032823215673405,\\
\rho&=Y/(2c)\simeq14331.19907845144,\qquad R_6=\rho-1\simeq14330.19907845144,\\
100u_{\rm gap}&=100/\rho\simeq0.00697778318845,\qquad
100c_6\simeq99.99302221681155 .
\end{aligned}
$$

An independent area check is to integrate the wall pieces in §2.1 before using the stationarity equations. Rounding $p,k,q$ to six places first would lose most of the precision in $c$.

To check isolation of the stationary solution, let $F$ collect the six contact residuals and the four stationarity residuals. Take the center $x_0$ and box of radius $r=10^{-61}$ from §2.1. Enclose the Jacobian on the box by an interval matrix $J$ and take $R$ to approximate the inverse of its midpoint. In the maximum norm, with the maximum absolute row sum for matrices, the two tests are
$$
\|RF(x_0)\|_\infty<r/2,\qquad \|I-RJ\|_\infty<1/2 .
$$
The first bounds the displacement at the center. The second makes $x\mapsto x-RF(x)$ a contraction that stays in the box by the first bound. It also implies $R$ is invertible, so the unique fixed point solves the ten equations.

### PC6 and PC6∗

For PC6, let $T_B$ and $T_F$ denote the sums of $(x_{i+1}-x_i)(y_i+y_{i+1})$ over successive knots of the base and wave in Appendix A, respectively. With $w,H$ in ticks from §5.1 the uncovered fraction is
$$
u_{\rm gap}=\frac{wH-T_F+T_B}{wH}.
$$
Reduce this fraction to check §5.2. The tick scale cancels. Taking the reciprocal and then subtracting one gives the ratio in the viewer.

Choose **Unit circle**, then **More points…** and **Gap P**. The point one unit to its right is **Gap Q**. Selecting it centers the unit circle there. Repeat for PC6∗. Section 5.2 gives their coordinates and the interior tests. This pair explains why even a smaller total gap area can still require more than one additional color.

To vary PC6∗, start from the six decimals in §6.2. Recompute the intercept, pitch and envelope after each change. Split the envelope at crossings and retain the active branch on each interval. Check piece order and all contact extrema as in §6.3 before comparing the two gap areas. At high zoom the drawing can show rounding at a join. Use the defining arcs and lines for the area and distance tests.

## 8. References

* Erik deNeve, *Sparse Seventh*, research draft of 17 December 2026, §§1–7.
* Dan Pritikin, [*All Unit-Distance Graphs of Order 6197 Are 6-Colorable*](https://doi.org/10.1006/jctb.1998.1819), 1998.
* For the attribution of the hexagonal coloring to John Isbell, see this [historical account](https://www.sciencedirect.com/science/article/abs/pii/S0012365X23001279).
* Jaan Parts, [*What percent of the plane can be properly 5- and 6-colored?*](https://arxiv.org/abs/2010.12668), §§2.3–2.4, Fig. 3 and Table 1. The limiting calculation in §3.4 and the alternative quadratic seam are due to the SubtleSeventh project.
* Levy Ezra, [*A periodic partial six-coloring of the plane and a bound for unit-distance graphs*](https://github.com/levvy0g/hadwiger-nelson-17002/tree/0ede9e67f1b72971b0cdca69b82f0cae9e0c9bed), 20 December 2026, §§2–5 and appendix. The PC6 coordinates, interval pairings and original signed-bound calculation are Ezra’s. The viewer merges adjacent convex pieces of each tile. Sections 5–6 describe the changes to the profiles and bound. Ezra’s paper and certificate are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). His software uses the MIT license.

## Appendix A. Exact PC6 prototype knots

The two lists give the base and wave of PC6 in ticks, before applying the placements of §5.1. For PC6∗ the corresponding data are the six decimals and the piecewise formulas in §6.2.

### PC6 — base (27)

~~~csv
x_ticks,y_ticks
0,6054366359
1074169948,5436470509
2069138263,4866897633
3045825936,4310692238
3870310780,3843609116
5027943705,3191811992
9308410640,832961182
9480714598,761734660
12084820430,-314742468
12257124388,-358883902
16537591323,-1455468758
17695224248,-1752033318
18519709092,-1955394165
19496396765,-2194126373
20491365080,-2435145025
21565535028,-2692888554
22745376652,-2973082008
23513195122,-3153556355
24916303133,-3480140525
26277701846,-3793637856
35565535028,-5870675827
486000000002,5870675827
495287833184,3793637856
496649231897,4356408600
498052339908,4936421003
498820158378,5375591717
500000000002,6054048665
~~~

### PC6 — wave (43)

~~~csv
x_ticks,y_ticks
0,872079451749
912557951,872605676657
1941757698,873195763265
3213065782,873521451377
4352355751,873813318630
5422466717,874087463366
6448285672,874350261221
7582506343,874640829803
17011100241,877044163468
43020225426,884277607819
79003883185,895551700854
122652612626,911320610605
138756799514,918086473196
167733704484,930064855587
207491149042,948914651644
234514113881,962981870953
245069652126,968798745233
246370767203,969515754887
247420226686,970094083886
248380760840,970623408519
249158586061,971052047155
250000000001,970859291111
250912557952,970648029402
251941757699,970407119945
253213065783,970106895643
254352355752,969834897546
255422466718,969576879655
256448285673,969327258355
257582506344,969048713762
267011100242,966645380097
293020225427,959411935746
329003883186,948137842711
372652612627,932368932960
388756799515,925603070369
417733704485,913624687978
457491149043,894774891921
484514113882,880707672612
495069652127,874890798332
496370767204,874155794027
497420226687,873559765097
498380760841,873011339579
499158586062,872565015311
500000000002,872079769443
~~~

## Appendix B. Interpolation and error bounds

The seven pairings in §6.4 give a lower bound for each offset $d$. The following table specifies the other three parameters as functions of $d$ on the full interval $[0,h]$. All four columns are in **millionths of a unit**. Divide each entry by $10^6$, including the symbolic entries. Between adjacent rows $r_0,r_1$ use $(1-z)r_0+zr_1$ for $0\le z\le1$.

| $10^6 d$ | $10^6 a$ | $10^6 b_0$ | $10^6 m$ |
|--:|--:|--:|--:|
| 0 | 6000 | 0 | 0 |
| 10000 | 2000 | 5000 | 5000 |
| 14000 | 1700 | 4460 | 4460 |
| 18000 | 1784 | 2686 | 4668 |
| 21000 | 1917 | 1135 | 5010 |
| 21564.525 | 1942.326 | 842.351 | 5074.860 |
| 22000 | 1962 | 617 | 5125 |
| 23000 | 2007 | 98 | 5242 |
| 24000 | 1874 | 0 | 5503 |
| 27000 | 1350 | 0 | 6390 |
| 35000 | $10^6\lambda$ | 0 | 8750 |
| $10^6h$ | $10^6\lambda$ | 0 | 62500 |

For §5.5 use the table as printed at each of the two half-widths, with $\lambda=h/17006.1965$ and $N=19$. For §6.4 set $h=1/4$, $\lambda=h/17006.1964266300385169348$ and $N=48$. Replace only the sixth data row by the following values, still in millionths.

~~~text
21564.52518899044648447  1942.32558153962387725  842.35121902211309066  5074.85982725353734286
~~~

### Checking the intervals

At both endpoints of each interpolation interval compute the quantities in §6.4. The required sign checks are
$$
a,\ b_0,\ \ell,\ m-b_0,\ n-a,\ 2h-d-2p,\ h-m-n\ \ge0.
$$
When $\ell$ is not identically zero on the interval, check also $n\le t$ and $t+\ell\le h-m$. These expressions are affine in $z$, so the endpoint checks apply throughout. The same test bounds the absolute values of
$$
X,\quad Y,\quad Z,\quad 2h,\quad 2h-2a,\quad 2h-2m,\quad
h+\lambda-2m,\quad h+\lambda-2m-2(n+b_0)
$$
by $11/20$. This covers the arguments of $S$ and both limits of each integral.

### A rational lower bound

Set $c_1=1/2$, $c_{i+1}=c_i(2i-1)/(2i+2)$ and $T_N(x)=1-\sum_{i=1}^N c_i x^{2i}$. On the range above,
$$
T_N(x)-\tfrac32 c_{N+1}x^{2N+2}\ \le\ S(x)\ \le\ T_N(x).
$$
Indeed, the ratio of successive terms of the omitted tail is at most $(11/20)^2$, and $1/(1-(11/20)^2)<3/2$.

In the right side of §5.5 use the lower polynomial for each of the three positive terms involving $S$. For each subtracted $J(r,u)$ use the upper estimate $\tfrac12\int_{r-2u}^r T_N(x)\,dx$. The result is a polynomial $q(z)=\sum_{j=0}^D q_jz^j$ of degree at most $D=2N+3$, with rational coefficients. Include zeros for any missing powers. Its Bernstein coefficients are
$$
\beta_k=\sum_{j=0}^k q_j\,\frac{\binom{k}{j}}{\binom{D}{j}},
\qquad 0\le k\le D.
$$
Since the weights $\binom Dk z^k(1-z)^{D-k}$ are nonnegative and sum to one, $\min_k\beta_k$ is a lower bound on the whole interval. Taking the minimum over all eleven intervals gives the bounds in §§5.5 and 6.4. For the two moment checks in §6.4 the same coefficient formula applies directly to $M_1$ and $M'_2$, with $D=3$ and $D=5$ respectively.
