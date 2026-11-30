# 7. Discussion

The central result of this paper is that the stated static assumptions determine a complete one-parameter family rather than a unique exterior metric:

$$
A_\lambda(r)
============

\left(
1+\lambda\frac{r_s}{r}
\right)^{-1/\lambda},
\qquad
B_\lambda(r)=A_\lambda(r)^{-1},
$$

with

$$
r_s=\frac{2GM}{c^2}.
$$

The assumptions recover the Schwarzschild scale and include Schwarzschild as the member

$$
\lambda=-1,
$$

but do not select that value.

## 7.1 Additional inputs in simple derivations

Earlier derivations can be compared by separating construction of the family from the additional conditions used to select a member.

| Route                                 | Construction or additional input                                  | Role relative to the present family                                                |
| ------------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| Michell and Laplace                   | Newtonian escape condition                                        | Identifies the scale (2GM/c^2), but does not determine a metric                    |
| Lenz–Sommerfeld and related arguments | Relativistic reinterpretation of Newtonian motion                 | Supplies additional kinematic or metric assumptions                                |
| Visser (2005); Czerniawski (2006)     | Exact Newtonian infall profile in a flat-slice representation     | Selects the Schwarzschild member                                                   |
| Kassner (2015, 2017)                  | Reconstruction, orbital, or dust-ball conditions                 | Supplies physical or observational information beyond the base assumptions         |
| Shuler (2018)                         | Three metrics in a common parameterized form                      | Presents three members of the continuous class derived here                        |
| Kassner (2019)                        | Standard relativistic generalization of Newton’s law              | Selects Schwarzschild among Shuler’s metrics                                        |
| Casadio et al. (2018, 2021)           | Nonlinear Poisson self-interaction and effective-metric reconstruction | Provides a related bootstrap construction, not selection within the present family |
| Deser (1970); Duff (1973)             | Field self-coupling or tree-graph reconstruction                  | Provides stronger dynamical constructions, not selection within the present family |

These approaches have different assumptions and purposes. The field-theoretic constructions of Deser and Duff do not study selection within the present (\lambda)-family. The bootstrapped Newtonian work of Casadio and collaborators constructs an effective exterior metric from a specified nonlinear model rather than from the static local-energy assignment of Sec. 4.

## 7.2 Static accounting and observational selection

Section 4 examined whether a specified static matter–field assignment could supply the missing selection condition. Within the gradient-local class defined there, the two-shell calculation gives

$$
\lambda=\frac{2f-1}{4},
\qquad
0\leq f\leq1,
$$

and hence

$$
-\frac14\leq\lambda\leq\frac14.
$$

That interval excludes the Schwarzschild value (\lambda=-1).

For the entire family, the PPN calculation gives

$$
\gamma=1,
\qquad
\beta=\lambda+2.
$$

Thus the leading spatial PPN coefficient is common to all members, while the nonlinear temporal coefficient identifies the member:

$$
\lambda=\beta-2.
$$

The static construction leaves (\lambda) free, while post-Newtonian measurement determines it. The observed value (\beta\simeq1) gives

$$
\lambda\simeq-1.
$$

The conditional static bound and the measured nonlinear metric coefficient thus provide different information about the same parameter.

## 7.3 Michell’s result

The Painlevé–Gullstrand representation provides a precise interpretation of Michell’s calculation.

For any member of the family, the static exterior may be written locally in the form

$$
ds^2
====

-c^2dT^2
+
\left(dr+v_\lambda(r)dT\right)^2
+
r^2d\Omega^2,
$$

with

$$
v_\lambda^2(r)
==============

c^2\left[1-A_\lambda(r)\right].
$$

The exact Newtonian infall relation

$$
\frac12v^2=\frac{GM}{r}
$$

requires

$$
A(r)=1-\frac{r_s}{r},
$$

which is precisely the Schwarzschild member (\lambda=-1).

For that selected member,

$$
v^2=\frac{2GM}{r}
$$

holds exactly in Painlevé–Gullstrand coordinates, and the condition

$$
v=c
$$

occurs at

$$
r=r_s.
$$

Michell’s calculation therefore identifies the correct scale, while the Schwarzschild geometry explains why the Newtonian-looking relation becomes exact in this representation.
