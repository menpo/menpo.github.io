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

# MenpoFit Widgets

The aim of this notebook is to demonstrate the high level widget functions that visualise all the `MenpoFit` objects. They are described in [Main MenpoFit widgets](../../menpowidgets/main_menpofit_widgets.md); here we go through them one by one. It is split in the following sections:

1. __Basics__
2. __Train Models__
3. __Holistic AAM and ATM Widgets__
4. __Patch-based AAM and ATM Widgets__
5. __CLM Widgets__
6. __Fitting Result__
7. __Cumulative Error Distribution__

+++

## 1. Basics

Let's first import all the widgets:

```{code-cell} ipython3
%matplotlib inline
from menpowidgets import (visualize_shape_model_2d, visualize_appearance_model, visualize_aam,
                          visualize_atm, visualize_patch_appearance_model, visualize_patch_aam,
                          visualize_patch_atm, visualize_expert_ensemble, visualize_clm,
                          visualize_fitting_results, plot_ced, visualize_images)
```

They are all functions which have some common arguments:

* __figure_size__: This argument is a `tuple` that defines the size of the rendered figure in inches. The figure size can also be controlled from the _Renderer_ options within the widgets.
* __browser_style__: It can be either ``'buttons'`` or ``'slider'``. This argument exists in widgets that visualize a list of objects (e.g. fitting results). If ``'buttons'``, then the object selection will be done by the <i class="fa fa-plus"></i> / <i class="fa fa-minus"></i> buttons. If ``'slider'``, then the object selection is done using a slider widget.
* __mode__ and __parameters_bounds__: In the widgets of the models, ``'multiple'`` gives a slider per parameter and ``'single'`` a single slider with a menu to select the parameter, and the bounds are those of the sliders in standard deviations.

The old `style` argument (``'coloured'`` or ``'minimal'``) does not exist any more: the widgets have a single look. The functions were renamed with respect to the first releases: `visualize_shape_model` is now `visualize_shape_model_2d` and `visualize_fitting_result` is now `visualize_fitting_results`. Also, the `view_*_widget()` methods of the models and of the fitting results are gone: call the functions of this notebook instead.

Note that all widgets can get as input a `list` of objects with totally different attributes between them. For example, `list` of results with different number of shapes or `list` of `PCAModel` with different number of parameters. Finally, they all have a _Renderer_ tab that has many rendering-related options (such as lines, markers, axes, legend, grid, image) and an _Export_ tab that allows the user to save the figure to file.

+++

## 2. Train Models
Before moving on, let's train some models. First let's import what is needed.

```{code-cell} ipython3
import menpo.io as mio
from menpo.feature import igo

from menpofit.aam import HolisticAAM, PatchAAM, LucasKanadeAAMFitter
from menpofit.atm import HolisticATM, PatchATM
from menpofit.clm import CLM, CorrelationFilterExpertEnsemble
from menpofit.fitter import noisy_shape_from_bounding_box
```

Now let's load a few some training and fitting images from the [LFPW](http://ibug.doc.ic.ac.uk/resources/facial-point-annotations/) database. Since the aim of this widget is to demonstrate the functionalities of widgets, we don't need to train the most performant models, thus only 60 training images are enough for fast training.

```{code-cell} ipython3
from menpo_docs_data import lfpw_like_directory
path_to_lfpw = lfpw_like_directory()  # your data: Path('/path/to/lfpw')

def load_images(path, crop_proportion=None, max_images=None, verbose=True):
    images = []
    for im in mio.import_images(path, max_images=max_images, verbose=verbose):
        # Crop image
        im = im.crop_to_landmarks_proportion(crop_proportion)
        # Convert to greyscale
        if im.n_channels == 3:
            im = im.as_greyscale()
        # Append image object
        images.append(im)
    return images


training_images = load_images(path_to_lfpw / 'trainset',
                              crop_proportion=0.2, max_images=60)
test_images = load_images(path_to_lfpw / 'testset',
                          crop_proportion=0.3, max_images=10)
training_shapes = [im.landmarks['PTS'] for im in training_images]
```

Let's visualize the training images:

```{code-cell} ipython3
visualize_images(training_images)
```

Let's train a simple holistic and patch-based AAM:

```{code-cell} ipython3
aam = HolisticAAM(training_images, holistic_features=igo, scales=(0.5, 1.0), diagonal=150,
                  max_shape_components=20, max_appearance_components=150, verbose=True)
```

```{code-cell} ipython3
patch_aam = PatchAAM(training_images, holistic_features=igo, scales=(0.5, 1.), diagonal=170,
                     patch_shape=[(15, 15), (21, 21)], max_shape_components=20,
                     max_appearance_components=150, verbose=True)
```

Let's also train a holistic and patch-based ATM using the second image as template:

```{code-cell} ipython3
atm = HolisticATM(training_images[1], training_shapes, holistic_features=igo, scales=(0.5, 1.),
                  diagonal=150, max_shape_components=20, verbose=True)
```

