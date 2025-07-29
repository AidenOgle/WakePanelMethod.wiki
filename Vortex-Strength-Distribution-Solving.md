# Background and Configuration

Here we will examine how to solve the linear system of equations used in evaluating a constant strength vortex panel method, in which there are $N$ panels and $M$ shed wake vortices. For the constant strength configuration, each panel has a single vortex representing the vorticity over the panel. Other configurations are possible, and [this site] describes how a linear distribution configuration could be implemented.

For our configuration, we want to find the strengths of all vortices at each timestep in the unsteady system and use them to calculate the resultant total velocity field. Absent viscous effects, shed wake vortices will maintain a constant strength,<sup><a id="return-1" href="#footnote-1">[1]</a></sup> meaning the only vortex strengths we need to solve for are the bound vortices and the single newly shed wake vortex. This results in a system of $N+1$ equations for us to solve.

# Setup

We start with the non-penetration boundary condition evaluated at the panel collocation points.

```math
\mathbf{u}_{n,i} = 0 = \mathbf{u}_i \cdot \hat{\mathbf{n}}_i \qquad \mathrm{for} i = 1, ..., N
```

<br/>

Where the total velocity field consists of the superposition of the freestream velocity and the respective induced velocity fields.

```math
\mathbf{u} = \mathbf{u}_{\mathrm{induced}} + \mathbf{u}_{\infty} = \left( \mathbf{u}_{\mathrm{bound}} + \mathbf{u}_{\mathrm{wake}} \right) + \mathbf{u}_{\infty}
```

<br/>

We currently do not have the necessary information to find the induced velocity fields, as this is ultimately what we are solving for using the panel method. From the [Vortex Biot Savart equation], we know that the induced velocity fields are functions of both vortex strength $\gamma$ and a geometric term relating the influence distance of each vortex. We can represent this geometric term as 'influence coefficients' $\mathbf{v}_{ij}$,<sup><a id="return-2" href="#footnote-2">[2]</a></sup> and the induced velocities can be formulated as the following.

```math
\begin{aligned}
\mathbf{u}_{induced} &= \mathbf{u}_{\mathrm{bound}} + \mathbf{u}_{\mathrm{wake}} \\
\mathbf{u}_{induced,i}&= \sum_{j=1}^N \left( \Gamma_j \cdot \mathbf{v}_{ij} \right) _{\mathrm{panel}} + \sum_{k=1}^M \left( \Gamma_k \cdot \mathbf{v}_{ik} \right) _{\mathrm{wake}} \\
&= \underbrace{\sum_{j=1}^N \left( \Gamma_j \cdot \mathbf{v}_{ij} \right) _{\mathrm{panel}} + \left( \Gamma_1 \cdot \mathbf{v}_{i1} \right) _{\mathrm{wake}} }_{\text{Strengths of Interest}} + \sum_{k=2}^M \left( \Gamma_k \cdot \mathbf{v}_{ik} \right) _{\mathrm{wake}} \\
&= \sum_{j=1}^N \left( \Gamma_j \cdot \mathbf{v}_{ij} \right) _{\mathrm{panel}} + \left( \Gamma \cdot \mathbf{v}_{i} \right) _{\mathrm{shed}} + \sum_{k=2}^M \left( \Gamma_k \cdot \mathbf{v}_{ik} \right) _{\mathrm{wake}}
\end{aligned}
```

<br/>

The contribution from the newly shed wake vortex is isolated from the rest of the wake vortices to allow us to solve for its strength along with the bound vortices. In inviscid flow, the strength of shed vortices remains constant, so we only need to solve for their strength during creation. Influence coefficients $\mathbf{v}_{ij}$ are of the form

```math
\mathbf{v}_{ij} = \frac{1}{2 \pi} \left( \frac{1}{(x_i-x_j)^2 + (y_i-y_j)^2} \right) \begin{bmatrix} -(y_i-y_j) \\ (x_i-x_j) \end{bmatrix}
```

<br/>

Returning to our original boundary condition, we can now expand our terms.

