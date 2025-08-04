# Motivation

An essential aspect of modeling unsteady airfoil behavior is correctly handling long term wake behavior. In this section, we will focus primarily on induced motion of the wake, with behavior such as core spreading and diffusion being addressed in the [Simulating Viscous Wake Effects] section.

While the primary role of the shed wake vortices in the context of our simulation is to influence flow around the airfoil, the flow at the wake vortices are in turn influenced by both the bound body vortices and the other wake vortices. This mutual influence results in the induced motion of the previously shed wake vortices, which, unlike the geometrically constrained body vortices, are free to be moved by the resultant flow field.


# Development of Influence Coefficient Matrices

Similarly to how induced velocity was found at the body collocation points by means of influence coefficients in the [Vortex Strength Distribution Solving] section, the same formulation can be applied by defining the wake vortex of interest as the probe location and comparing against all other vortices. 

## Body-Wake Influence

For finding the influence the bound body vortices exert on the shed wake vortices, the influence coefficient formulation can be directly applied.

```math
\begin{array}{cc}
\begin{aligned}
\mathrm{for}& i = 1,...,M \\
\mathrm{for}& j = 1,...,N
\end{aligned} \qquad &
\left( \mathbf{v}_{ij} \right)_{\mathrm{wake}}^{\mathrm{body}} = \frac{1}{2 \pi} \left( \frac{1}{(x_i-x_j)^2 + (y_i-y_j)^2} \right) \begin{bmatrix} -(y_i-y_j) \\ (x_i-x_j) \end{bmatrix}
\end{array}
```

<br/>

Here, $N$ designates the number of body vortices (corresponding to the number of panels), and $M$ designates the number of wake vortices. The pairwise influences can be found and constructed into an $M \times N$ matrix.<sup><a id="return-1" href="#footnote-1">[1]</a></sup>

```math
\mathbf{v}_{\mathrm{wake}}^{\mathrm{body}} = 
\left[ \begin{array}{cccc}
\mathbf{v}_{11}  &  \mathbf{v}_{12}  &  \cdots  &  \mathbf{v}_{1N} \\
\mathbf{v}_{21}  &  \mathbf{v}_{22}  &  \cdots  &  \mathbf{v}_{2N} \\
\vdots  &  \vdots  &  \ddots  &  \vdots \\
\mathbf{v}_{M1}  &  \mathbf{v}_{M2}  &  \cdots  &  \mathbf{v}_{MN}
\end{array} \right]_{\, \mathrm{body}}
```

<br/>


## Wake-Wake Influence

For the influence that the wake vortices exert on each other, the process is much the same with the exception of the elimination of self-influence terms.

```math
\begin{array}{cc}
\begin{aligned} 
\mathrm{for}& i = 1,...,M \\
\mathrm{for}& k = 1,...,M \quad k \neq i
\end{aligned} \qquad &
\left( \mathbf{v}_{ik} \right)_{\mathrm{wake}}^{\mathrm{wake}} = \frac{1}{2 \pi} \left( \frac{1}{(x_i-x_k)^2 + (y_i-y_k)^2} \right) \begin{bmatrix} -(y_i-y_k) \\ (x_i-x_k) \end{bmatrix}
\end{array}
```

<br/>

### Self-Influence Term Elimination

The elimination of self-influence terms is critical for both physical and mathematical reasons. Physically, while a vortex can move and have motion induced, a vortex cannot induce motion in itself. Induced velocity requires a 'lever arm' distance along which to act, which is zero for a point object acting on itself. This null distance in turn gives the mathematical reason for the elimination of self-influence terms, as it will cause a singularity in the calculation of the influence coefficient.

Calculated influence coefficients can be arranged into an $M \times M$ matrix<sup><a id="return-1" href="#footnote-1">[1]</a></sup> and self-influence terms eliminated.<sup><a id="return-2" href="#footnote-2">[2]</a></sup>


```math
\mathbf{v}_{\mathrm{wake}}^{\mathrm{wake}} = 
\left[ \begin{array}{cccc}
\mathbf{0}  &  \mathbf{v}_{12}  &  \cdots  &  \mathbf{v}_{1M} \\
\mathbf{v}_{21}  &  \mathbf{0}  &  \cdots  &  \mathbf{v}_{2M} \\
\vdots  &  \vdots  &  \ddots  &  \vdots \\
\mathbf{v}_{M1}  &  \mathbf{v}_{M2}  &  \cdots  &  \mathbf{0}
\end{array} \right]_{\, \mathrm{wake}}
```

<br/>



```math
\mathbf{V}_{\mathrm{wake}}^{\mathrm{wake}} \in \mathsf{skew}\left(\left( \mathbb{R}^2 \right)^{M \times M}\right),
\quad
\mathrm{where} \, \mathbf{v}_{ik} = -\mathbf{v}_{ki},\quad \mathbf{v}_{ii} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}

```
<br/>

