# 3D Heat Diffusion Equation via Finite Differences

This repository contains a Python implementation to solve the 3D heat/diffusion equation using the **Finite Differences Method (FDM)**.

## The Governing Equation

The discrete form of the equation used in this simulation is:

$$
u_{i,j,k}^{l+1} = u_{i,j,k}^{l} + \kappa \frac{\Delta t}{\Delta x^2} (u_{i-1,j,k}^{l} - 2u_{i,j,k}^{l} + u_{i+1,j,k}^{l}) + \kappa \frac{\Delta t}{\Delta y^2} (u_{i,j-1,k}^{l} - 2u_{i,j,k}^{l} + u_{i,j+1,k}^{l}) + \kappa \frac{\Delta t}{\Delta z^2} (u_{i,j,k-1}^{l} - 2u_{i,j,k}^{l} + u_{i,j,k+1}^{l})
$$

Where:
* $u$ is the temperature (or concentration).
* $\kappa$ is the thermal diffusivity coefficient.
* $l$ represents the time step.
* $i, j, k$ are the spatial indices in the $x, y, z$ dimensions.

## References

* **A Step by Step Approach to the Modeling of Chemical Engineering Processes** [Liliane M. Mourad et al. (Springer)](https://link.springer.com/book/10.1007/978-3-319-66047-9)