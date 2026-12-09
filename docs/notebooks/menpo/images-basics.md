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

# Image Basics

This notebook presents the basics about images within Menpo. It includes the following sections:
    
 1. Introduction
 2. Image
 3. Boolean Image
 4. Masked Image
 5. Widgets

+++

## 1. Introduction

**Images** are simply **n-dimensional** regular arrays of **pixels** where **n >= 2**. Each pixel has **k-channels** of information. All pixels and all channels are of the same data type, but there is no restriction in general on what that data type is.

`MaskedImage` is the one subclass of `Image`, and a mask is itself an `Image` of one channel of `bool` pixels. The vast majority of the functionality is provided by `Image` and hence available on masks and masked images too - they are explained in this notebook.

**Note that for efficieny reasons, we store images by having the channels in the first axis!**

Thus, we use the syntax 
    
    ([k], i, j, ...., l)
    
to declare an image shape. The `i` is the size of the first image dimension, `j` the second. This image is of `n` dimensions - the final spatial dimension being of size `l`. The `[]` sybolizes that this is the channel axis - this image has `k` channels. A few examples for clarity:

- low-resolution greyscale image: `([1], 320, 240)`
- high-resolution RGB image: `([3], 1700, 1650)`
- intensity voxel image: `([1], 1024, 1024, 1024)`

commonly the channel has an explicit meaning - these are symbolized by a `<>`. For example:
    
- low-resolution greyscale image: `(<I>, 320, 240)`
- high-resolution RGB image: `(<R, G, B>, 1700, 1650)`
- depth image: `(<Z>, 1024, 768)`

We now use this notation to explain all of the image classes. As a final note - some classes are fixed to have only one channel. The constructors for these images don't expect you to pass a numpy array in with a dead axis on the end all the time. To signify this, the channel signature includes an exclamation mark to show it is implictly generated for you, for example

- depth image: `(!<Z>!, 1024, 768)` 

+++

To aid with the explanations, lets import the good old Takeo and Lena images. `import_builtin_asset(asset_name)` or `import_builtin_asset.asset_name()` allows us to quickly grab a few builtin images

```{code-cell}
%matplotlib inline
import numpy as np
import menpo.io as mio

lenna = mio.import_builtin_asset('lenna.png')
takeo_rgb = mio.import_builtin_asset.takeo_ppm() # equivalent to: mio.import_builtin_asset('takeo.ppm')
# Takeo is RGB with repeated channels - convert to greyscale
takeo = takeo_rgb.as_greyscale(mode='average')
```

```{code-cell}
print('Lenna is a {}'.format(type(lenna)))
print('Takeo is a {}'.format(type(takeo)))
```

## 2. Image

`([k], i, j, ...., n)`

+++

All images are `Image` instance, and a large bulk of functionality can be explored in this one class.

```{code-cell}
from menpo.image import Image
print("Lenna 'isa' Image: {}".format(isinstance(lenna, Image)))
print("Takeo 'isa' Image: {}".format(isinstance(takeo, Image)))
```

**pixels**
- The actual data of the image is stored on the `self.pixels` property. `self.pixels[0]` is refered to as the *channel axis* - it is always present on an instantiated subclass of `Image` (even if for instance we know the number of channels to always be 1)

```{code-cell}
print('Takeo shape: {}'.format(takeo.pixels.shape))
print('The number of channels in Takeo is {}'.format(takeo.pixels.shape[0]))
print("But the right way to find out is with the 'n_channels' property: {}".format(takeo.n_channels))
print('n_channels for Lenna is {}'.format(lenna.n_channels))
```

**shape**
- The `self.shape` of the image is the spatial dimension of the array- that's `(i, j, ..., n)`

```{code-cell}
print('Takeo has a shape of {}'.format(takeo.shape))
print('Lenna has a shape of {}'.format(lenna.shape))
```

**width and height**
- Annoyingly, images have a very a peculiar format. The `0`'th axis of pixels is the 'height' or 'y' axis, and it starts at the top of the image and runs down. The `1`'st axis is the 'width' or 'x' axis - it starts from the left of the image and runs across.

Most of the time worrying about this will lead you into hot water - it's a lot better to not get bogged down in the terminology and just consider the image as an array, just like all our other data. As a result, all our algorithms, such as gradient, will be ordered by axis `0,1,...,n` not `x,y, z` (as this would be axis `1,0,2`). The `self.shape` we printed above was the shape of the underlying array, and so was semantically `(height, width)`. You can use the `self.width` and `self.height` properties to check this for yourself if you ever get confused though

```{code-cell}
print('Takeo\'s arrangement in memory (for maths) is {}'.format(takeo.shape))
print('Semantically, Takeo has W:{} H:{}'.format(takeo.width, takeo.height))
print(takeo)  # shows the common semantic labels
```