```math
\begin{aligned}
\mathbf{u}_{n,i} = 0 &= \left (\left( \mathbf{u}_{\mathrm{bound}} + \mathbf{u}_{\mathrm{wake}} \right) + \mathbf{u}_{\infty} \right) \cdot\hat{\mathbf{n}}_i \\

&= \left( \sum_{j=1}^N \left( \Gamma_j \cdot \mathbf{v}_{ij} \right) _{\mathrm{panel}} + \left( \Gamma \cdot \mathbf{v}_{i} \right) _{\mathrm{shed}} + \sum_{k=2}^M \left( \Gamma_k \cdot \mathbf{v}_{ik} \right) _{\mathrm{wake}} + \mathbf{u}_{\infty} \right) \cdot \hat{\mathbf{n}}_i \\

&= \sum_{j=1}^N \left( \Gamma_j \cdot \mathbf{v}_{ij} \cdot \hat{\mathbf{n}}_i \right) _{\mathrm{panel}} + \left( \Gamma \cdot \mathbf{v}_{i} \cdot \hat{\mathbf{n}}_i \right) _{\mathrm{shed}} + \sum_{k=2}^M \left( \Gamma_k \cdot \mathbf{v}_{ik} \cdot \hat{\mathbf{n}}_i \right) _{\mathrm{wake}} + \mathbf{u}_{\infty} \cdot \hat{\mathbf{n}}_i
\end{aligned}
```

<br/>

This gives us a linear equation at panel $i$ describing the non-penetration condition. This results in a system of $N$ equations which can then be solved as a system of linear equations of the form $\mathbf{A} \mathbf{x} = \mathbf{b}$ where we define $\mathbf{x}$ as the following vector of size $(N+1)\times1$ that we want to solve for.

```math
\mathbf{x} = \left[ \begin{array} \\
\Gamma_1^{\mathrm{panel}} \\
\Gamma_2^{\mathrm{panel}} \\ 
\vdots \\ 
\Gamma_N^{\mathrm{panel}} \\
\Gamma^{\mathrm{shed}} 
\end{array} \right]
```

<br/>

The term $\mathbf{b}$ becomes the following vector of size $N\times1$

```math
\mathbf{b}_i = -\sum_{k=2}^M \left( \Gamma_k \cdot \mathbf{v}_{ik} \cdot \hat{\mathbf{n}}_i \right) _{\mathrm{wake}} - \mathbf{u}_{\infty} \cdot \hat{\mathbf{n}}_i \qquad \qquad

\mathbf{b} = \left[ \begin{array} \\
-\sum_{k=2}^M \left( \Gamma_k \cdot \mathbf{v}_{1k} \cdot \hat{\mathbf{n}}_1 \right) _{\mathrm{wake}} - \mathbf{u}_{\infty} \cdot \hat{\mathbf{n}}_1 \\
-\sum_{k=2}^M \left( \Gamma_k \cdot \mathbf{v}_{2k} \cdot \hat{\mathbf{n}}_2 \right) _{\mathrm{wake}} - \mathbf{u}_{\infty} \cdot \hat{\mathbf{n}}_2 \\
\vdots \\
-\sum_{k=2}^M \left( \Gamma_k \cdot \mathbf{v}_{Nk} \cdot \hat{\mathbf{n}}_N \right) _{\mathrm{wake}} - \mathbf{u}_{\infty} \cdot \hat{\mathbf{n}}_N
\end{array} \right]

= \left[ \begin{array} \\
b_1 \\
b_2 \\
\vdots \\
b_N
\end{array} \right]
```

<br/>

The term $\mathbf{A}$ becomes the following matrix of size $N\times(N+1)$

```math
\begin{aligned}
\mathrm{for} j=1,...,N \qquad \, \,
\mathbf{A}_{ij} &= \left( \mathbf{v}_{ij} \cdot \hat{\mathbf{n}}_i \right) _{\mathrm{panel}} \equiv a_{ij}^{\mathrm{panel}} 
\\
\mathrm{for} j=N+1 \qquad 
\mathbf{A}_{i,N+1} &=  \left( \mathbf{v}_{i} \cdot \hat{\mathbf{n}}_i \right) _{\mathrm{shed}} \equiv a_i^{\mathrm{shed}}
\end{aligned} 

```

