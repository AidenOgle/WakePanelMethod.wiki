For $N$ panels and for $M$ shed wake vortices, we start with the nonpenetration boundary condition

```math
\vec{\mathbf{u}}_n = \vec{\mathbf{u}} \cdot \hat{\mathbf{n}}_i = 0 \qquad \mathrm{for} i = 1, ... N
```

Where the total velocity field consists of the superposition of the freestream velocity and the respective induced velocity fields

```math
\vec{\mathbf{u}} = \vec{\mathbf{u}}_{induced} + \vec{\mathbf{u}}_{\infty} = \left( \vec{\mathbf{u}}_{bound} + \vec{\mathbf{u}}_{wake} \right) + \vec{\mathbf{u}}_{\infty}
```

We currently do not have the necessary information to find the induced velocity fields, as this is ultimately what we are solving for using the panel method. From the [Vortex Biot Savart equation]



[Vortex Biot Savart equation]: https://github.com/AidenOgle/WakePanelMethod/wiki/Vortex-Induced-Velocity-Derivation