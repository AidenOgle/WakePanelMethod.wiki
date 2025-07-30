



```math
\begin{array}{cc} \\
\mathrm{for} i = 1,...,M \qquad &
\left( \mathbf{v}_{ij} \right)_{\mathrm{wake}} = \frac{1}{2 \pi} \left( \frac{1}{(x_i-x_j)^2 + (y_i-y_j)^2} \right) \begin{bmatrix} -(y_i-y_j) \\ (x_i-x_j) \end{bmatrix}
\end{array}
```

<br/>

```math
\begin{array}{cc}
\begin{array}{c} \\
\mathrm{for} i = 1,...,M \\
\mathrm{for} j = 1,...,N
\end{array} \qquad &
\left( \mathbf{v}_{ij} \right)_{\mathrm{wake}}^{\mathrm{body}} = \frac{1}{2 \pi} \left( \frac{1}{(x_i-x_j)^2 + (y_i-y_j)^2} \right) \begin{bmatrix} -(y_i-y_j) \\ (x_i-x_j) \end{bmatrix}
\end{array}
```

<br/>

```math
\begin{array}{cc}
\begin{array}{c} \\
\mathrm{for} i = 1,...,M \\
\mathrm{for} k = 1,...,M \\ k \neq i
\end{array} \qquad &
\left( \mathbf{v}_{ik} \right)_{\mathrm{wake}}^{\mathrm{wake}} = \frac{1}{2 \pi} \left( \frac{1}{(x_i-x_k)^2 + (y_i-y_k)^2} \right) \begin{bmatrix} -(y_i-y_k) \\ (x_i-x_k) \end{bmatrix}
\end{array}
```

<br/>

```math
\mathbf{u}_{\mathrm{wake}}^{\mathrm{induced}} = 
\mathbf{v}_{\mathrm{wake}}^{\mathrm{body}} \Gamma_{\mathrm{body}} + \mathbf{v}_{\mathrm{wake}}^{\mathrm{wake}} \Gamma_{\mathrm{wake}} =


\left[ \begin{array}{c}
\mathbf{v}_{\mathrm{wake}}^{\mathrm{body}} \\
\mathbf{v}_{\mathrm{wake}}^{\mathrm{wake}}
\end{array} \right]

\left[ \begin{array}{c}
\Gamma_{\mathrm{body}} \\
\Gamma_{\mathrm{wake}}
\end{array} \right]
```