**centre**
- Returns the gemetric centre of the image, in axis ordering

```{code-cell}
# note that this is (axis0, axis1), which is (height, width) or (Y, X)!
print('The centre of Takeo is {}'.format(takeo.centre()))
```

**counts**
- Image metrics are directly accessable as properties. Note that `n_pixels` is channel independent - to find the total size of the array (including channels) use `n_elements`.

```{code-cell}
print('Lenna n_dims : {}'.format(lenna.n_dims))
print('Lenna n_channels : {}'.format(lenna.n_channels))
print('Lenna n_pixels : {}'.format(lenna.n_pixels))
print('Lenna n_elements: {}'.format(lenna.n_elements))
```

**view**
- As you'd expect, all images are viewable.

```{code-cell}
takeo.view();
```

- And the `view()` function has several options, such as `render_axes`, `axes_font_weight`, `alpha`, `figure_size` and others.

```{code-cell}
# render lenna with axes and transparency!
lenna.view(render_axes=True, axes_font_weight='bold', alpha=0.8, figure_size=(7, 5));
```

- You can pass the `channels=x` to inspect a single channel of the image...

```{code-cell}
# viewing Lenna's red channel...
lenna.view(channels=0);
```

...or more than one channels, e.g. `channels=[1, 2]`

```{code-cell}
# viewing Lenna's green and blue channels...
lenna.view(channels=[1, 2]);
```

**crop**
- All images are cropable. `crop()` returns the cropped image without changing the instance it is called on. To crop we provide the minimum values per dimension where we want the crop to start, and the maximum values where we want the crop to end. For example, to crop Takeo from the centre down to the bottom corner, we could do

```{code-cell}
takeo_cropped = takeo.crop(takeo.centre(), np.array(takeo.shape))
takeo_cropped.view();
```

**rescale**
- All images are rescalable. Simply choose the scale factor you wish to apply. For instance, to make Lena twice as big

```{code-cell}
lenna_double = lenna.rescale(2.0)
print(lenna_double)
```

**landmark support**
- All Images are landmarkable. Let's import an image that has landmarks attached

```{code-cell}
breakingbad = mio.import_builtin_asset('breakingbad.jpg')
breakingbad.view_landmarks(group='PTS');
```

```{code-cell}
print(breakingbad.landmarks)
```

- It can sometimes be useful to constrain an image to be bound around it's landmarks. Two convienience methods exist to do just this. The one expects a `boundary` argument...

```{code-cell}
bb = breakingbad.crop_to_landmarks(boundary=20)
# note that this method is smart enough to not stray outside the boundary of the image
bb.view_landmarks(group='PTS', marker_size=10, marker_edge_colour='k', marker_face_colour='w', marker_edge_width=2);
```

...and the other a `proportion` value

```{code-cell}
bb = breakingbad.crop_to_landmarks_proportion(0.3)
# note that this method is smart enough to not stray outside the boundary of the image
bb.view_landmarks(group='PTS', render_numbering=True, numbers_font_size=14, numbers_font_weight='bold');
```

Note that the `view_landmarks()` has lots of rendering options regarding axes, numbers, lines, marker and legend.

+++

## 3. Masks

`(!<B>!, i, j, ...., n)`

+++

A mask is an `Image` of a single channel of `bool` pixels, and `Image` has the mask methods (`n_true`, `true_indices`, `invert`...). It is an `Image`, so all of the above features apply again. (`BooleanImage` is deprecated: its constructors still work, with a warning, and give an `Image`.)

```{code-cell}
from menpo.image import Image
random_seed = np.random.random(lenna.shape) # shape doesn't include channel - and that's what we want
random_mask = Image(random_seed > 0.5)
print("the mask's shape is as expected: {}".format(random_mask.shape))
print("the channel has been added to the mask's pixel's shape for us: {}".format(random_mask.pixels.shape))
random_mask.view();
```

Note that a 2D `bool` array doesn't need the redundant channel axis - it's created for you.

**init_blank()**
- If you just want a quick all true or all false mask use `Image.init_blank` with `dtype=bool`.

```{code-cell}
all_true_mask = Image.init_blank((120, 240), fill=True, dtype=bool)
all_false_mask = Image.init_blank((120, 240), fill=False, dtype=bool)
```

**metrics**
- It's trivial to find out how many True and False elements there are in the mask

```{code-cell}
print('n_pixels on random_mask: {}'.format(random_mask.n_pixels))
print('n_true pixels on random_mask: {}'.format(random_mask.n_true()))
print('n_false pixels on random_mask: {}'.format(random_mask.n_false()))
print('proportion_true on random_mask: {:.3}'.format(random_mask.proportion_true()))
print('proportion_false on random_mask: {:.3}'.format(random_mask.proportion_false()))
```

