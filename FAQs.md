#### Where do I find the weak form in ExaDG?

To understand how weak forms are implemented in ExaDG, have a look at the following deal.II tutorial

* [deal.II - step 59](https://www.dealii.org/current/doxygen/deal.II/step_59.html)

and in particular the function `apply_cell()`, which is extracted below from the tutorial for clarity

```C++
template <int dim, int fe_degree, typename number>
void LaplaceOperator<dim, fe_degree, number>::apply_cell(
  const MatrixFree<dim, number> & data,
  LinearAlgebra::distributed::Vector<number> & dst,
  const LinearAlgebra::distributed::Vector<number> &src,
  const std::pair<unsigned int, unsigned int> & cell_range) const
{
    FEEvaluation<dim, fe_degree, fe_degree + 1, 1, number> phi(data);
    for (unsigned int cell = cell_range.first; cell < cell_range.second; ++cell)
    {
        phi.reinit(cell);
        phi.gather_evaluate(src, EvaluationFlags::gradients);
        for (unsigned int q = 0; q < phi.n_q_points; ++q)
             phi.submit_gradient(phi.get_gradient(q), q);
        phi.integrate_scatter(EvaluationFlags::gradients, dst);
    }
}
```

In bold, the loop over all quadrature points and the implementation of the Laplacian weak form (grad(v), grad(u))_{Omega^e} is highlighted. The code above shows only the volume integral, so additional functions are required in the case of disontinuous Galerkin methods (as used in ExaDG) for the face integrals. The functions are called `apply_face()` and `apply_boundary()` in the deal.II tutorial.

The weak form implementation belongs to the spatial discretization. Hence, for each module of ExaDG, you can find the implementation of the weak form in 

* `include/exadg/<my_module>/spatial_discretization/operators/` (or similar)

Of course, certain functionality is reoccurring for different modules and can be implemented in a base class, called `OperatorBase` in ExaDG. This common base functionality relevant for different modules can be found in 

* `include/exadg/operators/operator_base.h`