<br/>

```math
\mathbf{A} =
\left[ 
\begin{array}{cccc|c}
\left( \mathbf{v}_{11} \cdot \hat{\mathbf{n}}_1 \right) _{\mathrm{panel}}  &  \left( \mathbf{v}_{12} \cdot \hat{\mathbf{n}}_1 \right) _{\mathrm{panel}}  & \cdots  &  \left( \mathbf{v}_{1N} \cdot \hat{\mathbf{n}}_1 \right) _{\mathrm{panel}}  &  \left( \mathbf{v}_{1} \cdot \hat{\mathbf{n}}_1 \right) _{\mathrm{shed}}  
\\
\left( \mathbf{v}_{21} \cdot \hat{\mathbf{n}}_2 \right) _{\mathrm{panel}}  &  \left( \mathbf{v}_{22} \cdot \hat{\mathbf{n}}_2 \right) _{\mathrm{panel}}  & \cdots  &  \left( \mathbf{v}_{2N} \cdot \hat{\mathbf{n}}_2 \right) _{\mathrm{panel}}  &  \left( \mathbf{v}_{2} \cdot \hat{\mathbf{n}}_2 \right) _{\mathrm{shed}}
\\
\vdots  &  \vdots  &  \ddots  &  \vdots  &  \vdots 
\\
\left( \mathbf{v}_{N1} \cdot \hat{\mathbf{n}}_N \right) _{\mathrm{panel}}  &  \left( \mathbf{v}_{N2} \cdot \hat{\mathbf{n}}_N \right) _{\mathrm{panel}}  & \cdots  &  \left( \mathbf{v}_{NN} \cdot \hat{\mathbf{n}}_N \right) _{\mathrm{panel}}  &  \left( \mathbf{v}_{N} \cdot \hat{\mathbf{n}}_N \right) _{\mathrm{shed}}
\end{array}
\right]
```

<br/>

```math
\mathbf{A} =
\left[
\begin{array}{cccc|c}
a_{11}^{\mathrm{panel}} & a_{12}^{\mathrm{panel}}  & \cdots & a_{1N}^{\mathrm{panel}} & a_1^{\mathrm{shed}} \\
a_{21}^{\mathrm{panel}} & a_{12}^{\mathrm{panel}}  & \cdots & a_{2N}^{\mathrm{panel}} & a_2^{\mathrm{shed}} \\
\vdots & \vdots & \ddots & \vdots & \vdots \\
a_{N1}^{\mathrm{panel}} & a_{N2}^{\mathrm{panel}}  & \cdots & a_{NN}^{\mathrm{panel}} & a_N^{\mathrm{shed}} 
\end{array}
\right]
```

<br/>


# Closure Conditions

Currently, we have $N$ equations and $N+1$ unknowns to solve for in our system, meaning we have to introduce an additional closure condition to solve our system of equations. The specific condition we choose to apply will depend on the geometric setup of our body and the assumptions being made regarding the flow and body motion. The closure conditions for this problem take the form of equations for the conservation of circulation, the difference between them being the region over which conservation is applied.

## Kutta Condition

The [Kutta condition] is a classical steady-state condition for flow around thin bodies that is integral to thin airfoil theory and lifting bodies in general. The condition states that circulation around a body with a sharp trailing edge will resolve such that flow will leave the trailing edge smoothly, resulting in a stagnation point being fixed at the trailing edge. In our model, this means that circulation is conserved locally at the trailing edge.

It is important to note that the Kutta condition only strictly applies for steady flow. Under steady-state conditions, there is no circulation at the trailing edge, resulting in no wake vortices being shed. However, behavior that causes unsteady flow conditions, such as pitching or acceleration, will result in transient changes in local circulation at the trailing edge, which if unaccounted for would cause the rear stagnation point to decouple from the trailing edge. The Kutta condition is preserved by balancing these transient changes in circulation by means of a [starting vortex]<sup><a id="return-3" href="#footnote-3">[3]</a></sup>, which locally conserves circulation and ensures a flow profile that maintains the location of the rear stagnation point.



### Single Surface Configuration