```{code-cell} ipython3
patch_atm = PatchATM(training_images[1], training_shapes, holistic_features=igo, scales=(0.5, 1.),
                     diagonal=170, patch_shape=[(15, 15), (21, 21)], max_shape_components=20,
                     verbose=True)
```

Finally, let's train a simple CLM model:

```{code-cell} ipython3
clm = CLM(training_images, diagonal=150, scales=[1.], holistic_features=igo, patch_shape=(19, 19),
          context_shape=(34, 34), expert_ensemble_cls=CorrelationFilterExpertEnsemble,
          max_shape_components=20, verbose=True)
```

## 3. Holistic AAM and ATM Widgets
The shape models and appearance models of the Holistic AAM can be visualised as:

```{code-cell} ipython3
visualize_shape_model_2d([sm.model for sm in aam.shape_models])
```

```{code-cell} ipython3
visualize_appearance_model(aam.appearance_models)
```

Hit the <i class="fa fa-play"></i> button to view an animation of the variance of each component. The AAM can be viewed as:

```{code-cell} ipython3
visualize_aam(aam)
```

Note that these functions replace the `aam.view_shape_models_widget()`, `aam.view_appearance_models_widget()` and `aam.view_aam_widget()` methods of the first releases. The shape model of an AAM is a list with one `OrthoPDM` per scale, whose `.model` is the `PCAModel` that the widget needs.

Now let's also visualize the trained holistic ATM.

```{code-cell} ipython3
visualize_atm(atm)
```

## 4. Patch-based AAM and ATM Widgets
Similarly to the holistic case, the patch-based AAM can be visualised as follows. The appearance model of a patch-based AAM is made of patches, so the widget also needs the points to place them around; we take the mean shape of each scale:

```{code-cell} ipython3
centers = [sm.model.mean() for sm in patch_aam.shape_models]
visualize_patch_appearance_model(patch_aam.appearance_models, centers)
```

```{code-cell} ipython3
visualize_patch_aam(patch_aam)
```

and the patch-based ATM:

```{code-cell} ipython3
visualize_patch_atm(patch_atm)
```

## 5. CLM Widgets

Let's also visualize the CLM widgets. The experts of the ensemble are patches too, so again we pass the points to place them around:

```{code-cell} ipython3
centers = [sm.model.mean() for sm in clm.shape_models]
visualize_expert_ensemble(clm.expert_ensembles, centers)
```

```{code-cell} ipython3
visualize_clm(clm)
```

## 6. Fitting Result

Let's fit the patch-based AAM on the test images in order to create a list of iterative fitting results.

```{code-cell} ipython3
fitter = LucasKanadeAAMFitter(patch_aam, n_shape=[3, 12], n_appearance=[20, 30])
fitting_results = []
for j, im in enumerate(test_images):
    print('{}/{}'.format(j + 1, len(test_images)))
    groundtruth_shape = im.landmarks['PTS']
    initial_shape = noisy_shape_from_bounding_box(groundtruth_shape, groundtruth_shape.bounding_box(),
                                                  noise_type='uniform', noise_percentage=0.02,
                                                  allow_alignment_rotation=False)
    fr = fitter.fit_from_shape(im, initial_shape, gt_shape=groundtruth_shape,
                               max_iters=[10, 15])
    fitting_results.append(fr)
```

The fitting results can be visualized as:

```{code-cell} ipython3
visualize_fitting_results(fitting_results)
```

Of course, a single result can be given as a list of one. This replaces the `view_widget()` method of the results:

```{code-cell} ipython3
visualize_fitting_results([fitting_results[0]])
```

Let's now create a list of `Result` objects with different properties and visualize them. A `Result` is what `to_result()` returns, and keeps only the final shape plus whatever of the image, the initial shape and the ground truth we choose:

```{code-cell} ipython3
flags = [(False, False, False), (True, False, False), (False, True, False), (False, False, True),
         (True, True, False), (True, False, True), (False, True, True), (True, True, True)]

frs = [fitting_results[0]]
for k, (image, initial, gt) in enumerate(flags):
    # cycle through the results, there may be fewer than the combinations
    fr = fitting_results[(k + 1) % len(fitting_results)]
    frs.append(fr.to_result(pass_image=image, pass_initial_shape=initial, pass_gt_shape=gt))
frs.append(fitting_results[-1])

visualize_fitting_results(frs)
```

Note that the widget adapts itself to the properties of each fitting result object.

+++

## 7. Cumulative Error Distribution

The fitting errors can be nicely visualized with a widget for plotting Cumulative Error Distributions (CED). Let's first create a `list` with the initial and final fitting errors.

```{code-cell} ipython3
initial_errors = [r.initial_error() for r in fitting_results]
final_errors = [r.final_error() for r in fitting_results]
```

and plot the curves:

```{code-cell} ipython3
plot_ced([initial_errors, final_errors], legend_entries=['Initial', 'Final'])
```
