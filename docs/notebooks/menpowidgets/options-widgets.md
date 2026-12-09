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

# Options Widgets

Herein, we present the widgets that can be used as components in order to assemble higher level widgets, such as the ones presented in [Menpo Widgets](menpo-widgets.md) and [MenpoFit Widgets](menpofit-widgets.md). Those widgets live in `menpowidgets.options`; the ones for the results of `menpofit` used to live in `menpowidgets.menpofit.options` and are in `menpowidgets.options` as well now. [Widgets Tools](widgets-tools.md) presents the lower level widgets that these are built from, and [Create your own widgets](create-your-own-widgets.md) assembles a new one. Specifically we split this notebook in the following subsections:

1. __Basics__
2. __Widgets with Memory__
3. __Animation Options__
4. __Image Options__
5. __Patches Options__
6. __Landmarks Options__
7. __Renderer Options__
8. __Plot Options__
9. __Linear Model Parameters__
10. __Result Options__
11. __Iterative Result Options__
12. __Text Print__
13. __Save Figure Options__

+++

## 1. Basics
As explained in the [guide](../../menpowidgets/index.md) and similar to the widgets of [Widgets Tools](widgets-tools.md), the widgets presented here (except `TextPrintWidget` and the save-figure widgets, which have no render callback) are subclasses of `menpowidgets.abstract.MenpoWidget`, thus they follow the same rules, which are:

* They expect as input the rendering callback function.
* They implement `add_render_function()`, `remove_render_function()`, `replace_render_function()` and `call_render_function()`.
* They implement `set_widget_state()`, which updates the widget state with the properties of a new object.

The only difference from the widgets in `menpowidgets.tools` (explained in [Widgets Tools](widgets-tools.md)) is that these widgets also implement:
* `predefined_style()` which sets a predefined theme on the widget. Possible themes are `'success'`, `'info'`, `'warning'` and `'danger'`, or `''` for none. (The `'minimal'` theme and the `style()` method, which took a set of font and border options, do not exist any more. A widget is an `ipywidgets` box, so its look can be changed with the usual `box_style` and `layout` attributes.)

+++

## 2. Widgets with Memory
All the widgets of this notebook have memory. Specifically, _they have the ability to recognize objects with the same properties and use the same options._ This becomes more clear in the [Menpo Widgets](menpo-widgets.md) notebook.

However, in order to make this more clear, assume the following simplistic scenario:

