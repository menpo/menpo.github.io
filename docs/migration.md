---
jupytext:
  text_representation:
    format_name: myst
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# Migrating to menpo 0.13

menpo 0.13 changes how PCA models are trimmed, and the packages that use them (menpofit, menpo3d, menpowidgets) follow. This page lists what
breaks or behaves differently, and what to write instead. The full list of changes is in each package's changelog:
[menpo](https://menpo.readthedocs.io/en/latest/changelog.html),
[menpofit](https://menpofit.readthedocs.io/en/latest/changelog.html),
[menpo3d](https://menpo3d.readthedocs.io/en/latest/changelog.html) and
[menpowidgets](https://menpowidgets.readthedocs.io/en/latest/changelog.html).

The packages need each other at the matching versions: menpofit and menpo3d require `menpo>=0.13`; use menpowidgets' next release
with it. All of them need Python 3.11 or newer.

## PCA models are not modified any more

A model's arrays are never written to. Anything that changes a model returns a new one, or, for the `*_inplace` methods, rebinds the model to new arrays.
That is what makes it safe to share a trained model between fitters, and it is why the active-components API had to go.

| Before (0.12) | Now (0.13) |
|---|---|
| `model.n_active_components = n` | `model = model.trim_components(n)` |
| `model.trim_components(n)` (which trimmed in place) | `model.trim_components_inplace(n)`, or use the returned model of `trim_components(n)` |
| `model.n_active_components` | `model.n_components` (the components that the model has) |
| `model.components = array` (setter) | build a new model, or `model.trim_components(n)` |
| `model.increment(...)` on `PCAModel` | `model.increment_inplace(samples, ...)` (the old `data` keyword of `PCAVectorModel` is `samples`) |
| `model.project(vector=...)`, and `reconstruct`, `project_out`, `impute` of the linear models | the argument is `instance` |
| `range(model.n_samples)` | `n_samples` is a `float` (a weighted count): use `int(model.n_samples)`. The constructors refuse `n_samples < 1`. |

The results of `noise_variance()` (now the maximum likelihood estimate of Tipping and Bishop), whitening, `orthonormalize_against_inplace`
and incremental PCA changed: see the menpo changelog.

```{warning}
`trim_components(n)` used to change the model it was called on, and now returns the trimmed model instead. Old code that calls it and ignores the
result silently does nothing.
```

```{code-cell} ipython3
import numpy as np
from menpo.model import PCAModel
from menpo.shape import PointCloud

rng = np.random.RandomState(0)
model = PCAModel([PointCloud(rng.randn(10, 2)) for _ in range(20)])

small = model.trim_components(5)
print(model.n_components, small.n_components)        # the original is untouched

print(hasattr(model, "n_active_components"))         # False: removed
print(hasattr(model, "trim_components_inplace"))
```

## menpofit

* Fitters take `n_shape` and `n_appearance` as before, but work on a *trimmed copy* of the model, so the model you pass in is no longer changed by constructing a fitter.
  The copy is `fitter.aam` (or `fitter.atm`, `fitter.clm`...).
* `menpofit.checks.trimmed_copy(model, **n)` is the helper that does it, if you write your own fitter.
* `OrthoPDM`/`GlobalPDM` have `trim_components(n)` and no `n_active_components`.
* The reference shape that a model is trained at, when you don't give one, is the Procrustes mean of the training shapes, in their
  mean orientation. Models trained again differ a little from before.
* An `int` number of iterations (`max_iters` of a fit, `n_iterations` of a cascade) is the total over all the scales, split as evenly
  as possible with the finer scales taking any remainder.
* The ridge regressions of the supervised descent methods centre their data and leave the bias unpenalised, so the best `alpha` can
  differ from before.
* `noise_percentage` of `noisy_shape_from_bounding_box` and `noisy_shape_from_shape` (and of training perturbations) is what its docs
  say: with uniform noise `(s, r, t)` the scale is multiplied by `1 + U(-s/2, s/2)`, about the target. Perturbations and seeded starts
  change.
* `OptimalLinearRegression`, `NonParametricOptimalRegression` and `ParametricShapeOptimalRegression` are removed: use the PCR
  classes. `IRLRegression.V` is removed.
* `alpha2` of `IIRLRegression` and of the Gauss-Newton supervised descent algorithms defaults to `1e-4`.
* Incrementing an SDM or a supervised-descent AAM raises `NotImplementedError`.
* MAP fits weigh their priors by the AAM's held-out residual variance (`prior_weight=` overrides it).
* `imosse`/`imccf` lose `n_ab`; the correlation filter experts' `auto_correlations`/`cross_correlations` are
  `auto_spectral_energies`/`cross_spectral_energies`. `UnifiedAlgorithm` no longer takes `response_covariance`.
* The costs of `ECC` and `GradientCorrelation` are one less the correlation, and a Lucas-Kanade fit has one cost per shape.
* A CLM pickled before this release still fits, but can't be incremented: its correlation filters' `sXX` is now a dense array.
* The Lucas-Kanade residuals take a linearisation: `steepest_descent_images(linearisation, dW_dp)` and
  `steepest_descent_update(sdi, linearisation, image, template)`. `Residual.gradient(image)` no longer takes `forward`.
* Overriding methods take the same keywords as the method they override: `compose_after_from_vector_inplace(vector=...)` (was
  `delta`), `LinearOrthoMDTransform.set_target(new_target=...)` (was `target`) and `steepest_descent_images(..., dW_dp=...)`
  (was `dw_dp`). Only calls that pass these by keyword change.
* Fitting 3D Morphable Models moved here from menpo3d: `menpofit.morphable_model` (install `menpofit[3d]`). Its
  `MorphableModelFitter` takes an image as an AAM fitter does, with `fit_from_shape` and `fit_from_bb`.

## menpo3d

* Fitting 3D Morphable Models (`LucasKanadeMMFitter`, its algorithms and `menpo3d.result`) is removed: it is
  `menpofit.morphable_model` (see [menpofit](#menpofit) above). The model classes stay in `menpo3d.morphablemodel`.
* `MultilinearModel.n_active_components` is removed: use `n_components` and `trim_components(n)`. `MultilinearModel.project` fits
  every model's weights, from the sum of their means (it used the first model's mean and left the others' weights at zero).
  `ShapeModel.project` no longer sets and restores `n_active_components`.
* `GLRasterizer.rasterize_barycentric_coordinate_image` returns `(bcoords_image, tri_index_image)`, in the order of the CPU
  `rasterize_barycentric_coordinate_images` (it was the other way round). The OpenGL rasterizer draws upright, at menpo's pixel
  centres: code that flipped its images must stop.
* The cameras' principal point defaults to `((height - 1) / 2, (width - 1) / 2)`, menpo's pixel centres.
  `PerspectiveProjection.init_from_2d_projected_shape` is removed: use `PerspectiveCamera.init_from_2d_projected_shape`.
* `.pts3` landmarks import as 3D, and landmark files next to a mesh are attached to it.
* The closest-point and barycentric methods are methods of menpo's meshes (`mesh.snap_pointcloud_to_surface(...)`,
  `mesh.barycentric_coordinates_of_pointcloud(...)` and so on). `menpo3d.barycentric` and `menpo3d.closest_point` still work, with a
  deprecation warning.
* The viewers use moderngl instead of Mayavi, see [menpo3d](menpo3d/index.md).

## menpowidgets

The widgets read the number of components in use with `len(model.eigenvalues)`. The widget functions were renamed when the Mayavi widgets became 3D widgets:

```{code-cell} ipython3
import menpowidgets

renames = {
    "visualize_pointclouds": "visualize_shapes_2d",
    "visualize_shape_model": "visualize_shape_model_2d",
    "visualize_fitting_result": "visualize_fitting_results",
}
rows = ["| Before | Now | Exists |", "|---|---|---|"]
for old, new in renames.items():
    rows.append("| `{}` | `{}` | {} |".format(old, new, "yes" if hasattr(menpowidgets, new) else "NO"))
    assert not hasattr(menpowidgets, old), old
from IPython.display import Markdown
Markdown("\n".join(rows))
```

New 3D widgets: `visualize_shapes_3d`, `visualize_landmarks_3d`, `visualize_meshes_3d`, `visualize_shape_model_3d` and `visualize_morphable_model`.

## Masks are images

A mask is an `Image` of one channel of `bool` pixels, and `Image` has the mask methods (`n_true`, `true_indices`, `invert`,
`constrain_to_pointcloud`...). `BooleanImage` is deprecated: its constructors still work, with a warning, and give an `Image`.

| Before | Now |
|---|---|
| `BooleanImage(mask_data)` | `Image(mask_data)` (a 2D `bool` array) |
| `BooleanImage.init_blank(shape, fill=True)` | `Image.init_blank(shape, fill=True, dtype=bool)` |
| `BooleanImage.init_from_pointcloud(pointcloud)` | `Image.init_from_pointcloud(pointcloud, group='g', fill=True, dtype=bool).constrain_to_landmarks('g')` |

## Landmark files import as a dictionary of groups

`menpo.io.import_landmark_file(path)` returns a dictionary `{group: PointCloud}`. Pass `group='PTS'` to get the shape itself, as in the [Point Distribution Model](menpofit/pdm.md) guide.
The old guides used `landmark_group['all']`, which raises a `KeyError` now: the key is the name of the group in the file (`'PTS'` for `.pts` files). They also used `.lms` to get the points of a landmark group;
landmark groups are plain point clouds now, so `.lms` is not needed (it is kept as an alias).
