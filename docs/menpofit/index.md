
<div style="display: flex; align-items: center; flex-direction: column;">
  <img src="../_static/logo/menpofit.png" alt="menpofit" width="30%" style="display: flex;">
  </br>
  <div style="display: flex; align-items: center; justify-content: center; margin-top: 4px; margin-bottom: 20px">
    <a href="https://github.com/menpo/menpofit" style="display: flex;">
      <img src="http://img.shields.io/github/release/menpo/menpofit.svg?style=flat-square" alt="Github Release"/>
    </a>
    <a style="text-decoration: none; color: grey; margin: 5px 25px;" href="https://github.com/menpo/menpofit">
      <button class="download_button">View on Github</button>
    </a>
    <a href="https://github.com/menpo/menpofit/blob/master/LICENSE.txt" style="display: flex;">
      <img src="http://img.shields.io/badge/License-BSD-green.svg" alt="BSD License"/>
    </a>
  </div>
</div>

# menpofit

`menpofit` is Menpo Project's Python package for building, fitting and manipulating state-of-the-art 2D deformable models.

We strongly advise you to first visit the [**Basics**](basics.md "Basic concepts and assumptions in menpofit") section in order to understand the fundamental concepts and assumptions that are made in `menpofit`, before reading about the actual methods.

`menpofit` provides solutions to the following problems:

## Affine Image Alignment
> An Affine Image Alignment algorithm aims to find the optimal alignment between an input image and a template image with respect to the parameters of an affine transform.

The methods that are implemented in `menpofit` are:
- [**Lucas-Kanade (LK)**](lk.md "Lucas-Kanade")
  - _Optimization Algorithms:_ Forward Additive, Forward/Inverse Compositional
  - _Residuals:_ SSD, Fourier SSD, ECC, Gradient Correlation, Gradient Images


## Deformable Image Alignment
> Deformable Image Alignment aims to get the optimal alignment between an input image and a template image with respect to the parameters of a statistical parametric shape model.

The methods that are implemented in `menpofit` are:
- [**Active Template Model (ATM)**](atm.md "Active Template Model")
  - _Model Variants:_ Holistic, Patch-based, Masked, Linear, Linear Masked
  - _Optimization Algorithm:_ Lucas-Kanade Gradient Descent


### Landmark Localization
A deformable object is commonly represented with a set of landmarks which correspond to semantically meaningful parts.

> Landmark Localization is the problem of localizing the landmark points that correspond to a deformable model in an input image.

The models that are implemented in `menpofit` are:
- [**Active Appearance Model (AAM)**](aam.md "Active Appearance Model")
  - _Model Variants:_ Holistic, Patch-based, Masked, Linear, Linear Masked
  - _Optimization Algorithms:_ Lucas-Kanade, Cascaded-Regression
- [**Active Pictorial Structures (APS)**](aps.md "Active Pictorial Structures")
  - _Model Variant:_ Generative
  - _Optimization Algorithm:_ Weighted Gauss-Newton Optimisation with fixed Jacobian and Hessian
- [**Constrained Local Model (CLM)**](clm.md "Constrained Local Model")
  - Active Shape Model
  - Regularised Landmark Mean Shift
- [**Ensemble of Regression Trees (ERT)**](ert.md "Ensemble of Regression Trees")
  - \[provided by [DLib](http://dlib.net/ "dlib C++ Library")\]
- [**Supervised Descent Method (SDM)**](sdm.md "Supervised Descent Method")
  - _Model Variants:_ Non Parametric, Parametric Shape, Parametric Appearance, Fully Parametric


If you are not sure which to use, read [Which model should I use?](choosing.md "A comparison of the models").

### 3D Morphable Models
[**3D Morphable Models**](morphable_model.md "3D Morphable Models") fit a 3D model of a face's shape and texture, and the camera,
to an image from its landmarks (with the `3d` extra: `pip install "menpofit[3d]"`).

Finally, please see the [References](references.md "List of implemented papers") for an indicative list of papers that are implemented in `menpofit`.

#### Deformable Objects
Note that all the examples of this `menpofit` user guide are based on the human face for demonstration purposes.
The Menpo Project is **not** specific to the human face and can be used for any kind of deformable object, such as
the human body (skeleton), human hand, cat face and car sideview.
<center>
  <img src="media/face_shape_model.gif" alt="face_model" style="width:29%;">
  <img src="media/cat_shape_model.gif" alt="cat_model" style="width:24%;">
  </br>
  <img src="media/body_shape_model.gif" alt="body_model" style="width:19%;">
  <img src="media/hand_shape_model.gif" alt="hand_model" style="width:25%;">
  </br>
  <img src="media/car_shape_model.gif" alt="car_model" style="width:30%;">
</center>

```{toctree}
:titlesonly:
:hidden:
:maxdepth: 2

Basics </menpofit/basics>
Which model should I use? </menpofit/choosing>
Every Model, Built and Fitted </menpofit/models>
Point Distribution Model </menpofit/pdm>
Affine Image Alignment </menpofit/affine_image_alignment>
Deformable Image Alignment </menpofit/deformable_image_alignment>
Landmark Localization </menpofit/landmark_localization>
3D Morphable Models </menpofit/morphable_model>
References </menpofit/references>
API Documentation <https://menpofit.readthedocs.io/>
```