**true_indices/false_indices** 
- In addition, a mask has functionality that aids in the use of the class as a mask to another image. The indices properties give you access to the coordinates of the True and False values as if the mask had been flattened.

```{code-cell}
from copy import deepcopy
small_amount_true = deepcopy(all_false_mask)
small_amount_true.pixels[0, 4, 8] = True
small_amount_true.pixels[0, 15, 56] = True
small_amount_true.pixels[0, 0, 4] = True
print(small_amount_true.true_indices())  # note the ordering is incremental C ordered
print('The shape of true indices: {}'.format(small_amount_true.true_indices().shape))
print('The shape of false indices: {}'.format(small_amount_true.false_indices().shape))
```

**indices**
- For completion, you can request the indices of the whole mask

```{code-cell}
print('The shape of indices: {}'.format(small_amount_true.indices().shape))
# note that indices = true_indices + false_indices
```

**pixels[0]**
- if you need to directly mask another image of the same size (with an arbitrary number of channels) use the mask's `bool` array, `pixels[0]`. This is used heavily in `MaskedImage`.

```{code-cell}
lenna_masked_pixels_flatted = lenna.pixels[0, random_mask.pixels[0]]
lenna_masked_pixels_flatted.shape
# note we can only do this as random_mask is the shape of lenna
print('Is Lenna and random mask the same shape? {}'.format(lenna.shape == random_mask.shape))
```

**print**
- often, you just want an overview of an image. Just print it to get a quick summary

```{code-cell}
print(random_mask)
print(lenna)
print(takeo)
```

## 4. MaskedImage

`([k], i, j, ...., n)`

+++

The last `Image` subclass is `MaskedImage`. Note that **all images imported through menpo.io are instances of Image** and you should manually convert them to `MaskedImage` instances if you wish. Just like you would expect, `MaskedImage`s have a mask attached to them which augments their usual behavior.

+++

**mask**
- All `MaskedImage`s have a mask of appropriate size, an `Image` of one channel of `bool` pixels, at the `mask` property. On construction, a mask can be specified at the `mask` kwarg (either a boolean `ndarray` or any one-channel `Image`). If nothing is provided, the mask is set to all true. A `MaskedImage` with an all true mask behaves exactly as an Image - abeit with a performance penalty. An `Image` instance can be converted to `MaskedImage` using the `as_masked()` method.

```{code-cell}
takeo_masked = takeo.as_masked()
print(takeo_masked.mask)
takeo_masked.mask.view(figure_size=(6, 4), render_axes=True);

breakingbad_masked = breakingbad.as_masked()
print(breakingbad_masked.mask)
breakingbad_masked.mask.view(new_figure=True, figure_size=(6, 4), render_axes=True);
```

**constrain_mask_to_landmarks**
- It restricts the mask to the convex hull of a group of landmarks (e.g. PTS): pixels outside it become False, pixels inside keep their mask value. If no group is given and there is only one, it is used.

```{code-cell}
bb_masked_constrained = breakingbad_masked.constrain_mask_to_landmarks()
bb_masked_constrained.mask.view();
bb_masked_constrained.view_landmarks(new_figure=True);
```

**view behavior**
- By default, only the masked part of a masked image is shown when viewing

```{code-cell}
bb_masked_constrained.view();
```

- Use `masked=False` to see everything.

```{code-cell}
bb_masked_constrained.view(masked=False);
```

**as_vector() / from_vector() behavior**
- The `as_vector()` and `from_vector()` methods on `MaskedImage`s only returns `True` mask values flattened.

```{code-cell}
print('bb_masked_constrained has {} pixels, but only {} are '
      'masked.'.format(bb_masked_constrained.n_pixels, bb_masked_constrained.n_true_pixels()))
print('bb_masked_constrained has {} elements (3 x n_pixels)'.format(bb_masked_constrained.n_elements))
vectorized_bad = bb_masked_constrained.as_vector()
print('vector of bb_masked_constrained is of shape {}'.format(vectorized_bad.shape))
```

**constrain_mask_to_landmarks**
Restricts the mask to the convex hull of a group of landmarks (e.g. `PTS`): pixels outside it become False, pixels inside keep their mask value. If no group is given and there is only one, it is used.

+++

## 5. Widgets

+++

Finally, it is worth noticing than most of the previous image information and visualization options (and others, like image saving) can be conveniently accessed from a specifically designed `Image` **IPython Notebook Widget**. Note that the widget functionality is provided by the menpowidgets project and should be installed separately using conda (`conda install -c conda-forge menpowidgets`).

The widget has several options related to channels, landmarks and the renderer itself.

```{code-cell}
from menpowidgets import view_widget

view_widget(breakingbad)
```

Similarly, a `list` of images can be viewed using the `visualize_images()` widget. The widget allows to animate through the images.

```{code-cell}
from menpowidgets import visualize_images

visualize_images([takeo, breakingbad_masked, lenna])
```
