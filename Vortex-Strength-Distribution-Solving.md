For $N$ panels and for $M$ shed wake vortices, we start with the nonpenetration boundary condition

```math
\vec{\mathbf{u}}_n = \vec{\mathbf{u}} \cdot \hat{\mathbf{n}}_i = 0 \qquad \mathrm{for} i = 1, ... N
```

Where the total velocity field consists of the superposition of the freestream velocity and the respective induced velocity fields

```math
\vec{\mathbf{u}} = \vec{\mathbf{u}}_{induced} + \vec{\mathbf{u}}_{\infty} = \left( \vec{\mathbf{u}}_{bound} + \vec{\mathbf{u}}_{wake} \right) + \vec{\mathbf{u}}_{\infty}
```

We currently do not have the necessary information to find the induced velocity fields, as this is ultimately what we are solving for using the panel method. From the [Vortex Biot Savart equation], we know that the induced velocity fields are functions of both vortex strength $\gamma$ and a geometric term relating the influence distance of each vortex. We can represent this geometric term as 'influence coefficients' $\mathbf{c}_{ij}$,<sup>[[1]](#footnote-1)</sup><sup>[[2]](#footnote-2)</sup> and the induced velocities can be formulated as the following




***

<a name="footnote-1"></a> 
[1] This term may alternatively be called 'Induced velocity kernels', 'Normal velocity contributions', or other similar terms depending on the source. They represent the velocity induced at location $i$ due to a unit vortex at $j$

<a name="footnote-2"></a> 
[2] These coefficients are inherently vector-valued before being projected to the local normal panel direction and resolving to scalar coefficients. The notation convention of this document will use bold for all vector-valued terms but will reserve arrow notation for vectors with physical flow representations


[Vortex Biot Savart equation]: https://github.com/AidenOgle/WakePanelMethod/wiki/Vortex-Induced-Velocity-Derivation