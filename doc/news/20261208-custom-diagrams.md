# Custom Diagrams in ZEISS INSPECT 2027

```{eval-rst}
.. feed-entry::
   :date: 2026-12-08 11:00
```

ZEISS INSPECT 2027 introduces **custom diagrams** as the successor to scripted diagrams. They give Apps more flexibility to visualize data from custom actual and nominal elements, with options for interactive views.

![Custom diagrams with element and point-cloud overlays](../howtos/using_custom_diagrams/assets/custom_diagrams.png)

The diagram API supports the built-in SVG renderer as well as custom renderer implementations. Overlays can connect diagram regions or points with project elements, enabling interactions such as selecting related measurement data.

Get started with the [Using Custom Diagrams](../howtos/using_custom_diagrams/using_custom_diagrams.md) guide. Custom diagrams use [custom actual/nominal elements](../howtos/custom_elements/custom_nominals_actuals.md) as data sources. For class details, see the [CustomDiagram](../python_api/python_api.md#gomapiextensionsdiagramscustomdiagram) and [SVGDiagram](../python_api/python_api.md#gomapiextensionsdiagramssvgdiagram) API references, and explore the [custom diagram examples](https://github.com/ZEISS/zeiss-inspect-app-examples/tree/main/AppExamples/custom_diagrams).
