# Derivation of Vortex Biot-Savart equation

## General 3D Flow Scenario

From the definition of vorticity

```math
\vec{\boldsymbol{\omega}} \equiv \nabla \times \vec{\mathbf{u}}
```

with the assumption of incompressibility (divergence free vector field)

```math
\nabla \cdot \vec{\mathbf{u}} = 0
```

Via [Helmholtz Decomposition] and the above assumption, the velocity field can be written as the curl of a [Vector Potential] $\vec{\mathbf{A}}$

```math
\vec{\mathbf{u}} = \nabla \times \vec{\mathbf{A}}
```

Substituted into the vorticity equation

```math
\vec{\boldsymbol{\omega}} = \nabla \times (\nabla \times \vec{\mathbf{A}}) = \nabla (\nabla \cdot \vec{\mathbf{A}}) - \nabla^2 \vec{\mathbf{A}}
```

By applying the [Coulomb Gauge] condition $\nabla \cdot \vec{\mathbf{A}} = 0$, the above equation simplifies to 

```math
\nabla^2 \vec{\mathbf{A}} = -\vec{\boldsymbol{\omega}}
```

This is of the form of [Poisson's Equation] which can then be solved for the vector potential $\vec{\mathbf{A}}$

```math
\vec{\mathbf{A}}(\vec{\mathbf{x}}) = \frac{1}{4 \pi} \int_\Omega \frac{\vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}')}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|} \mathrm{d}^3 \vec{\mathbf{x}}'
```

Here, $\vec{\mathbf{x}}$ denotes the position vector of the field point where velocity is being induced, whereas $\vec{\mathbf{x}}'$ denotes the position vector of the vortex of interest, with $\mathrm{d}^3$ $\vec{\mathbf{x}}'$ corresponding to the differential volume surrounding the vortex. We can then substitute the solution for $\vec{\mathbf{A}}$ into the original decomposition

```math
\begin{aligned}
\vec{\mathbf{u}}(\vec{\mathbf{x}}) &= \nabla \times \vec{\mathbf{A}}(\vec{\mathbf{x}}) \\
&= \nabla \times \left( \frac{1}{4 \pi} \int_\Omega \frac{\vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}')}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|} \mathrm{d}^3 \vec{\mathbf{x}}' \right) \\
&= \frac{1}{4 \pi} \int_\Omega \nabla \times \left(\frac{\vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}')}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|} \right) \mathrm{d}^3 \vec{\mathbf{x}}'
\end{aligned}
```

Because the curl is being taken w.r.t. $\vec{\mathbf{x}}$ and not $\vec{\mathbf{x}}'$, the above equation can be simplified by the curl product rule where $\nabla \times \vec{\boldsymbol{\omega}}($ $\vec{\mathbf{x}}'$ $) = 0$

```math
\begin{aligned}
\nabla \times \left( \frac{\vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}')}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|} \right) 
&= \frac{1}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|} \cancelto{0}{\left( \nabla \times \vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}') \right)} + \nabla \left( \frac{1}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|} \right) \times \vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}') \\ 
&= \nabla \left( \frac{1}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|} \right) \times \vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}') \\
&= - \frac{(\vec{\mathbf{x}}-\vec{\mathbf{x}}')}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|^3} \times \vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}') \\
&= \frac{\vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}') \times (\vec{\mathbf{x}}-\vec{\mathbf{x}}')}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|^3}
\end{aligned}
```

This results in the final generalized equation for vortex induced velocity in 3D space

```math
\vec{\mathbf{u}}(\vec{\mathbf{x}}) = \frac{1}{4 \pi} \int_{\mathbb{R}^3} \frac{\vec{\boldsymbol{\omega}}(\vec{\mathbf{x}}') \times (\vec{\mathbf{x}}-\vec{\mathbf{x}}')}{\left| \vec{\mathbf{x}}-\vec{\mathbf{x}}' \right|^3} \mathrm{d}^3 \vec{\mathbf{x}}'
```




## 2D Flow Scenario
For the 2D flow scenario, the fluid flow is only considered in the Cartesian plane $(x,y)$, with the velocity and vorticity fields resolving to the following forms

