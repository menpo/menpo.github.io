---
jupytext:
  text_representation:
    format_name: myst
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# 3D Morphable Models

1. <a href="#definition">Definition</a>
2. <a href="#usage">Fitting</a>
3. <a href="#settings">Settings</a>
4. <a href="#references">References</a>
5. <a href="https://menpofit.readthedocs.io/en/latest/api/menpofit/morphable_model/index.html">API Documentation</a>

---------------------------------------

<a id="definition"></a>

## 1. Definition
A 3D Morphable Model is a statistical model of the shape of a 3D mesh (a PCA model of its vertices) and of its texture (a PCA model
of the colours or features at its vertices) [<a href="#1">1</a>]. `menpofit.morphable_model` fits one to an image: it finds the
model's shape weights and the camera (rotation, translation and, optionally, focal length) that project the model onto the face,
by Gauss-Newton. The cost is that of itwmm [<a href="#2">2</a>]: the model's texture against the image at points on the
model's visible surface, the model's landmarks against the image's landmarks, and a prior on the shape weights.

There are two algorithms. `ProjectOutForwardAdditive` (the default) removes the texture model's span from the texture term, so the
texture's weights need not be optimised. `SimultaneousForwardAdditive` optimises them too, with their own prior.

The models are menpo3d's (`menpo3d.morphablemodel.ColouredMorphableModel`), so `menpofit.morphable_model` needs menpo3d:
install `menpofit[3d]`.

<a id="usage"></a>

## 2. Fitting
`MorphableModelFitter` works like an AAM fitter: it takes the image as it is, brings it to the model's scale (the bounding box
of the landmarks at the model's `diagonal`) and features (the model's `holistic_features`), fits there, and maps the result back
to the image. A fit starts from the image's landmarks (`fit_from_shape`), which give the initial camera, by PnP, and are the
landmark term's target.

No 3D face model can be redistributed with this site, so this example builds a small model of a bumpy, coloured patch, renders it
at known shape weights, and fits the model to the rendering from its landmarks:

```{code-cell} ipython3
import numpy as np
from menpo.feature import no_op
from menpo.image import Image
from menpo.model import PCAModel, PCAVectorModel
from menpo.shape import ColouredTriMesh, PointCloud, TriMesh
from menpo.transform import Rotation, Translation
from menpo3d.camera import PerspectiveCamera, PerspectiveProjection
from menpo3d.morphablemodel import ColouredMorphableModel
from menpo3d.rasterize.base import rasterize_mesh_from_barycentric_coordinate_images
from menpo3d.rasterize.cpu import rasterize_barycentric_coordinate_images

# the mean shape: a 25 x 25 grid with bumps
grid = TriMesh.init_2d_grid((25, 25))
xy = (grid.points - 12) * 0.008
mean = TriMesh(np.column_stack([xy, 0.01 * np.sin(xy[:, 0] * 30) * np.cos(xy[:, 1] * 25)]), trilist=grid.trilist)

# four smooth shape modes, and a texture of colour patterns (so the image has gradients) with three modes
modes = []
for fx, fy in [(10, 0), (0, 12), (8, 8), (15, -5)]:
    m = np.zeros((mean.n_points, 3))
    m[:, 2] = np.sin(xy[:, 0] * fx + xy[:, 1] * fy + 0.3)
    m[:, 0] = 0.3 * np.cos(xy[:, 1] * (fx + 3))
    modes.append(m.ravel())
shape_model = PCAModel.init_from_components(np.linalg.qr(np.array(modes).T)[0].T, np.full(4, 1e-4), mean, 50, True)
colours = np.stack([0.5 + 0.3 * np.sin(xy[:, 0] * 60), 0.5 + 0.3 * np.cos(xy[:, 1] * 50),
                    0.5 + 0.2 * np.sin((xy[:, 0] + xy[:, 1]) * 40)], axis=1)
texture_modes = np.linalg.qr(np.random.RandomState(0).randn(colours.size, 3))[0].T
texture_model = PCAVectorModel.init_from_components(texture_modes, np.full(3, 0.5), colours.ravel(), 50, True)

landmark_vertices = np.array([0, 24, 600, 624, 312, 100, 150, 200, 420, 480, 530, 77])
model = ColouredMorphableModel(shape_model, texture_model, PointCloud(mean.points[landmark_vertices]),
                               holistic_features=no_op, diagonal=None)
model
```

The image is the model at known weights, seen by a camera with a focal length of 350 pixels:

```{code-cell} ipython3
true_weights = np.array([0.8, -0.6, 0.5, -0.4])
turn = Rotation.init_from_3d_ccw_angle_around_x(175).compose_before(Rotation.init_from_3d_ccw_angle_around_y(8))
camera = PerspectiveCamera(Rotation(turn.h_matrix[:3, :3]), Translation([0.0, 0.0, 1.0]),
                           PerspectiveProjection(350.0, (100, 100)))

instance = shape_model.instance(true_weights, normalized_weights=True)
texture = texture_model.instance(np.array([0.6, -0.5, 0.4]), normalized_weights=True).reshape(-1, 3)
mesh_in_image = camera.apply(ColouredTriMesh(instance.points, trilist=instance.trilist, colours=texture))
bcoords, tri_indices = rasterize_barycentric_coordinate_images(mesh_in_image, (100, 100))
rendered = rasterize_mesh_from_barycentric_coordinate_images(mesh_in_image, bcoords, tri_indices)
on_mesh = bcoords.mask.pixels[0]
pixels = np.full((3, 100, 100), 0.5)  # a grey background
pixels[:, on_mesh] = rendered.pixels[:, on_mesh]
image = Image(pixels)
image.landmarks["PTS"] = PointCloud(mesh_in_image.points[landmark_vertices][:, :2])
image.view_landmarks(group="PTS", marker_size=6);
```

Fit the model from the landmarks. With the focal length given it is held fixed; without it, it starts from the image's larger side
and is optimised.

```{code-cell} ipython3
from menpofit.morphable_model import MorphableModelFitter

fitter = MorphableModelFitter(model, n_samples=None, data_weight=100.0, shape_prior_weight=1e-6)
result = fitter.fit_from_shape(image, image.landmarks["PTS"], focal_length=350.0, max_iters=10)
print(result)
print("true weights  ", true_weights)
print("fitted weights", np.round(result.shape_parameters[-1], 3))
```

The result is a menpofit result: its shapes are the model's landmarks projected into the image at each iteration, so the landmark
errors and the plots of menpofit's results apply to it. It also has the meshes and the cameras, in the image given:

```{code-cell} ipython3
fitted = result.mesh_in_image()  # the fitted mesh projected into the image: (row, column, depth)
print(result.final_mesh.n_points, "vertices; focal length", result.final_camera.projection_transform.focal_length)
result.view(render_initial_shape=True);
```

`fit_from_bb` starts from the model's landmarks seen from the front, aligned with a bounding box. A box gives no landmarks to fit
to, so the texture term alone drives that fit. A fit from landmarks found first (for instance by an [AAM](aam.md) fitted from the
box) is the better fit.

<a id="settings"></a>

## 3. Settings

| Parameter | Default | |
|---|---|---|
| `algorithm_cls` | `ProjectOutForwardAdditive` | Or `SimultaneousForwardAdditive`, which optimises the texture's weights too (with `texture_prior_weight`). |
| `n_samples` | `1000` | The visible points at which the texture is compared, drawn anew at each iteration; `None` compares every visible pixel. |
| `data_weight` | `3.0` | The weight of the texture term, a mean squared error over the values compared. itwmm's value, for its dense-SIFT texture models; colours in `[0, 1]` need a much larger weight. |
| `landmarks_weight` | `1.0` | The weight of the landmark term (squared pixels). |
| `shape_prior_weight` | `1.0` | The weight of the prior on the shape model's normalised weights, or one per component (itwmm weighs expression components 3). |
| `focal_length` (of a fit) | `None` | The camera's focal length in the image's pixels, if known; otherwise it starts from the larger side of the image fitted and is optimised. |

`menpofit.morphable_model.error.dense_vertex_error` is the dense 3D error of the 3dMDLab and 4DMaja benchmarks of [<a href="#2">2</a>]:
the distance from each vertex of the ground truth's inner face to the fit, after aligning the two, divided by the distance between
the outer eye corners.

<a id="references"></a>

## 4. References
<a name="1"></a>[1] V. Blanz and T. Vetter. "A Morphable Model for the Synthesis of 3D Faces", SIGGRAPH, 1999.

<a name="2"></a>[2] J. Booth, A. Roussos, E. Ververas, E. Antonakos, S. Ploumpis, Y. Panagakis and S. Zafeiriou. "3D Reconstruction
of 'In-the-Wild' Faces in Images and Videos", IEEE Transactions on Pattern Analysis and Machine Intelligence, 2018.