This configuration describes a setup in which the thin body is discretized as a single surface, typically as a flat plate or cambered surface, in which each panel corresponds to both the upper and lower surfaces of the airfoil.

<p align="center">
<img height="200" alt="Single Surface Body Configuration" src="https://open.oregonstate.education/app/uploads/sites/64/2021/07/6.6.png" />
</p>

This results in the trailing edge of the airfoil being represented by a single panel and its associated circulation<sup><a id="return-4" href="#footnote-4">[4]</a></sup>, which allows us to directly apply the unsteady Kutta condition described above in which the transient trailing edge circulation is balanced by the shedding of a wake vortex of opposite strength. This enforces conservation locally between the trailing edge and the shed vortex.

```math
\Gamma^{\mathrm{TE}} + \Gamma^{\mathrm{shed}} = 0
```

<br/>

This closure condition can be applied to the system of equations as shown below.

<br/>

```math
\begin{array}{cccc}
\left[ \begin{array}{ccccc|c}
a_{11}^{\mathrm{panel}}  &  a_{12}^{\mathrm{panel}}  &  \cdots  &  a_{1(N-1)}^{\mathrm{panel}}  &  a_{1N}^{\mathrm{panel}}  &  a_1^{\mathrm{shed}} 
\\
a_{21}^{\mathrm{panel}}  &  a_{22}^{\mathrm{panel}}  &  \cdots  &  a_{2(N-1)}^{\mathrm{panel}}  &  a_{2N}^{\mathrm{panel}}  &  a_2^{\mathrm{shed}} 
\\
\vdots & \vdots & \ddots & \vdots & \vdots & vdots
\\
a_{N1}^{\mathrm{panel}}  &  a_{N2}^{\mathrm{panel}}  &  \cdots  &  a_{N(N-1)}^{\mathrm{panel}}  &  a_{NN}^{\mathrm{panel}}  &  a_N^{\mathrm{shed}} 
\\ \hline
0  &  0  &  \cdots  & 0 & 1  &  1
\end{array} \right]

&

\left[ \begin{array} \\
\Gamma_1^{\mathrm{panel}} \\
\Gamma_2^{\mathrm{panel}} \\ 
\vdots \\ 
\Gamma_N^{\mathrm{panel}} \\
\Gamma^{\mathrm{shed}} 
\end{array} \right]

&
=
&

\left[ \begin{array} \\
b_1 \\
b_2 \\
\vdots \\
b_N \\ \hline
0
\end{array} \right]
\end{array}
```

<br/>


### Dual Surface Configuration

This configuration describes a setup where, unlike the single surface configuration, the thickness profile of the body is not abstracted. This is achieved by discretizing the airfoil along its surface profile instead of its camber or chord lines, resulting in a configuration in which the upper and lower surfaces have separate panels<sup><a id="return-4" href="#footnote-4">[4]</a></sup>. Consequently, the trailing edge geometry is consists of the intersection of two panels, the upper surface TE and lower surface TE, over which the Kutta condition can be applied.

<p align="center">
<img height="200" alt="Upper and Lower Surface Body Configuration" src="https://www.engapplets.vt.edu/fluids/vpm/fig1.gif" />
</p>


#### Unsteady Condition

The Kutta condition can be applied in the same method as for the single surface configuration in which the transient change in trailing edge circulation is balanced by the shedding of the wake vortex. Unlike the single surface configuration, the trailing edge circulation consists of independent upper and lower values, which provides geometric insight to the transient location of the stagnation point based on the relative strengths of the upper and lower TE vortices. In contrast, the geometric abstraction of the single surface configuration results in the strength of the single trailing edge vortex to be less directly physically meaningful.

```math
\left( \Gamma^{\mathrm{TE}}_{\mathrm{upper}} + \Gamma^{\mathrm{TE}}_{\mathrm{lower}} \right) + \Gamma^{\mathrm{shed}} = 0
```

<br/>

This closure condition can be applied to the system of equations as shown below.

