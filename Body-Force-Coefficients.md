# Motivation 
The calculation of lift is a quantity of significant interest in many scenarios, and addressing it can be conceptually difficult at times due to the many approaches that can be taken. Importantly, many methods, such as the [Kutta-Joukowsky theorem] and downwash momentum, arrive at similarly accurate values for lift through the analysis of the _effects_ of lift generation rather than its _cause_. While both circulation and downwash are present in lifting flow. this should not be mistaken to mean that they inherently _cause_ lift— rather, these flow profile conditions arise _due to_ the lift-generating flow around an airfoil. These methods are able to find appropriate values of lift through secondary effects because they exist within the same physical system, allowing fundamental physical equations to be applied and solved for.

The actual cause of lift can ultimately be resolved to the pressure distribution the fluid flow exerts on an airfoil. Lift is ultimately a force quantity, meaning it is entirely dependent on the [aerodynamic forces] that the fluid flow applies to the body.

```math
\mathbf{F} 
= \oint_{S} 
\underbrace{\left(-p \, \hat{\mathbf{n}} \right)}_{\text{pressure}}
\;+\;
\underbrace{\left( \boldsymbol{\tau} \cdot \hat{\mathbf{n}} \right)}_{\text{shear}}
\, d\mathrm{S}
```
<br/>

Under inviscid assumptions, viscous forces are eliminated and only normal pressure forces remain.<sup><a id="return-1" href="#footnote-1">[1]</a></sup> Finding the resultant body forces depends on resolving the pressure distribution around the body, which is nontrivial for unsteady flow.

```math
\mathbf{F} = \oint_{S} -p \, \hat{\mathbf{n}} d\mathrm{S} \qquad \qquad p = ?
```


***


<a id="footnote-1"></a> 
<a href="#return-1">[1]</a>
In the presence of viscosity, the lift force can still adequately be represented by just the normal pressure contribution. This is due to the geometric configuration of airfoils, where the streamlined shape means that the majority of tangential components associated with skin friction are typically aligned perpendicular to the lift direction. This means while viscous forces contribute massively to drag, their contribution to lift is negligible and pressure forces dominate. The contribution of viscous forces can potentially increase depending on camber profile and Reynolds number.



[Kutta-Joukowsky theorem]:https://en.wikipedia.org/wiki/Kutta%E2%80%93Joukowski_theorem
[aerodynamic forces]:https://en.wikipedia.org/wiki/Aerodynamic_force