It should be noted that the resulting influence coefficient matrix is inherently skew symmetric with respect to its component coefficient vectors. This property could potentially be leveraged to improve efficiency for simulations with a large number of wake vortices.

<br/>


# Solving For Induced Velocity Field

From the [Vortex Strength Distribution Solving] section, we found the vortex strengths of the bound body vortices and the wake vortex shed at the current timestep. The strengths of the previously shed wake vortices are also known, either from direct inheritance from previous timesteps or from a secondary decay calculation if [viscous effects] are present. Combined with the construction of the influence coefficient matrices with respect to the wake, we have tensors of the following shape that can be combined into a linear system.

```math
\begin{array}{cc}
\mathbf{v}_{\mathrm{wake}}^{\mathrm{body}} \in \left( \mathbb{R}^2 \right)^{M \times N} \quad &
\Gamma_{\mathrm{body}} \in \mathbb{R}^{N} \\
\mathbf{v}_{\mathrm{wake}}^{\mathrm{wake}} \in \left( \mathbb{R}^2 \right)^{M \times M} \quad &
\Gamma_{\mathrm{wake}} \in \mathbb{R}^{M}
\end{array}
```

<br/>

The total induced velocity profile along the wake can be treated as the superposition of the velocity contributions from both the wake and body vortices. Using the tensor definitions above, this superposition can be represented as the linear combination of 2D influence coefficient vectors, scaled by their corresponding vortex strengths.


```math
\mathbf{u}_{\mathrm{wake}}^{\mathrm{induced}} 
= \mathbf{v}_{\mathrm{wake}}^{\mathrm{body}} \, \Gamma_{\mathrm{body}} + \mathbf{v}_{\mathrm{wake}}^{\mathrm{wake}} \, \Gamma_{\mathrm{wake}}
```
<br/>

```math
\left( \mathbf{u}_{\mathrm{wake}}^{\mathrm{induced}} \right)_i = 
\sum_{j=1}^{N} \left( \Gamma_j \, \mathbf{v}_{ij} \right)_{\mathrm{body}} +
\sum_{k=1}^{M} \left( \Gamma_k \, \mathbf{v}_{ik} \right)_{\mathrm{wake}} \in \mathbb{R}^2 \qquad \mathrm{for} i = 1,...,M
```
<br/>

This corresponds to a tensor contraction between a vector-valued influence coefficient matrix and a real-valued strength vector. This expression can be expressed in the following symbolic matrix form in which contraction is implied over the second dimension, corresponding to vortex index.


```math
\begin{aligned}
\mathbf{u}_{\mathrm{wake}}^{\mathrm{induced}} 
=& \mathbf{v}_{\mathrm{wake}}^{\mathrm{body}} \Gamma_{\mathrm{body}} + \mathbf{v}_{\mathrm{wake}}^{\mathrm{wake}} \Gamma_{\mathrm{wake}} 
\in \left(\mathbb{R}^2\right)^M\\
=&

\left[ \begin{array}{cc}
\mathbf{v}_{\mathrm{wake}}^{\mathrm{body}} &
\mathbf{v}_{\mathrm{wake}}^{\mathrm{wake}}
\end{array} \right]

\left[ \begin{array}{c}
\Gamma_{\mathrm{body}} \\
\Gamma_{\mathrm{wake}}
\end{array} \right] \\

=&
\left[ \begin{array}{cc}
\left( \begin{array}{cccc}
\mathbf{v}_{11}  &  \mathbf{v}_{12}  &  \cdots  &  \mathbf{v}_{1N} \\
\mathbf{v}_{21}  &  \mathbf{v}_{22}  &  \cdots  &  \mathbf{v}_{2N} \\
\vdots  &  \vdots  &  \ddots  &  \vdots \\
\mathbf{v}_{M1}  &  \mathbf{v}_{M2}  &  \cdots  &  \mathbf{v}_{MN}
\end{array} \right)_{\, \mathrm{body}}
&
\left( \begin{array}{cccc}
\mathbf{0}  &  \mathbf{v}_{12}  &  \cdots  &  \mathbf{v}_{1M} \\
\mathbf{v}_{21}  &  \mathbf{0}  &  \cdots  &  \mathbf{v}_{2M} \\
\vdots  &  \vdots  &  \ddots  &  \vdots \\
\mathbf{v}_{M1}  &  \mathbf{v}_{M2}  &  \cdots  &  \mathbf{0}
\end{array} \right)_{\, \mathrm{wake}}
\end{array} \right]
\,
\left[ \begin{array}{c} \\
\Gamma^{\mathrm{body}}_1 \\
\vdots \\
\Gamma^{\mathrm{body}}_N \\
\Gamma^{\mathrm{wake}}_1 \\
\vdots \\
\Gamma^{\mathrm{wake}}_M
\end{array} \right] 
\end{aligned}
```