```math
\begin{array}{cccc}
\left[ \begin{array}{ccccc|c}
a_{11}^{\mathrm{panel}}  &  a_{12}^{\mathrm{panel}}  &  \cdots  &  a_{1(N-1)}^{\mathrm{panel}}  &  a_{1N}^{\mathrm{panel}}  &  a_1^{\mathrm{shed}} 
\\
a_{21}^{\mathrm{panel}}  &  a_{22}^{\mathrm{panel}}  &  \cdots  &  a_{2(N-1)}^{\mathrm{panel}}  &  a_{2N}^{\mathrm{panel}}  &  a_2^{\mathrm{shed}} 
\\
\vdots & \vdots & \ddots & \vdots & \vdots & vdots
\\
a_{N1}^{\mathrm{panel}}  &  a_{N2}^{\mathrm{panel}}  &  \cdots  &  a_{N(N-1)}^{\mathrm{panel}}  &  a_{NN}^{\mathrm{panel}}  &  a_N^{\mathrm{shed}} 
\\ \hline
1  &  0  &  \cdots  & 0 & 1  &  1
\end{array} \right]

&

\left[ \begin{array} \\
\Gamma_1^{\mathrm{panel}} \\
\Gamma_2^{\mathrm{panel}} \\ 
\vdots \\ 
\Gamma_N^{\mathrm{panel}} \\
\Gamma^{\mathrm{shed}} 
\end{array} \right]

&
=
&

\left[ \begin{array} \\
b_1 \\
b_2 \\
\vdots \\
b_N \\ \hline
0
\end{array} \right]
\end{array}
```

<br/>

#### Quasisteady Condition

Unlike for the single surface configuration, which represents the trailing edge using a single panel and is therefore required to maintain conservation through the inclusion of the shed vortex, the dual surface configuration uses two panels, which offers a degree of freedom for maintaining conservation without direclty involving the shed vortex or overconstraining the system. This allows us to enforce a quasisteady form of the Kutta condition.

```math
\Gamma^{\mathrm{TE}}_{\mathrm{upper}} + \Gamma^{\mathrm{TE}}_{\mathrm{lower}} = 0
```

<br/>

This condition directly enforces flow tangency conditions by conserving local circulation across the trailing edge independently of the shed vortex. By balancing the upper and lower trailing edge circulations, unsteady behavior and the resultant perturbation of the stagnation point can be modeled by changes in the relative strengths of these circulations. Importantly, although $\Gamma^{\mathrm{shed}}$ is not present in this condition, its presence in the main system of equations allows us to solve for shed vortex strength implicitly.
<br/>

```math
\begin{array}{cccc}
\left[ \begin{array}{ccccc|c}
a_{11}^{\mathrm{panel}}  &  a_{12}^{\mathrm{panel}}  &  \cdots  &  a_{1(N-1)}^{\mathrm{panel}}  &  a_{1N}^{\mathrm{panel}}  &  a_1^{\mathrm{shed}} 
\\
a_{21}^{\mathrm{panel}}  &  a_{22}^{\mathrm{panel}}  &  \cdots  &  a_{2(N-1)}^{\mathrm{panel}}  &  a_{2N}^{\mathrm{panel}}  &  a_2^{\mathrm{shed}} 
\\
\vdots & \vdots & \ddots & \vdots & \vdots & vdots
\\
a_{N1}^{\mathrm{panel}}  &  a_{N2}^{\mathrm{panel}}  &  \cdots  &  a_{N(N-1)}^{\mathrm{panel}}  &  a_{NN}^{\mathrm{panel}}  &  a_N^{\mathrm{shed}} 
\\ \hline
1  &  0  &  \cdots  & 0 & 1  &  0
\end{array} \right]

&

\left[ \begin{array} \\
\Gamma_1^{\mathrm{panel}} \\
\Gamma_2^{\mathrm{panel}} \\ 
\vdots \\ 
\Gamma_N^{\mathrm{panel}} \\
\Gamma^{\mathrm{shed}} 
\end{array} \right]

&
=
&

\left[ \begin{array} \\
b_1 \\
b_2 \\
\vdots \\
b_N \\ \hline
0
\end{array} \right]
\end{array}
```

<br/>

It should be noted that this condition uses the geometric representation of the trailing edge to justify the use of the steady Kutta condition in unsteady conditions, which may not necessarily be valid. Additionally, this condition conceptually weakens the relationship between the trailing edge and the shed wake vortex, instead relying on nonpenetration equations to find the strength of the shed vortex.



