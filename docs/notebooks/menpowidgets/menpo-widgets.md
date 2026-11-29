---
jupytext:
  text_representation:
    extension: .md
    format_name: myst
    format_version: 0.13
    jupytext_version: 1.19.7
kernelspec:
  display_name: Python 3
  language: python
  name: python3
---

# Menpo Widgets

The aim of this notebook is to demonstrate the high level widget functions that visualise all the `Menpo` objects. They are described in [Main Menpo widgets](../../menpowidgets/main_menpo_widgets.md); here we go through them one by one. It is split in the following sections:

1. __Basics__
2. __Shapes Widget__
3. __Landmark Groups__
4. __Landmarks Widget__
5. __Images Widget__
6. __Patches Widget__
7. __Features__
8. __Plot Graph Widget__
9. __Save Figure Widget__
10. __View Widget Function__

+++

## 1. Basics

Let's first import all the widgets:

```{code-cell} ipython3
%matplotlib inline
from menpowidgets import (visualize_shapes_2d, visualize_landmarks_2d, visualize_images,
                          visualize_patches, plot_graph, save_matplotlib_figure, view_widget)
```

They are all functions which have some common arguments:

* __figure_size__: This argument is a `tuple` that defines the size of the rendered figure in inches. The figure size can also be controlled from the _Renderer_ options within the widgets.
* __browser_style__: It can be either ``'buttons'`` or ``'slider'``. This argument exists in widgets that visualize a list of objects (e.g. images or shapes). If ``'buttons'``, then the object selection will be done by the <i class="fa fa-plus"></i> / <i class="fa fa-minus"></i> buttons. If ``'slider'``, then the object selection is done using a slider widget.
* __custom_info_callback__: A function that gets the object being shown and returns a list of strings that are printed in the _Info_ tab, next to the standard information.

The old `style` argument (``'coloured'`` or ``'minimal'``) does not exist any more: the widgets have a single look.

Note that all widgets can get as input a `list` of objects with totally different attributes between them. For example, `list` of images with different number of channels or `list` of landmark managers with different number of points. Finally, they all have a _Renderer_ tab that has many rendering-related options (such as lines, markers, axes, legend, grid, image) and an _Export_ tab that allows the user to save the figure to file.

+++

Before moving on, let's create some lists of objects to visualize with different properties. First let's import what is needed.

```{code-cell} ipython3
import menpo.io as mio
from menpo.landmark import (labeller, face_ibug_68_to_face_ibug_49, face_ibug_68_to_face_ibug_68,
                            face_ibug_68_to_face_ibug_68_trimesh)
from menpo.feature import double_igo, es
```

Now let's load the builtin assets and differentiate them. The features of `Menpo` that were used here before (`hog`, `lbp`) do not exist any more, so we use `double_igo` and `es` instead:

```{code-cell} ipython3
im1 = mio.import_builtin_asset.breakingbad_jpg()
im1 = im1.crop_to_landmarks_proportion(0.2)
labeller(im1, 'PTS', face_ibug_68_to_face_ibug_68)

im2 = mio.import_builtin_asset.einstein_jpg()
im2 = im2.crop_to_landmarks_proportion(0.2)
im2 = double_igo(im2)
labeller(im2, 'PTS', face_ibug_68_to_face_ibug_49)

im3 = mio.import_builtin_asset.lenna_png()
im3 = im3.crop_to_landmarks_proportion(0.2, group='LJSON')
im3 = es(im3)

im4 = mio.import_builtin_asset.takeo_ppm()
im4 = im4.crop_to_landmarks_proportion(0.2)
labeller(im4, 'PTS', face_ibug_68_to_face_ibug_68_trimesh)

im5 = mio.import_builtin_asset.tongue_jpg()
im5 = im5.crop_to_landmarks_proportion(0.2)
im5 = im5.as_greyscale()

im6 = mio.import_builtin_asset.menpo_thumbnail_jpg()
```

## 2. Shapes Widget
`visualize_shapes_2d` visualizes a `list` of 2D point clouds, point graphs, labelled graphs and triangulated meshes (it replaces `visualize_pointclouds`). The objects can be of different types in the same `list`. First, we need to add the objects in a list

```{code-cell} ipython3
shapes = [im1.landmarks['PTS'],
          im2.landmarks['face_ibug_49'],
          im3.landmarks['LJSON'],
          im4.landmarks['face_ibug_68_trimesh'],
          im5.landmarks['PTS']]
```

and then get the widget

```{code-cell} ipython3
visualize_shapes_2d(shapes)
```

By pressing the <i class="fa fa-play"></i> button, the widget automatically goes through all and visualizes the objects. The animation speed can be controlled by <i class="fa fa-fast-backward"></i> / <i class="fa fa-fast-forward"></i>. The repeat mode can be controlled by <i class="fa fa-repeat"></i> / <i class="fa fa-long-arrow-right"></i>.

The 1st tab prints some information regarding each shape.

The 2nd tab has rendering options regarding the markers, lines, numbering, axes and zoom. There are also two radiobuttons that define the axes mode.

The 3rd tab allows the user to save a figure to file.

+++

## 3. Landmark Groups

A landmark group is not a class of its own any more: `image.landmarks['PTS']` is directly a `PointCloud`, a point graph or a `LabelledPointUndirectedGraph`, which carries the labels of its points. So the widget for landmark groups (`visualize_landmarkgroups`) is gone and `visualize_shapes_2d` shows them too, with a tab for the labels when the shape has them.