```math
\vec{\mathbf{x}}(x,y) = \begin{bmatrix} x \\ y \\ 0 \end{bmatrix} \qquad
\vec{\mathbf{x}}'(x_k,y_k) = \begin{bmatrix} x_k \\ y_k \\ 0 \end{bmatrix} ,\qquad
\vec{\mathbf{u}}(x,y) = \begin{bmatrix} u(x,y) \\ v(x,y) \\ 0 \end{bmatrix} ,\qquad
\vec{\boldsymbol{\omega}}(x,y) = \begin{bmatrix} 0 \\ 0 \\ \omega(x,y) \end{bmatrix}
```

Additionally, the generalized vector potential $\vec{\mathbf{A}}$ resolves to the scalar [stream function] $\psi$ oriented orthogonal to the flow plane with the following sign convention <sup><a id="return-1" href="#footnote-1">[1]</a></sup>

```math
\vec{\mathbf{A}} = \begin{bmatrix} 0 \\ 0 \\ \psi(x,y) \end{bmatrix} ,\qquad
u(x,y) = \frac{\mathrm{d}\psi}{\mathrm{d}y} \qquad
v(x,y) = -\frac{\mathrm{d}\psi}{\mathrm{d}x} ,\qquad
\vec{\mathbf{u}}(x,y) = \nabla \psi(x,y) \times \hat{\mathbf{z}}
```

By evaluating the definition of vorticity using this formulation of the stream function, we arrive at an expression in the form of Poisson's equation

```math
\vec{\boldsymbol{\omega}}(x,y) \equiv \nabla \times \vec{\mathbf{u}}(x,y)
```
```math
\left[ \omega(x,y) = \frac{\partial v(x,y)}{\partial x} - \frac{\partial u(x,y)}{\partial y} \right] \hat{\mathbf{z}}
```
```math
\begin{aligned}
\omega(x,y) &= \frac{\partial v(x,y)}{\partial x} - \frac{\partial u(x,y)}{\partial y} \\
&= -\frac{\partial^2 \psi(x,y)}{\partial x^2} - \frac{\partial^2 \psi(x,y)}{\partial y^2} \\
&= -\nabla^2 \psi(x,y) \\
\nabla^2 \psi(x,y) &= -\omega(x,y)
\end{aligned}
```