## Kelvin's Circulation Theorem

Whereas the Kutta condition uses a prescribed form of conservation fixed at the trailing edge, it is possible to apply a more generalized form of conservation to the entire body to allow for more natural development of flow within the system. [Kelvin's circulation theorem] states: 

>"In an inviscid, barotropic flow with conservative body forces, the circulation around a closed curve moving with the fluid remains constant with time."

Stated mathematically:

```math
\frac{\mathrm{D}\Gamma}{\mathrm{D}t} = 0 \, , \qquad \Gamma(t) = \oint_C \mathbf{u} \cdot \mathrm{d} \mathbf{s}
```

<br/>

The conservation of circulation (and vorticity by extension) is [critical to understanding] how unsteady behavior allows us to represent flow over a body as a superposition of bound vorticity in a closed system, as well as the development of steady state conditions from unsteady behavior.

### Global Conservation

By defining our contour as surrounding the entire body-wake system and therefore encompassing the relevant flow regime, conservation is applied over all vortices in the system. This means that the circulation generated by the superposition of all bound body vortices is balanced against the circulation present in the entire wake structure, consisting of both the newly generated shed vortex and all previously shed wake vortices<sup><a id="return-5" href="#footnote-5">[5]</a></sup>.

```math
\sum_{j=1}^N \Gamma_j^{\mathrm{panel}} + \left( \Gamma^{\mathrm{shed}} + \sum_{k=2}^M \Gamma_k^{\mathrm{wake}} \right) = 0
```

<br/>

This closure condition can be applied to the system of equations as shown below.

```math
\begin{array}{cccc}
\left[ \begin{array}{cccc|c}
a_{11}^{\mathrm{panel}}  &  a_{12}^{\mathrm{panel}}  &  \cdots  &  a_{1N}^{\mathrm{panel}}  &  a_1^{\mathrm{shed}} 
\\
a_{21}^{\mathrm{panel}}  &  a_{22}^{\mathrm{panel}}  &  \cdots  &  a_{2N}^{\mathrm{panel}}  &  a_2^{\mathrm{shed}} 
\\
\vdots & \vdots & \ddots & \vdots & \vdots 
\\
a_{N1}^{\mathrm{panel}}  &  a_{N2}^{\mathrm{panel}}  &  \cdots  &  a_{NN}^{\mathrm{panel}}  &  a_N^{\mathrm{shed}} 
\\ \hline
1  &  1  &  \cdots  &  1  &  1
\end{array} \right]

&

\left[ \begin{array} \\
\Gamma_1^{\mathrm{panel}} \\
\Gamma_2^{\mathrm{panel}} \\ 
\vdots \\ 
\Gamma_N^{\mathrm{panel}} \\
\Gamma^{\mathrm{shed}} 
\end{array} \right]

&
=
&

\left[ \begin{array} \\
b_1 \\
b_2 \\
\vdots \\
b_N \\ \hline
-\sum_{k=2}^M \Gamma_k^{\mathrm{wake}}
\end{array} \right]
\end{array}
```

 <br/>

This condition is particularly flexible because it accurately represents the relationship between body and wake vortices without direcly enforcing trailing edge behavior. Unlike the Kutta condition, the location of the stagnation point is not prescribed and there are no direct assumptions about the flow profile, which allows the flow to develop naturally from first principles. Ideally, this results in the flow developing to match the Kutta condition as steady state is approached, but this may not always be the case.


### Local Conservation

Occasionally the Kelvin's theory condition is simplified to only consider local conservation between the body and the newly shed wake vortex, mirroring the structure of the Kutta condition but instead considering all bound vortices instead of just the trailing edge.

```math
\sum_{j=1}^N \Gamma_j^{\mathrm{panel}} + \Gamma^{\mathrm{shed}} = 0
```

<br/>

Mathematically, this would mean defining the contour around which circulation is defined to only include the body and its immediate surroundings, excluding the effects of the far wake. While not strictly valid, this approach can yield reasonable results for short timescale simulations. The exclusion of past wake contributions will ultimately result in an accumulation of error that will cause nonphysical results 

<br/>

```math
\begin{array}{cccc}
\left[ \begin{array}{cccc|c} \\
a_{11}^{\mathrm{panel}}  &  a_{12}^{\mathrm{panel}}  &  \cdots  &  a_{1N}^{\mathrm{panel}}  &  a_1^{\mathrm{shed}} 
\\
a_{21}^{\mathrm{panel}}  &  a_{22}^{\mathrm{panel}}  &  \cdots  &  a_{2N}^{\mathrm{panel}}  &  a_2^{\mathrm{shed}} 
\\
\vdots & \vdots & \ddots & \vdots & \vdots 
\\
a_{N1}^{\mathrm{panel}}  &  a_{N2}^{\mathrm{panel}}  &  \cdots  &  a_{NN}^{\mathrm{panel}}  &  a_N^{\mathrm{shed}} 
\\ \hline
1  &  1  &  \cdots  &  1  &  1
\end{array} \right]

&

\left[ \begin{array} \\
\Gamma_1^{\mathrm{panel}} \\
\Gamma_2^{\mathrm{panel}} \\ 
\vdots \\ 
\Gamma_N^{\mathrm{panel}} \\
\Gamma^{\mathrm{shed}} 
\end{array} \right]

&
=
&

\left[ \begin{array} \\
b_1 \\
b_2 \\
\vdots \\
b_N \\ \hline
0
\end{array} \right]
\end{array}
```


***

<a id="footnote-1">
<a href="#return-1">[1]</a> 
It is still possible to solve our configuration in the case that viscous effects are present that would cause wake vortex strength to decay. Viscous effects, including wake vortex decay, are typically prescribed using a separate function based on physical or empirical properties that independently update the strength of previously shed wake vortices every timestep, allowing us to treat these strengths as known values in our equations
</a>
<br/> 

<a id="footnote-2"></a> 
<a href="#return-2">[2]</a>
This term may alternatively be called 'Induced velocity kernels', 'Normal velocity contributions', or other similar terms depending on the source. They represent the velocity induced at location $i$ due to a unit vortex at $j$. These coefficients are inherently vector-valued before being projected to the local normal panel direction and resolving to scalar coefficients
</a>
<br/>

<a id="footnote-3"></a> 
<a href="#return-3">[3]</a>
In our scenario it is described as a 'shed wake vortex' for clarity. The term 'starting vortex' can actually describe all vortices shed due to unsteady behavior in this context, not just from accelerating from rest, but the term 'shed wake vortex' is used here to emphasize the flexibility of its behavior and differentiate it from the typical meaning regarding startup flow
</a>
<br/>

<a id="footnote-4"></a> 
<a href="#return-4">[4]</a>
For single surface configurations, the body is typically defined from LE to TE, with the last panel corresponding to the TE. For the dual surface configuration, the body is typically defined counterclockwise, starting at the upper TE and ending with the lower TE so that the first and last panels correspond to the TE. This convention is relatively common for how airfoils are defined, especially for panel methods, but is not universal
</a>
<br/>

<a id="footnote-5"></a> 
<a href="#return-5">[5]</a>
Because the strength of previous wake vortices are present in the conservation equation, applying viscous effects will lead to this closure condition being violated unless accounted for. Kelvin's circulation theory assumes inviscid behavior in which vortices do not decay, meaning that the loss in circulation contribution from the wake structure would need to be accounted for by a correction factor if viscous decay is incorporated
</a>
<br/>

[this site]: https://aerodynamics4students.com/subsonic-aerofoil-and-wing-theory/2d-panel-methods.php
[Vortex Biot Savart equation]: https://github.com/AidenOgle/WakePanelMethod/wiki/Vortex-Induced-Velocity-Derivation
[Kutta condition]: https://en.wikipedia.org/wiki/Kutta_condition
[starting vortex]: https://en.wikipedia.org/wiki/Starting_vortex
[Kelvin's circulation theorem]: https://en.wikipedia.org/wiki/Kelvin%27s_circulation_theorem
[critical to understanding]: https://www1.grc.nasa.gov/beginners-guide-to-aeronautics/shed-vorticity/