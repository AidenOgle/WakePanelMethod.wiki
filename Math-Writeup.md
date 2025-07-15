# Derivation of Vortex-Induced Velocity Equation

## General 3D Flow Scenario

From the definition of vorticity
```math
\vec{\omega} \equiv \nabla \times \vec{u}
```

with the assumption of incompressibility (divergence free vector field)
```math
\nabla \cdot \vec{u} = 0
```

Via [Helmholtz Decomposition] and the above assumption, the velocity field can be written as the curl of a vector potential $A$
```math
\vec{u} = \nabla \times \vec{A}
```

Substituted into the vorticity equation
```math
\vec{\omega} = \nabla \times (\nabla \times \vec{A}) = \nabla (\nabla \cdot \vec{A}) - \nabla^2 \vec{A}
```

By applying the [Coloumb Gauge] condition $\nabla \cdot \vec{A} = 0$, the above equation simplifies to 
```math
\nabla^2 \vec{A} = -\vec{\omega}
```

This is of the form of [Poisson's Equation] which can then be solved for the vector potential $A$
```math
\vec{A}(\mathbf{x}) = \frac{1}{4 \pi} \int_\Omega \frac{\vec{\omega}(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|} d^3 \mathbf{x}'
```

Here, $\mathbf{x}$ denotes the position vector of the field point where velocity is being induced, whereas $\mathbf{x}'$ denotes the position vector of the vortex of interest, with $d^3 \mathbf{x}'$ corresponding to the differential volume surrounding the vortex. We can then substitute the solution for $A$ into the original decomposition
```math
\begin{aligned}
\vec{u}(\mathbf{x}) &= \nabla \times \vec{A}(\mathbf{x}) \\
&= \nabla \times \left( \frac{1}{4 \pi} \int_\Omega \frac{\vec{\omega}(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|}d^3 \mathbf{x}' \right) \\
&= \frac{1}{4 \pi} \int_\Omega \nabla \times \left(\frac{\vec{\omega}(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|} \right) d^3 \mathbf{x}'
\end{aligned}
```

Because the curl is being taken w.r.t. $\mathbf{x}$ and not $\mathbf{x}'$, the above equation can be simplified by the curl product rule where $\nabla \times \vec{\omega}(\mathbf{x}') = 0$
```math
\begin{aligned}
\nabla \times \left( \frac{\vec{\omega}(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|} \right) 
&= \frac{1}{|\mathbf{x}-\mathbf{x}'|} \left( \nabla \times \vec{\omega}(\mathbf{x}') \right) + \nabla \left( \frac{1}{|\mathbf{x}-\mathbf{x}'|} \right) \times \vec{\omega}(\mathbf{x}') \\ 
&= \nabla \left( \frac{1}{|\mathbf{x}-\mathbf{x}'|} \right) \times \vec{\omega}(\mathbf{x}') \\
&= - \frac{(\mathbf{x}-\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|^3} \times \vec{\omega}(\mathbf{x}') \\
&= \frac{\vec{\omega}(\mathbf{x}') \times (\mathbf{x}-\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|^3}
\end{aligned}
```

This results in the final generalized equation for vortex induced velocity in 3D space
```math
\vec{u}(\mathbf{x}) = \frac{1}{4 \pi} \int_{\mathbb{R}^3} \frac{\vec{\omega}(\mathbf{x}') \times (\mathbf{x}-\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|^3} d^3 \mathbf{x}'
```




## 2D Flow Scenario

For the 2D flow scenario, the general vector potential $A$ becomes the scalar [stream function] $\psi$ oriented orthogonal to the flow plane
```math
\vec{A} = \psi \hat{\mathbf{z}} 
```


```math
\vec{u}(\mathbf{x}) = \nabla \times \vec{A}(\mathbf{x}) = \nabla \times \left( \frac{1}{4 \pi} \int_\Omega \frac{\vec{\omega}(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|}d^3 \mathbf{x}' \right) = \frac{1}{4 \pi} \int_\Omega \nabla \times \left(\frac{\vec{\omega}(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|} \right) d^3 \mathbf{x}'
```


[Helmholtz Decomposition]: https://en.wikipedia.org/wiki/Helmholtz_decomposition
[Coloumb Gauge]: https://en.wikipedia.org/wiki/Gauge_fixing#Coulomb_gauge
[Poisson's Equation]: https://en.wikipedia.org/wiki/Poisson%27s_equation
[stream function]: https://en.wikipedia.org/wiki/Stream_function#In_terms_of_vector_potential_and_stream_surfaces