
# Dataset

Day 2 uses a synthetic two-dimensional
incompressible velocity field.

Grid resolution: 64 × 64

Variables:
- u: velocity component in the x direction
- v: velocity component in the y direction

The velocity field is generated using a
stream function:

psi(x, y) = sin(x) sin(y)

This synthetic dataset is used to test
data generation and physical consistency.
It is not a time-dependent Navier-Stokes solution.
