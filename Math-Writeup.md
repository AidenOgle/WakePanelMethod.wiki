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

This is of the form of [Poisson's Equation] which can then be solved for the vector potential $A$ over the domain of interest
```math
\vec{A}(\mathbf{x}) = \frac{1}{4 \pi} \int_\Omega \frac{\vec{\omega}(\mathbf{x}')}{|\mathbf{x}-\mathbf{x}'|}dV'
```



[Helmholtz Decomposition]: https://en.wikipedia.org/wiki/Helmholtz_decomposition
[Coloumb Gauge]: https://en.wikipedia.org/wiki/Gauge_fixing#Coulomb_gauge
[Poisson's Equation]: https://en.wikipedia.org/wiki/Poisson%27s_equation
