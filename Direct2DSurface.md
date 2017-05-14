The Direct2DSurface control is the XAML control which renders shapes via Direct2D.

```xaml
<wpfDirect2D:Direct2DSurface Shapes="{Binding Geometries}" SelectedShape="{Binding SelectedShape}" />
```

* Shapes
  * Collection of Shapes to render. For performance reasons this Binding does not support ObservableCollections at this time. For now, to rerender the Shapes collection manually raise a PropertyChangedEvent on the Binding.
* SelectedShape
  * The Selected rendered Shape. For now only supports OneWay bindings, changing the bound property will not change what Shape is renderd as the "selected" shape.