Solving in the same manner as in the 3D flow scenario using a [Green's function] results in the following expression for the stream function <sup><a id="return-2" href="#footnote-2">[2]</a></sup>

```math
\psi(\vec{\mathbf{x}}) = - \frac{1}{2\pi} \int_{\mathbb{R}^2} \omega(\vec{\mathbf{x}}') \, \mathrm{ln}\left| \vec{\mathbf{x}} - \vec{\mathbf{x}}' \right| \mathrm{d}^2 \vec{\mathbf{x}}'
```

This solution for the stream function can then be used to evaluate the expression for induced velocity

```math
\begin{aligned}
\vec{\mathbf{u}}(\vec{\mathbf{x}}) &= \nabla \psi(\vec{\mathbf{x}}) \times \hat{\mathbf{z}} \\
&= - \hat{\mathbf{z}} \times \nabla \psi(\vec{\mathbf{x}}) \\
&= - \hat{\mathbf{z}} \times \nabla \left( \frac{-1}{2\pi} \int_{\mathbb{R}^2} \omega(\vec{\mathbf{x}}') \, \mathrm{ln} \left| \vec{\mathbf{x}} - \vec{\mathbf{x}}' \right| \mathrm{d}^2 \vec{\mathbf{x}}' \right) \\
&= \frac{1}{2\pi} \int_{\mathbb{R}^2} \omega(\vec{\mathbf{x}}') \hat{\mathbf{z}} \times \left( \nabla \, \mathrm{ln} \left| \vec{\mathbf{x}} - \vec{\mathbf{x}}' \right| \right) \mathrm{d}^2 \vec{\mathbf{x}}' \\
\vec{\mathbf{u}}(\vec{\mathbf{x}}) &= \frac{1}{2\pi} \int_{\mathbb{R}^2} \omega(\vec{\mathbf{x}}') \hat{\mathbf{z}} \times \left( \frac{\vec{\mathbf{x}} - \vec{\mathbf{x}}'}{\left| \vec{\mathbf{x}} - \vec{\mathbf{x}}' \right|^2} \right) \mathrm{d}^2 \vec{\mathbf{x}}' \\
\end{aligned}
```

We can further simplify this expression by evaluating the position vectors $\vec{\mathbf{x}}$ and $\vec{\mathbf{x}}'$ in Cartesian $(x,y)$ space

```math
\vec{\mathbf{r}} = \vec{\mathbf{x}} - \vec{\mathbf{x}}' = \begin{bmatrix} x - x_k \\ y - y_k \\ 0 \end{bmatrix} , \qquad \frac{\vec{\mathbf{x}} - \vec{\mathbf{x}}'}{\left| \vec{\mathbf{x}} - \vec{\mathbf{x}}' \right|^2} = \frac{\vec{\mathbf{r}}}{\left| \mathbf{r} \right|^2} = \frac{\hat{\mathbf{r}}}{\left| \mathbf{r} \right|}
```

```math
\vec{\mathbf{u}}(x,y) = \frac{1}{2\pi} \iint \omega(x_k,y_k) \left( \frac{\hat{\mathbf{z}} \times \hat{\mathbf{r}}}{\left| \mathbf{r} \right|} \right) \mathrm{d}\!x_k \mathrm{d}\!y_k
```

The $\hat{\mathbf{z}} \times \hat{\mathbf{r}}$ term indicates that the induced velocity is directed tangentially to the radial distance to the vorticity source. This expression can be evaluated for Cartesian vectors

```math
\vec{\mathbf{u}}(x,y) = \frac{1}{2\pi} \iint \omega(x_k,y_k) \left( \frac{1}{(x-x_k)^2 + (y-y_k)^2} \right) \begin{bmatrix} -(y-y_k) \\ (x-x_k) \end{bmatrix} \mathrm{d}\!x_k \mathrm{d}\!y_k
```

If we treat the vorticity source as a point vortex located at $(x_0,y_0)$, we can represent the vorticity field with the following expression which can then be integrated over

```math
\omega(x_k,y_k) = \Gamma \delta(x_k - x_0) \delta(y_k - y_0)
```
```math
\vec{\mathbf{u}}(x,y) = \frac{\Gamma}{2 \pi} \left( \frac{1}{(x-x_0)^2 + (y-y_0)^2} \right) \begin{bmatrix} -(y-y_0) \\ (x-x_0) \end{bmatrix}
```

This yields the [Biot-Savart law] result for the velocity induced by a point vortex in 2D space

```math
\vec{\mathbf{u}}(x,y) = \frac{\Gamma}{2 \pi r} \hat{\boldsymbol{\theta}}
```

Furthermore, by using the linearity of the stream function, we can find the resultant induced velocity field created by the interaction of multiple point vortices by finding the algebraic sum of their stream functions and solving the resultant superposition. This resolves to the following expression, taking the summation over all vortices $k$

```math
\vec{\mathbf{u}}(x,y) = \sum_k \frac{\Gamma_k}{2 \pi} \left( \frac{1}{(x-x_k)^2 + (y-y_k)^2} \right) \begin{bmatrix} -(y-y_k) \\ (x-x_k) \end{bmatrix}
```



# Vortex Filaments and Discretization

The fundamental principle of the panel method involves the discretization of the vorticity field surrounding a body into individual [Vortex Filaments], which can then be arranged into a [Vortex Sheet] as shown below

<p align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/a/a5/Vortex_filament_%28Biot-Savart_law_illustration%29.png" alt="Vortex Filament" height="300"/><img src="https://docs.qblade.org/_images/wake_lattice.png" alt="Vortex Sheet" height="300"/>
</p>

The 'strength' of a vortex filament is represented by its circulation $\Gamma$ acting in the local axial direction of the filament

```math
\Gamma = \oint_C \vec{\mathbf{u}} \mathrm{d}\!s = \iint_A \vec{\boldsymbol{\omega}} \cdot \hat{\mathbf{n}} \mathrm{d}\!S
```

This $\Gamma$ term is sometimes alternatively described as 'vortex intensity' or 'vortex flux', with these terms also occasionally being used interchangeably with the closely related term $\gamma$, which can be defined as

```math
\gamma(s) = \frac{\mathrm{d}\Gamma}{\mathrm{d}s} = \lim_{\mathrm{d}r \to 0} \omega \, \mathrm{d}\!r
```

This $\gamma$ term functions as circulation per unit arc length, which allows us to represent the strength of a vortex applied over a differential distance. In 3D, this arc length is typically applied along the length of individual vortex filaments in the creation of a vortex sheet. However, we can slightly abuse the mathematical formulation and treat d$`s`$ instead as an effective radius/diameter that the vortex filament acts over. This will allow us to model a body as a series of discretized panels of length $\left| \Delta s \right|$<sup><a id="return-3" href="#footnote-3">[3]</a></sup>, each with an associated bound vortex filament whose strength acts over the width of the panel. Conceptually, we treat each point vortex as a differential element of a vortex filament oriented orthogonal to the flow plane, and we integrate over their length of influence represented by panel width. As above, we can then find the total contribution from all panel-vortex pairs $k$ by taking the summation

```math
\vec{\mathbf{u}}(x,y) = \sum_k \frac{\gamma_k \left| \Delta s \right|_k}{2 \pi} \left( \frac{1}{(x-x_k)^2 + (y-y_k)^2} \right) \begin{bmatrix} -(y-y_k) \\ (x-x_k) \end{bmatrix}
```


The figure below shows different levels of how an airfoil can be abstracted into the superposition of vortex filaments. The assumptions that allow for this abstraction form the basis for [thin airfoil theory]

<p align="center">
<img height="300" alt="dealization-from-a-boundary-layer-to-a-vortex-sheet-to-a-bound-vortex" src="https://github.com/user-attachments/assets/21c6f594-c6e1-4cb0-b07d-80cece2cf611" />
</p>



***
<a id="footnote-1"></a> 
<a href="#return-1">[1]</a>
This definition of stream function follows the convention for fluid dynamics. The use of oppositely signed stream function is mathematically valid and the directionality will resolve when solving for induced velocity field
</a>
<br/>

<a id="footnote-2"></a> 
<a href="#return-2">[2]</a>
Position vectors are used here for concise notation. It should be noted that the stream function is a scalar function
</a>
<br/>

<a id="footnote-3"></a> 
<a href="#return-3">[3]</a>
The choice of magnitude is deliberate to emphasize that the arc length is unsigned and acts as an influence strength factor. The panel method typically applies the vortex sheet at the chord line, integrating from the leading to trailing edge. However, in setups where the panel coordinates are not monotonically increasing, this could potentially lead to confusion
</a>
<br/>


[Helmholtz Decomposition]: https://en.wikipedia.org/wiki/Helmholtz_decomposition
[Vector Potential]: https://en.wikipedia.org/wiki/Vector_potential
[Coulomb Gauge]: https://en.wikipedia.org/wiki/Gauge_fixing#Coulomb_gauge
[Poisson's Equation]: https://en.wikipedia.org/wiki/Poisson%27s_equation
[stream function]: https://en.wikipedia.org/wiki/Stream_function#In_terms_of_vector_potential_and_stream_surfaces
[Green's function]: https://en.wikipedia.org/wiki/Green%27s_function
[Biot-Savart law]: https://en.wikipedia.org/wiki/Biot%E2%80%93Savart_law#Aerodynamics_applications
[Vortex Filaments]: https://farside.ph.utexas.edu/teaching/336L/Fluidhtml/node61.html
[Vortex Sheet]: https://en.wikipedia.org/wiki/Vortex_sheet
[thin airfoil theory]: https://en.wikipedia.org/wiki/Airfoil#Thin_airfoil_theory