> Assume that we have a set of images to render. We are using a widget that allows us to browse through the image objects, one at a time (e.g. [`AnimationOptionsWidget`](#3-animation-options)), as well as a widget for selecting options regarding their channels (i.e. [`ImageOptionsWidget`](#4-image-options)). Everytime we get a new object, we need to use some rendering options. However, it is not possible to use the options from the previous object because they may not apply on the current one due to different properties. Therefore, the widget is smart enough to encode the image objects based on their properties (i.e. `n_channels`, `is_masked`) and if the current object category is seen before, then the corresponding selected options are applied. Otherwise, if the current object is not seen before, then it gets assigned some default options.

The above description means that the widgets remember the options that correspond to object categories and augment their memory as more new obects come in.

+++

Before presenting each widget separately, let's first import the things that are required. Note that the widget for the channels of an image, `ChannelOptionsWidget`, is now called `ImageOptionsWidget`, and that `PlotOptionsWidget` and `SaveFigureOptionsWidget` are now `PlotMatplotlibOptionsWidget` and `SaveMatplotlibFigureOptionsWidget`, since there are 3D versions of the latter one.

```{code-cell} ipython3
%matplotlib inline
from menpowidgets.options import (AnimationOptionsWidget, ImageOptionsWidget, PatchOptionsWidget,
                                  LandmarkOptionsWidget, RendererOptionsWidget,
                                  PlotMatplotlibOptionsWidget, LinearModelParametersWidget,
                                  TextPrintWidget, SaveMatplotlibFigureOptionsWidget,
                                  ResultOptionsWidget, IterativeResultOptionsWidget)
```

## 3. Animation Options

The aim of this widget is to allow the user to browse through a set of objects (e.g. images, shapes, etc.). Thus, it provides the ability to select an index by some controllers (e.g. slider or buttons). It also provides the ability to play an animation of the objects. The functionality of the buttons is the following:
> <i class="fa fa-plus"></i>  Next object.<br>
  <i class="fa fa-minus"></i>  Previous object.<br>
  <i class="fa fa-play"></i>  Start the animation playback.<br>
  <i class="fa fa-stop"></i>  Stop the animation playback.<br>
  <i class="fa fa-fast-forward"></i>  Increase the animation's speed.<br>
  <i class="fa fa-fast-backward"></i>  Decrease the animation's speed.<br>
  <i class="fa fa-repeat"></i>  Repeat mode is enabled.<br>
  <i class="fa fa-long-arrow-right"></i>  Repeat mode is disabled.

The initial options are defined as a `dict`. We also define a `render_function()` that prints the selected options. Note that the render function is only called when the user changes something (or when we ask for it, as below), so a page that is not connected to a live notebook only shows what we trigger from the code.

```{code-cell} ipython3
# Initial options
index = {'min': 0,
         'max': 100,
         'step': 1,
         'index': 10}

# Render function
def render_function(change):
    print('{}'.format(change['new']))

# Create widget
anim_wid = AnimationOptionsWidget(index,
                                  index_style='buttons',
                                  render_function=render_function,
                                  style='info')

# Display widget
anim_wid
```

We can replace the `render_function()` with a new one as follows:

```{code-cell} ipython3
def new_render_function(change):
    print('This is the new function. Index = {}'.format(anim_wid.selected_values))
anim_wid.replace_render_function(new_render_function)
```

The style of the widget can also be changed to a predefined theme

```{code-cell} ipython3
anim_wid.predefined_style('warning')
```

Finally, the options of the widget can be updated by using the `set_widget_state()` function as

```{code-cell} ipython3
anim_wid.set_widget_state({'min': 0, 'max': 20, 'step': 2, 'index': 16},
                          allow_callback=False)
```

## 4. Image Options

The aim of this widget is to allow the user to select options related to the channels of an `Image`, and to how the image is drawn (colourmap, transparency, interpolation).

It is assumed that an `Image` object is uniquely described by the following properties:
1. `n_channels`: The `Image`'s number of channels.
2. `image_is_masked`: ``True`` if the object is a `MaskedImage`.

Let us define a `render_function()` that prints the selected channels to be visualized along with the `masked_enabled` flag and create the widget. (The option of the old widget to render the image as a glyph does not exist any more.)

```{code-cell} ipython3
# Render function
def render_function(change):
    s = "Channels: {}. Masked: {}".format(change['new']['channels'],
                                          change['new']['masked_enabled'])
    print(s)

# Create widget
chan_wid = ImageOptionsWidget(n_channels=3, image_is_masked=True,
                              render_function=render_function, style='danger')

# Display widget
chan_wid
```

The state of the widget can be updated for a new `Image` object as

```{code-cell} ipython3
chan_wid.set_widget_state(n_channels=36, image_is_masked=True, allow_callback=True)
```

The widget has the ability to remember the image categories that it has already seen by creating a key name based on the properties. The key has the format:
```python
'{}_{}'.format(n_channels, image_is_masked)
```
Consequently, until now, the objects that the widget has seen with their corresponding options are:

```{code-cell} ipython3
chan_wid.default_options
```

When an unseen object is passed in, then the widget automatically assigns the following default options:

```{code-cell} ipython3
chan_wid.get_default_options(n_channels=100, image_is_masked=False)
```

## 5. Patches Options
The `PatchOptionsWidget` allows the selection of patches-related options, e.g. patches slicing, bounding boxes rendering, black/white background colour etc. It assumes that a patch-based image is uniquely defined by the following properties:
* `n_patches`: The number of patches.
* `n_offsets`: The number of offsets per patch.

Similar to the `ImageOptionsWidget`, it has memory of the objects it has seen by assigning them a key of the following format:
```python
'{}_{}'.format(n_patches, n_offsets)
```
For example

```{code-cell} ipython3
# Render function
def render_function(change):
    s = "Patches: {}. Offset: {}. Background: {}. BBoxes: {}. Centers: {}".format(
        pat_wid.selected_values['patches_indices'], pat_wid.selected_values['offset_index'],
        pat_wid.selected_values['background'], pat_wid.selected_values['render_patches_bboxes'],
        pat_wid.selected_values['render_centers'])
    print(s)

# Create widget
pat_wid = PatchOptionsWidget(n_patches=68, n_offsets=3, render_function=render_function, style='info')
pat_wid
```

The options for a new object can be defined as:

```{code-cell} ipython3
pat_wid.set_widget_state(n_patches=49, n_offsets=1, allow_callback=True)
```

Thus, until now the widget remembers the following objects:

```{code-cell} ipython3
print(list(pat_wid.default_options.keys()))
```

Note that if I pass in an object of the same category as the first one, then it gets the options we had selected and the memory `dict` does not chage:

```{code-cell} ipython3
print('Objects in memory (before): {}'.format(len(pat_wid.default_options)))
pat_wid.set_widget_state(n_patches=68, n_offsets=3)
print('\nObjects in memory (after): {}'.format(len(pat_wid.default_options)))
```

The default options that get assigned to an unseen object are:

```{code-cell} ipython3
pat_wid.get_default_options(n_patches=2, n_offsets=20)
```

## 6. Landmarks Options

The `LandmarkOptionsWidget` allows the selection of landmarks-related options, e.g. group, labels etc. It also has the options for the lines and the markers of the landmarks, so they are in the selected values too. It assumes that an object with landmarks (`LandmarkManager`) is uniquely defined by the following properties:
* `group_keys`: The `list` of landmark group names.
* `labels_keys`: A `list` with the `list` of labels per landmark group.

Besides, it needs to know whether the landmarks are 2D or 3D (`'2D'` or `'3D'`), which decides the options for the lines and markers.

Of course, it has memory of the objects it has seen by assigning them a key of the following format:
```python
"{}_{}".format(group_keys, labels_keys)
```
Let us define a rendering callback function and create the widget:

```{code-cell} ipython3
# Render function
def render_function(change):
    landmarks = land_wid.selected_values['landmarks']
    s = "Group: {}. Labels: {}.".format(landmarks['group'], landmarks['with_labels'])
    print(s)

# Initial object's properties
group_keys = ['PTS', 'ibug_face_68']
labels_keys = [['all'], ['jaw', 'eye']]

# Create widget
land_wid = LandmarkOptionsWidget(group_keys, labels_keys, '2D', render_function=render_function,
                                 style='success')

# Display widget
land_wid
```

The selected values are grouped per kind of option:

```{code-cell} ipython3
print(list(land_wid.selected_values.keys()))
```

Let's replace the render function:

```{code-cell} ipython3
def render_function(change):
    landmarks = land_wid.selected_values['landmarks']
    s = "Render: {}. Group: {}. Labels: {}.".format(landmarks['render_landmarks'],
                                                    landmarks['group'],
                                                    landmarks['with_labels'])
    print(s)
land_wid.replace_render_function(render_function)
```

Now, let's assume we have a new `LandmarkManager` object:

```{code-cell} ipython3
land_wid.set_widget_state(group_keys=['PTS', 'other'], labels_keys=[['all'], ['land', 'marks']],
                          allow_callback=True)
```

Once again, the objects that the widget has seen until now can be retrieved as

```{code-cell} ipython3
list(land_wid.default_options.keys())
```

whereas the default options that an unseen object gets assigned are:

```{code-cell} ipython3
land_wid.get_default_options(group_keys=['new'], labels_keys=[['object']])
```

The predefined style of the widget can be changed at any time as:

```{code-cell} ipython3
land_wid.predefined_style('warning')
```

## 7. Renderer Options

The `RendererOptionsWidget` allows the selection of generic rendering options related to lines, markers, axes, legend, etc. It is a very powerful and flexible widget and it makes it very easy to select its parts. Its contructor requires two arguments:

* `options_tabs`: It is a `list` that defines the nature as well as the ordering of the tabs of the widget. The tabs of the first releases (`'lines'`, `'markers'`, `'numbering'`, `'image'`) are now named after the library that draws them, as there are also tabs for 3D figures. It can get the following values:

| Value                    | Returned widget                     | Description             |
| ------------------------ |:----------------------------------- | :---------------------- |
| ``'lines_matplotlib'``   | `LineMatplotlibOptionsWidget`       | Lines options           |
| ``'lines_3d'``           | `Line3dOptionsWidget`               | 3D lines options        |
| ``'markers_matplotlib'`` | `MarkerMatplotlibOptionsWidget`     | Markers options         |
| ``'markers_3d'``         | `Marker3dOptionsWidget`             | 3D markers options      |
| ``'numbering_matplotlib'`` | `NumberingMatplotlibOptionsWidget` | Numbering options      |
| ``'numbering_3d'``       | `Numbering3dOptionsWidget`          | 3D numbering options    |
| ``'zoom_one'``           | `ZoomOneScaleWidget`                | Single Zoom             |
| ``'zoom_two'``           | `ZoomTwoScalesWidget`               | Zoom per axis           |
| ``'legend'``             | `LegendOptionsWidget`               | Legend options          |
| ``'grid'``               | `GridOptionsWidget`                 | Grid options            |
| ``'image_matplotlib'``   | `ImageMatplotlibOptionsWidget`      | Image options           |
| ``'axes'``               | `AxesOptionsWidget`                 | Axes options            |
| ``'trimesh'``            | `TriMeshOptionsWidget`              | Triangulated mesh options |
| ``'textured_trimesh'``   | `TexturedTriMeshOptionsWidget`      | Textured mesh options   |

* `labels`: This is a `list` that uniquely defines each new object. Thus, the unique keys that define the object categories have the format:
```python
"{}".format(labels)
```

Let us define the `options_tabs`, as well as the labels parameters. The render function will be printing all the selected options.

```{code-cell} ipython3
# Widget's tabs
options_tabs = ['lines_matplotlib', 'markers_matplotlib', 'numbering_matplotlib', 'zoom_one', 'axes']

# Initial object's labels
labels = ['hello', 'world']

# Render function
def render_function(change):
    print(change['new'])
```

Let's now create and display the widget:

```{code-cell} ipython3
rend_wid = RendererOptionsWidget(options_tabs, labels,
                                 render_function=render_function, style='info')
rend_wid
```

The `selected_values` dictionary has the following keys:

```{code-cell} ipython3
print(list(rend_wid.selected_values.keys()))
```

and there is a `dict` with options that corresponds to each key. Additionally, in case there are more than one `labels`, the user can define a different colour per label (`marker_face_colour`, `marker_edge_colour` and `line_colour`) which are returned in a list. The rest of the options are common for all labels.

The render function can be easily replaced as:

```{code-cell} ipython3
def render_function(change):
    print("marker face colour: {}, line colour: {}, zoom: {:.1f}".format(
        rend_wid.selected_values['markers_matplotlib']['marker_face_colour'][0],
        rend_wid.selected_values['lines_matplotlib']['line_colour'][0],
        rend_wid.selected_values['zoom_one']))

rend_wid.replace_render_function(render_function)
```

Finally, the state of the widget can be updated with a new object as follows:

```{code-cell} ipython3
rend_wid.set_widget_state(labels=None, allow_callback=True)
```

## 8. Plot Options
The aim of this widget is to allow the user to select options related with plotting a graph with various curves. It can accomodate options for different curves that are related to markers and lines. It also has options regarding the legend, axes, grid, zoom and figure properties.

The concept behind this widget is very similar to [`RendererOptionsWidget`](#7-renderer-options). The two main differences are:
1. The subwidgets are not selected; they are predefined.
2. In case there are more than one curves, the user can select different line (`line_colour`, `line_style`, `line_width`) and marker (`marker_face_colour`, `marker_edge_colour`, `marker_size`, `marker_style`, `marker_edge_width`) options per curve; not only differeny colours as in the case of [`RendererOptionsWidget`](#7-renderer-options).

Let's define a rendering function that prints the `marker_face_colour` and `line_width` and create the widget assuming that we have two curves:

```{code-cell} ipython3
def render_function(change):
    s = "Marker face colour: {}, Line width: {}".format(
        plot_wid.selected_values['marker_face_colour'],
        plot_wid.selected_values['line_width'])
    print(s)

plot_wid = PlotMatplotlibOptionsWidget(legend_entries=['menpo', 'project'],
                                       render_function=render_function, style='danger')
plot_wid
```

Its selected values are a flat `dict`, which starts with the options of the figure and of the legend:

```{code-cell} ipython3
print(list(plot_wid.selected_values.keys())[:12])
```

There is no `set_widget_state()` in this widget, so the number of curves is the one it was created with. (The widget also lost its `tabs_style` argument; the style of the tabs follows `style`.)

## 9. Linear Model Parameters

The aim of this widget is to tweak the parameters of a linear model to generate new instances. The user can select the number of parameters (`n_parameters`) and between two possible `mode` options:
* `'multiple'`: In this case there will be a different slider per parameter.
* `'single'`: In this case there will be a single slider and a dropdown menu to select the parameter we wish to change.

Also, the widget is able to animate itself, by linearly changing the value of each parameter from zero to minimum to maximum and then back to zero. The functionality of each button is as follows:
> <i class="fa fa-play"></i>  Start the animation playback.<br>
  <i class="fa fa-stop"></i>  Stop the animation playback.<br>
  <i class="fa fa-fast-forward"></i>  Increase the animation's speed.<br>
  <i class="fa fa-fast-backward"></i>  Decrease the animation's speed.<br>
  <i class="fa fa-repeat"></i>  Repeat mode is enabled.<br>
  <i class="fa fa-long-arrow-right"></i>  Repeat mode is disabled.<br>
  _Reset_  Reset the values of all parameters to ``0``.<br>
  _Variance_  Plot the variance of the model.

Let's define a render function that prints the selected parameter values, a toy variance plotting function and create an instance of the widget:

```{code-cell} ipython3
def render_function(change):
    print("Selected parameters: {}".format(change['new']))

def variance_function(name):
    print('PLOT VARIANCE')

param_wid = LinearModelParametersWidget(n_parameters=5, render_function=render_function,
                                        params_str='Parameter ', mode='multiple',
                                        params_bounds=(-3., 3.), plot_variance_visible=True,
                                        plot_variance_function=variance_function, style='info')
param_wid
```

Note that the visibility of the animation buttons and the variance button can be controlled by the `animation_visible` and `plot_variance_visible` arguments, respectively.

Let's now update the state of the widget:

```{code-cell} ipython3
param_wid.set_widget_state(n_parameters=10, params_str='', params_step=0.1, params_bounds=(-10, 10),
                           plot_variance_visible=False, allow_callback=False)
```

Finally, let's create an instance of the widget with a single slider (`mode = 'single'`).

```{code-cell} ipython3
param_wid = LinearModelParametersWidget(n_parameters=15, render_function=render_function,
                                        mode='single', plot_variance_function=variance_function,
                                        style='warning')
param_wid
```

## 10. Result Options

The aim of this widget is to provide options for visualising a `menpofit.result.Result` object. This means that the user can render the final fitting, initial shape as well as ground truth shape with or without the image. These shapes can be viewed either on separate or on the same figure. Note that the widget is "smart" enough to adjust in case there is not an initial shape, ground truth shape or image in the `Result` object.

Let's create a rendering function and a widget instance:

```{code-cell} ipython3
def render_function(change):
    print("Final: {}, Initial: {}, GT: {}, Image: {}, Subplots: {}".format(
            res_wid.selected_values['render_final_shape'],
            res_wid.selected_values['render_initial_shape'],
            res_wid.selected_values['render_gt_shape'],
            res_wid.selected_values['render_image'],
            res_wid.selected_values['subplots_enabled']))

res_wid = ResultOptionsWidget(has_gt_shape=True, has_initial_shape=True, has_image=True,
                              render_function=render_function, style='info')
res_wid
```

Now, let's update the widget state with a new `Result` object that does not have the initial shape and the image object:

```{code-cell} ipython3
res_wid.set_widget_state(has_gt_shape=True, has_initial_shape=False, has_image=False, allow_callback=True)
```

## 11. Iterative Result Options

This widget is a more advanced version of [`ResultOptionsWidget`](#10-result-options). It provides options for both a simple result object (i.e. `Result` in `menpofit.result`) as well as an iterative result object (i.e. `MultiScaleParametricIterativeResult` and `MultiScaleNonParametricIterativeResult`).

It has two tabs:
* `Final`: It has the same functionalities as [`ResultOptionsWidget`](#10-result-options). Its purpose is to visualise the final result of the fitting procedure.
* `Iterations`: This visualises the iterations of the fitting procedure either as an animation or in static figures.

Moreover, the widget has a `tab_update_function` argument that expects a function that gets called when the tab selection changes. The purpose is to update a potential rendering options widget, because not the same options apply for visualising the final result and the iterations of a fitting process.

Let's create an instance of the widget:

```{code-cell} ipython3
def plot_function(name):
    print(name.description)

def render_function(change):
    print(res_wid.selected_values)

def update(change):
    print('Update')

res_wid = IterativeResultOptionsWidget(has_gt_shape=True, has_initial_shape=True, has_image=True, n_shapes=None,
                                       has_costs=False, render_function=render_function,
                                       tab_update_function=update, style='info',
                                       displacements_function=plot_function, errors_function=plot_function,
                                       costs_function=plot_function)
res_wid
```

Let's now update the state of the widget with a `Result` object that has no iterations. Note that the _Iterations_ tab is now empty.

```{code-cell} ipython3
res_wid.set_widget_state(has_gt_shape=False, has_initial_shape=False, has_image=True, n_shapes=None,
                         has_costs=False, allow_callback=True)
```

## 12. Text Print

The aim of this widget is to allow the user to print text within the widget area. For example:

```{code-cell} ipython3
text_per_line = ['> This is the', '> Text Print widget!', '> :-)']

txt_wid = TextPrintWidget(text_per_line, style='danger')
txt_wid
```

Of course the widget text can be updated as:

```{code-cell} ipython3
txt_wid.set_widget_state(['M', 'E', 'N', 'P', 'O'])
```

## 13. Save Figure Options

This section used to be preceded by one on the _Feature Options_ widget (`FeatureOptionsWidget`), which was only used by the `features_selection()` widget. Both are gone, so there is no such section.

The aim of this widget is to allow the user to save a figure to file. It expects as input the renderer object that was used to render a figure (class `MatplotlibRenderer`). There is a similar widget for the figures of `menpo3d`, `Save3dFigureOptionsWidget`.

Let's first generate such a renderer by visualizing an image

```{code-cell} ipython3
import menpo.io as mio

im = mio.import_builtin_asset.lenna_png()
renderer = im.view_landmarks(group='LJSON', figure_size=(6, 4))
```

Then the widget can be called as

```{code-cell} ipython3
save_wid = SaveMatplotlibFigureOptionsWidget(renderer, style='warning')
save_wid
```

Of course, this widget can be used as is in order to save any generated visualization.