Let's group all landmark groups in a `list`, repeating one of them, and visualize them with a `slider` browser style

```{code-cell} ipython3
landmark_groups = [im1.landmarks['PTS'],
                   im2.landmarks['face_ibug_49'],
                   im3.landmarks['LJSON'],
                   im4.landmarks['face_ibug_68_trimesh'],
                   im5.landmarks['PTS'],
                   im3.landmarks['LJSON']]
```

```{code-cell} ipython3
visualize_shapes_2d(landmark_groups, browser_style='slider')
```

The animation works as before, with the difference that the buttons are replaced by a slider.

The 1st tab prints some information regarding each shape.

The 2nd tab has options related to the labels of the shapes that have them. Specifically, the user can select to render specific labels.

The 3rd tab has rendering options regarding the lines, markers, numbering of points, legend, zoom and axes. Once again, there are also two radiobuttons that define the axes mode.

Finally, the last tab allows the user to save a figure to file.

+++

## 4. Landmarks Widget

First we need to create a `list` of `LandmarkManager` objects and then visualize them with `visualize_landmarks_2d`

```{code-cell} ipython3
landmarks = [im1.landmarks,
             im2.landmarks,
             im3.landmarks,
             im4.landmarks,
             im5.landmarks,
             im6.landmarks]
```

```{code-cell} ipython3
visualize_landmarks_2d(landmarks)
```

This widget has the same structure and functionality as the previous one. The only difference is that in the `Landmarks` tab, the _group_ can also be specified in case a `LandmarkManager` has more than one groups.

+++

## 5. Images Widget

Let's now create a list with the actual `Image` objects and visualize them

```{code-cell} ipython3
images = [im1, im2, im3, im4, im5, im6]
```

```{code-cell} ipython3
visualize_images(images)
```

Compared to the `visualize_landmarks_2d()` widget, this one has an additional tab for _Channels_ options. In this tab, the user can select the channels to visualize (with a slicing command), whether to render the mask, to render the channels as RGB, and the colourmap, the transparency and the interpolation. The old options to render the image as a `glyph` or the sum of its channels are not there any more.

+++

## 6. Patches Widget

Let's now extract some patches from the images and create two lists: one with the patches and one with the patch centers.

```{code-cell} ipython3
patches1 = im1.extract_patches_around_landmarks(group='PTS')
pc1 = im1.landmarks['PTS']
patches2 = im2.extract_patches_around_landmarks(group='face_ibug_49')
pc2 = im2.landmarks['face_ibug_49']
patches3 = im3.extract_patches_around_landmarks(group='LJSON')
pc3 = im3.landmarks['LJSON']
patches4 = im4.extract_patches_around_landmarks(group='face_ibug_68_trimesh')
pc4 = im4.landmarks['face_ibug_68_trimesh']
patches5 = im5.extract_patches_around_landmarks(group='PTS')
pc5 = im5.landmarks['PTS']

patches = [patches1, patches2, patches3, patches4, patches5]
patch_centers = [pc1, pc2, pc3, pc4, pc5]
```

```{code-cell} ipython3
visualize_patches(patches, patch_centers)
```

The `visualize_patches` is exactly the same with `visualize_images`, with the difference that it has a patch-related options tab.

+++

## 7. Features

_MenpoWidgets_ used to have a widget for selecting a feature with its options (`features_selection`, with a _Preview_ tab). It does not exist any more, so there is nothing to show in this section. To look at a feature, apply it to an image and use `visualize_images`, as we did above with `double_igo` and `es`.

## 8. Plot Graph Widget

There is a widget that facilitates the graph plotting. It supports plotting of multiple curves. It expects a `list` of values for `x_axis` and a `list` of `lists` of values for `y_axis`, each one corresponding to a different curve. Let's generate the values of sin and cos

```{code-cell} ipython3
import numpy as np

x_axis = [x * np.pi / 10.0 for x in range(21)]

y_sin = list(np.sin(x_axis))
y_cos = list(np.cos(x_axis))
y_axis = [y_sin, y_cos]
```

The widget has a `legend_entries` argument.

```{code-cell} ipython3
plot_graph(x_axis, y_axis, legend_entries=['sin', 'cos'])
```

In the 1st tab, the user can set the _X/Y labels_, the _Title_ and the _Legend entries_.

In the 2nd tab, there are _Renderer_ options that can be defined for each curve separately.

Finally, as always, the last tab allows the user to save the plot to file.

+++

## 9. Save Figure Widget

The widget to save a figure to file can be called independently. Specifically, assume that we have figure from which we kept the rendering object:

```{code-cell} ipython3
renderer = im1.view_landmarks(group='PTS')
```

The widget to save it to file can be called as:

```{code-cell} ipython3
save_matplotlib_figure(renderer)
```

Note that if the _Overwrite if file exists_ checkbox is not ticked, then a warning will appear when trying to save to a file that already exists.

+++

## 10. View Widget Function

Finally, any of the objects above can be given to `view_widget`, which picks the widget that suits the type of the object. It replaces the `.view_widget()` methods that the `Menpo` objects used to have. Below are some examples:

```{code-cell} ipython3
view_widget(images[0], figure_size=(6, 4))
```

```{code-cell} ipython3
view_widget(images[-1], figure_size=(6, 4))
```

```{code-cell} ipython3
view_widget(shapes[0], figure_size=(6, 4))
```

```{code-cell} ipython3
view_widget(landmark_groups[0], figure_size=(6, 4))
```

```{code-cell} ipython3
view_widget(landmarks[0], figure_size=(6, 4))
```
