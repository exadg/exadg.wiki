### Looping over the cells / faces of a triangulation

For more information, search for `cell_iterators()`, `active_cell_iterators()` in [deal.II's docu](https://www.dealii.org/developer/doxygen/deal.II/group__CPP11.html#gaef378969994082255fbc64366511a7d1). Active cells are cells that do not have children. 

Often, one is only interested in locally owned cells. A typical use case is e.g. the following **loop over active cells**

```C++
for(auto const & cell : triangulation.active_cell_iterators())
{
  if(cell->is_locally_owned())
  {
    dealii::Point<dim> point = cell->center();
    ...
  }
}
```
The following range-based loop (over all cells, i.e. also non-active cells)
```C++
for(auto const & cell : triangulation)
{
  if(cell.is_locally_owned()) // value semantics
  {
    dealii::Point<dim> point = cell.center(); // value semantics
    ...
  }
}
```
is possible since `dealii::Triangulation` defines the member functions `begin()` and `end()`. This loop is equivalent to `cell : triangulation.cell_iterators()`, with the only difference that `cell` has value semantics and not pointer semantics.

**Loop over cells and faces**
```C++
for(auto const & cell : triangulation.active_cell_iterators())
{
  if(cell->is_locally_owned())
  {    
    for(unsigned int const f : cell->face_indices())
    {
      dealii::Point<dim> point = cell->face(f)->center();
      ...
    }
  }
}
```

**Loop over faces**
```C++
for(auto const & face : triangulation.active_face_iterators())
{
  dealii::Point<dim> point = face->center();
  ...
}
```


