Every geometry to render inherits from IShape:

## IShape

```csharp
public interface IShape
{
        /// <summary>
        /// Is this shape instance valid, i.e. is the necessary data provided to render the shape
        /// </summary>
        bool IsValid { get; }

        /// <summary>
        /// Fill color to use when rendering this shape
        /// </summary>
        Color FillColor { get; set; }

        /// <summary>
        /// Stroke color to use when rendering this shape
        /// </summary>
        Color StrokeColor { get; set; }

        /// <summary>
        /// Stroke width
        /// </summary>
        float StrokeWidth { get; set; }

        /// <summary>
        /// Is this shape selected
        /// </summary>
        bool IsSelected { get; set; }

        /// <summary>
        /// Color to set shape as when it is selected
        /// </summary>
        Color SelectedColor { get; set; }
}
```

There are 2 built in shapes that can be used, VectorShape and LineShape.

## VectorShape
VectorShape can be used to render any general SVG / geometry. The shape to render is defined by a SVG data string.
VectorShape has a few additional properties that extend IShape:

* GeometryPath - SVG data describing how to render the shape
* PixelXLocation - X Location to render shape at
* PixelYLocation - Y Location to render shape at
* Scaling - Scaling to apply to shape when rendering

## LineShape
LineShape can be used to render lines. Technically VectorShape could be used to draw lines as well, but LineShape is easier to use as you can just define various points to draw lines between.

* LineNodes - Collection of Points that lines will be drawn between
* IsLineClosed - Set to True to connect the first and last point together

## Custom Shapes
In a future version anything of type IShape can be rendered, but as of the current version this is not implemented yet.