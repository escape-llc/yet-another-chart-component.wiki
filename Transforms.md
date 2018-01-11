This page is mostly so I can remember the Linear Algebra used in this package.

## The `Matrix`
Let's start with this thing, which is a `struct` not a `class`, which has subtle semantics in C#.  Simply treat them as immutable things that are equal by "content" not reference.

## The Algebra
In the "graphics" realm everything is laid out using square matrices for transforms, and column vectors for coordinates.  This coordinate system is extended *by one column* of a specific format, and also in the coordinate.

* In 2 dimensions the extension is (0 0 1) and the coordinate (x y 1).
* In 3 dimensions the extension is (0 0 0 1) and the coordinate (x y z 1).
* Sometimes the coordinate component is called `w` and can be other values.

This whole thing creates *affine transformations* and *homogeneous coordinates* amenable to the linear algebra of geometric transformations.

## Back to the `Matrix`
The `Matrix` is an "abbreviated" version of the *2D affine transform matrix*.  It only stores the *first two columns* of the 3-by-3 matrix, because the third column is always (0 0 1).  And **even cooler** this holds true during multiplication; the third column *magically cancels out* to (0 0 1)!

### Breakdown
There are two "general" components to the transformation:

* the scale/rotation component (upper 2x2) called `M11,M12,M21,M22`
* the translation component (lower 1x2) called `OffsetX,OffsetY`

The *translation* component is actually the reason for the extra column!

## XAML Transforms
The XAML subsystem has tons of support for transforms, e.g. `TranslateTransform` etc.  These are great when you are on the UI thread, because *they require the UI thread* or you get `Exception`.

In spite of this, we still implemented `Matrix` multiplication (it's easy) for use in background tasks and test cases.

### Animating XAML Transforms
In spite of all the amazing `Matrix` support, you *cannot animate `MatrixTransform`*!  Now this might sound like a bummer, but remember that these transforms *compose* so a rotate/scale/translate individually create the same transform as the one of them multiplied together.

If you are animating, it is best to keep "key" components of a transform *pipeline* expressed by `ScaleTransform` et al, so you can animate those.

## Rendering
Those familiar with graphics programming know about the linear algebra equation for rendering: `MVP` where each letter is a 3x3 affine transformation matrix:

* `M` is for _model_
* `V` is for _view_
* `P` is for _projection_

As an aside, we don't use the `V` matrix; assume it's the *identity matrix*.

Take your coordinates in a column (1x3) vector and multiply, and you get the final "device" coordinate as a column vector.