<br/>


When evaluated, we obtain the induced velocity field generated at the wake point locations. Combining this vortex induced velocity contribution to the free stream velocity that the wake is subject to yields the total velocity profile describing the motion of the wake points for a given timestep.<sup><a id="return-3" href="#footnote-3">[3]</a></sup>

```math
\mathbf{u}_{\mathrm{wake}}^{\mathrm{induced}} = 
\left[ \begin{array}{c} \\
\mathbf{u}_1(x,y) \\
\mathbf{u}_2(x,y) \\
\vdots \\
\mathbf{u}_M(x,y)
\end{array} \right]
\qquad \qquad
\mathbf{u}_{\mathrm{wake}} = 
\mathbf{u}_{\mathrm{wake}}^{\mathrm{induced}} + \mathbf{u}_\infty 
```

<br/>

# Evaluating Wake Motion

For a given timestep, we presumably know the initial positions of all wake points, and we can now determine their velocity using the method above. Using this information, we are therefore able to perform numerical integration to find the displacement of each wake point over the given timestep. When performed over many timesteps, we begin to describe the general motion of the wake as it evolves in our simulation. Assuming a wake point is shed for every timestep, both the accuracy and resolution of our wake simulation will improve as the length of timesteps is shortened.

A wide variety of numerical methods can potentially be applied to solve for displacement, but for the purposes of our simulation we will use the [Euler method] due to its simplicity and computational efficiency. Additionally, due to the assumptions and simplifications made elsewhere in our model, the error associated with the Euler method will not be the limiting factor for fidelity of our simulation given a sufficiently small timestep. The general form of the Euler method is shown below applied to our scenario.

```math

\mathbf{x}_{t+1}(x,y) = \mathbf{u}_{\mathrm{wake}} \Delta t + \mathbf{x}_{t}(x,y)
```
<br/>


Represented in matrix notation, the displacement at each panel for a given timestep can be found using the following formulation.

```math
\left[ \begin{array}{c} \\
(x,y)_1 \\
\vdots \\
(x,y)_M
\end{array} \right]_{\,\, t+1}
=
\left[ \begin{array}{c} \\
\left( \mathbf{u}_1 + \mathbf{u}_\infty \right) \Delta t + (x,y)_1 \\
\vdots \\
\left( \mathbf{u}_M + \mathbf{u}_\infty \right) \Delta t + (x,y)_M
\end{array} \right]_{\,\, t} 
\qquad \mathrm{for} i = 1,...,M
```

<br/>

<br/>

***


<a id="footnote-1"></a>
<a href="#return-1">[1]</a>
Because each term $`\mathbf{v}_{ij}`$ is vector valued $`\left(\mathbf{v}_{ij}\in\mathbb{R}^2\right)`$ and contains both $x$ and $y$ components, the resultant influence coefficient matrices are represented here as a symbolic 2D matrices of vectors. In reality when properly expanded, they are $(M \times N \times 2)$ and $(M \times M \times 2)$ tensors respectively (or equivalent flattened matrix representations). The reason why they can reasonably be left as symbolic matrices here is because only scalar operations are performed on the individual $\mathbf{v}_{ij}$ terms.

<a id="footnote-2"></a>
<a href="#return-2">[2]</a> 
There are multiple ways of handling the elimination of self-influence terms in code. One of the more efficient and numerically stable methods is to artificially set the distance term in the denominator (or core size term, if it is present) to infinity or a sufficiently large number such that the influence coefficient goes to zero. Alternatively, elimination can be preformed after matrix construction.

<a id="footnote-3"></a>
<a href="#return-3">[3]</a> 
This formulation assumes a Body-fixed reference frame in which the fluid moves around the (translationally) stationary body. If a Lab-fixed reference frame is considered in which the body is moving in stationary surrounding fluid, only vortex induced velocity affects the motion of the wake. Regardless of reference frame, once shed, the motion of the wake vortices are only dependent on the resultant fluid velocity field within the current coordinate system, and the relative motion between the body and wake will be preserved if the relationship between the free stream and body velocities are handled correctly in the reference frame.



[Vortex Strength Distribution Solving]:https://github.com/AidenOgle/WakePanelMethod/wiki/Vortex-Strength-Distribution-Solving
[Simulating Viscous Wake Effects]:https://github.com/AidenOgle/WakePanelMethod/wiki/Simulating-Viscous-Wake-Effects
[viscous effects]:https://github.com/AidenOgle/WakePanelMethod/wiki/Simulating-Viscous-Wake-Effects
[Euler method]:https://en.wikipedia.org/wiki/Euler_method