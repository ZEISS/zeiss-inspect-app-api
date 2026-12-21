---
myst:
    html_meta:
        "description": "Examples for using the ZEISS INSPECT 2027 App Python API"
        "keywords": "Metrology, ZEISS INSPECT, Python API, App API, GOM API, Scripting, Add-ons, Apps, Examples"
---

<style>
    .example-block-odd {
        background-color: #f3f6f6;
        padding: 10px;
    }
    .example-block-even {
        background-color: #ffffff;
        padding: 10px;
    }
    h2 {
        margin-top: 24px;
        margin-bottom: 4px;
    }
    .rst-content h2 {
        margin-bottom: 4px;
    }
    .small-margin {
        margin-top: 4px;
    }
</style>
# ZEISS INSPECT App Examples Overview

```{important}
The examples provided here serve as illustrative versions of ZEISS INSPECT Apps. They are not intended for productive use.
Users may utilize these examples at their own risk, and ZEISS assumes no liability for their use.
```

## custom_diagrams &mdash; How to create custom diagrams

<hr class="small-margin">
<section id="customdiagramexamples">
<div id="customdiagramexamples" class="example-block-odd">
<h3>CustomDiagramExamples — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_diagrams/CustomDiagramExamples/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customdiagramexamples" title="Link to this heading"></a></h3>


:Description:
    Self-contained custom diagram examples: basic rendering, element overlay, and point-cloud overlay.

:References:
    [HowTo - Custom Diagrams](https://zeiss.github.io/zeiss-inspect-app-api/main/howtos/using_custom_diagrams/using_custom_diagrams.html), [HowTo - Custom Elements](https://zeiss.github.io/zeiss-inspect-app-api/main/howtos/custom_elements/custom_nominals_actuals.html), [API - diagrams](https://zeiss.github.io/zeiss-inspect-app-api/main/python_api/python_api.html#gom-api-extensions-diagrams)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#custom-diagrams">![Static Badge](https://img.shields.io/badge/custom--diagrams-blue)</a> <a href="#custom-elements">![Static Badge](https://img.shields.io/badge/custom--elements-blue)</a> <a href="#overlay">![Static Badge](https://img.shields.io/badge/overlay-blue)</a> <a href="#matplotlib">![Static Badge](https://img.shields.io/badge/matplotlib-blue)</a> 

</div>

</section>

<section id="osmmapcustomdiagram">
<div id="osmmapcustomdiagram" class="example-block-even">
<h3>OSMMapCustomDiagram — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_diagrams/OSMMapCustomDiagram/doc/Documentation.md">view</a> 
<a class="headerlink" href="#osmmapcustomdiagram" title="Link to this heading"></a></h3>


:Description:
    Display geolocation data in an OpenStreetMap custom diagram.

:References:
    [HowTo - Custom Diagrams](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/using_custom_diagrams/using_custom_diagrams.html), [API - diagrams](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-diagrams-customdiagram)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#custom-diagrams">![Static Badge](https://img.shields.io/badge/custom--diagrams-blue)</a> <a href="#custom-elements">![Static Badge](https://img.shields.io/badge/custom--elements-blue)</a> <a href="#cartopy">![Static Badge](https://img.shields.io/badge/cartopy-blue)</a> <a href="#openstreetmap">![Static Badge](https://img.shields.io/badge/openstreetmap-blue)</a> 

</div>

</section>


## custom_elements &mdash; How to create custom elements

<hr class="small-margin">
<section id="customcircle">
<div id="customcircle" class="example-block-odd">
<h3>CustomCircle — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomCircle/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customcircle" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual circle element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Circle](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-circle), [API - nominals.Circle](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-circle)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#circle">![Static Badge](https://img.shields.io/badge/circle-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customcone">
<div id="customcone" class="example-block-even">
<h3>CustomCone — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomCone/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customcone" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual cone element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Cone](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-cone), [API - nominals.Cone](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-cone)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#cone">![Static Badge](https://img.shields.io/badge/cone-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customcurve">
<div id="customcurve" class="example-block-odd">
<h3>CustomCurve — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomCurve/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customcurve" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual curve element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Curve](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-curve), [API - nominals.Curve](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-curve)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#curve">![Static Badge](https://img.shields.io/badge/curve-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customcurveinspection">
<div id="customcurveinspection" class="example-block-even">
<h3>CustomCurveInspection — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomCurveInspection/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customcurveinspection" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a Custom Curve Inspection element using the gom.api.extensions.inspections.Curve API. A curve inspection assigns per-vertex deviation values to a curve element, displayed as a color-coded deviation plot along the curve.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_inspections.html), [API - inspections.Curve](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-inspections-curve)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#curve-check">![Static Badge](https://img.shields.io/badge/curve--check-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> <a href="#inspection">![Static Badge](https://img.shields.io/badge/inspection-blue)</a> 

</div>

</section>

<section id="customcylinder">
<div id="customcylinder" class="example-block-odd">
<h3>CustomCylinder — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomCylinder/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customcylinder" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual cylinder element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Cylinder](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-cylinder), [API - nominals.Cylinder](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-cylinder)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#cylinder">![Static Badge](https://img.shields.io/badge/cylinder-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customdistance">
<div id="customdistance" class="example-block-even">
<h3>CustomDistance — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomDistance/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customdistance" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual distance element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Distance](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-distance), [API - nominals.Distance](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-distance)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#distance">![Static Badge](https://img.shields.io/badge/distance-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customplane">
<div id="customplane" class="example-block-odd">
<h3>CustomPlane — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomPlane/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customplane" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual plane element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Plane](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-plane), [API - nominals.Plane](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-plane)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#plane">![Static Badge](https://img.shields.io/badge/plane-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="custompoint">
<div id="custompoint" class="example-block-even">
<h3>CustomPoint — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomPoint/doc/Documentation.md">view</a> 
<a class="headerlink" href="#custompoint" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual offset point element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Point](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-point), [API - nominals.Point](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-point)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#point">![Static Badge](https://img.shields.io/badge/point-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="custompointcloud">
<div id="custompointcloud" class="example-block-odd">
<h3>CustomPointCloud — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomPointCloud/doc/Documentation.md">view</a> 
<a class="headerlink" href="#custompointcloud" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual point cloud element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.PointCloud](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-pointcloud), [API - nominals.PointCloud](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-pointcloud)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#point-cloud">![Static Badge](https://img.shields.io/badge/point--cloud-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customprobemeasuredcurve">
<div id="customprobemeasuredcurve" class="example-block-even">
<h3>CustomProbeMeasuredCurve — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomProbeMeasuredCurve/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customprobemeasuredcurve" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom actual probe measured curve element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.ProbeMeasuredCurve](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-probemeasuredcurve)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#probe-measured-curve">![Static Badge](https://img.shields.io/badge/probe--measured--curve-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customscalarinspection">
<div id="customscalarinspection" class="example-block-odd">
<h3>CustomScalarInspection — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomScalarInspection/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customscalarinspection" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a Custom Scalar Inspection element using the gom.api.extensions.inspections.Scalar API. A scalar inspection compares the deviation of an existing inspection element against user-defined tolerance limits, creating a new check result on top of the original inspection.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_inspections.html), [API - inspections.Scalar](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-inspections-scalar)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#scalar-check">![Static Badge](https://img.shields.io/badge/scalar--check-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> <a href="#inspection">![Static Badge](https://img.shields.io/badge/inspection-blue)</a> 

</div>

</section>

<section id="customsection">
<div id="customsection" class="example-block-even">
<h3>CustomSection — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomSection/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customsection" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual section element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Section](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-section), [API - nominals.Section](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-section)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#section">![Static Badge](https://img.shields.io/badge/section-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customsequence">
<div id="customsequence" class="example-block-odd">
<h3>CustomSequence — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomSequence/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customsequence" title="Link to this heading"></a></h3>


:Description:
    Example for a custom sequence element that creates a datum plane through 3 reference points.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - sequence.CustomSequence](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-sequence-customsequence)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#custom-sequence">![Static Badge](https://img.shields.io/badge/custom--sequence-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> <a href="#datum-plane">![Static Badge](https://img.shields.io/badge/datum--plane-blue)</a> <a href="#reference-points">![Static Badge](https://img.shields.io/badge/reference--points-blue)</a> 

</div>

</section>

<section id="customsurface">
<div id="customsurface" class="example-block-even">
<h3>CustomSurface — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomSurface/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customsurface" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual surface element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Surface](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-surface), [API - nominals.Surface](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-surface)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#surface">![Static Badge](https://img.shields.io/badge/surface-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customsurfacecurve">
<div id="customsurfacecurve" class="example-block-odd">
<h3>CustomSurfaceCurve — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomSurfaceCurve/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customsurfacecurve" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual surface curve element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.SurfaceCurve](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-surfacecurve), [API - nominals.SurfaceCurve](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-surfacecurve)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#surface-curve">![Static Badge](https://img.shields.io/badge/surface--curve-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customsurfacedeformmesh">
<div id="customsurfacedeformmesh" class="example-block-even">
<h3>CustomSurfaceDeformMesh — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomSurfaceDeformMesh/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customsurfacedeformmesh" title="Link to this heading"></a></h3>


:Description:
    This example creates a custom actual surface by applying trimesh noise deformation to a selected mesh or CAD body.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Surface](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-surface)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#mesh">![Static Badge](https://img.shields.io/badge/mesh-blue)</a> <a href="#surface">![Static Badge](https://img.shields.io/badge/surface-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> <a href="#trimesh">![Static Badge](https://img.shields.io/badge/trimesh-blue)</a> 

</div>

</section>

<section id="customsurfaceinspection">
<div id="customsurfaceinspection" class="example-block-odd">
<h3>CustomSurfaceInspection — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomSurfaceInspection/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customsurfaceinspection" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a Custom Surface Inspection element using the gom.api.extensions.inspections.Surface API. A surface inspection assigns per-vertex deviation values to a mesh element, displayed as a color-coded deviation map on the surface.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_inspections.html), [API - inspections.Surface](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-inspections-surface)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#surface-check">![Static Badge](https://img.shields.io/badge/surface--check-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> <a href="#inspection">![Static Badge](https://img.shields.io/badge/inspection-blue)</a> 

</div>

</section>

<section id="customvalueelement">
<div id="customvalueelement" class="example-block-even">
<h3>CustomValueElement — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomValueElement/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customvalueelement" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom nominal/actual value element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.ValueElement](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-valueelement), [API - nominals.ValueElement](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-nominals-valueelement)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#value-element">![Static Badge](https://img.shields.io/badge/value--element-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customvolume">
<div id="customvolume" class="example-block-odd">
<h3>CustomVolume — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomVolume/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customvolume" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom actual volume element from artificial voxel data (NumPy array).

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.Volume](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-volume)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume">![Static Badge](https://img.shields.io/badge/volume-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customvolumedefects">
<div id="customvolumedefects" class="example-block-even">
<h3>CustomVolumeDefects — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomVolumeDefects/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customvolumedefects" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom actual volume defects element from a tetrahedron defined by four vertices.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.VolumeDefects](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-volumedefects)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume-defects">![Static Badge](https://img.shields.io/badge/volume--defects-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customvolumedefects2d">
<div id="customvolumedefects2d" class="example-block-odd">
<h3>CustomVolumeDefects2d — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomVolumeDefects2d/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customvolumedefects2d" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom actual 2D volume defects element from parametric circular defect contours.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.VolumeDefects2d](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-volumedefects2d)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume-defects-2d">![Static Badge](https://img.shields.io/badge/volume--defects--2d-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customvolumeregion">
<div id="customvolumeregion" class="example-block-even">
<h3>CustomVolumeRegion — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomVolumeRegion/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customvolumeregion" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom actual volume region element from a user-defined region of interest within a linked volume.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.VolumeRegion](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-volumeregion)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume-region">![Static Badge](https://img.shields.io/badge/volume--region-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customvolumesection">
<div id="customvolumesection" class="example-block-odd">
<h3>CustomVolumeSection — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomVolumeSection/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customvolumesection" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom actual volume section element from a grayscale image and a placement transformation.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.VolumeSection](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-volumesection)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume-section">![Static Badge](https://img.shields.io/badge/volume--section-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>

<section id="customvolumesegmentation">
<div id="customvolumesegmentation" class="example-block-even">
<h3>CustomVolumeSegmentation — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/custom_elements/CustomVolumeSegmentation/doc/Documentation.md">view</a> 
<a class="headerlink" href="#customvolumesegmentation" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a custom actual volume segmentation element that classifies voxels of a linked volume into three material segments using two grayscale thresholds.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/custom_elements/custom_nominals_actuals.html), [API - actuals.VolumeSegmentation](https://zeiss.github.io/zeiss-inspect-app-api/2027/python_api/python_api.html#gom-api-extensions-actuals-volumesegmentation)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume-segmentation">![Static Badge](https://img.shields.io/badge/volume--segmentation-blue)</a> <a href="#custom-element">![Static Badge](https://img.shields.io/badge/custom--element-blue)</a> 

</div>

</section>


## data_interfaces &mdash; How to access data of ZEISS INSPECT elements

<hr class="small-margin">
<section id="checkresultsdataarray">
<div id="checkresultsdataarray" class="example-block-odd">
<h3>CheckResultsDataArray — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/data_interfaces/CheckResultsDataArray/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/check-results-data-array">download</a>
<a class="headerlink" href="#checkresultsdataarray" title="Link to this heading"></a></h3>


:Description:
    This example demonstrates two ways of accessing result data from checks using the element properties and data interfaces.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/python_api_introduction/python_api_introduction.html#access-element-properties)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#element-properties">![Static Badge](https://img.shields.io/badge/element--properties-blue)</a> <a href="#element-data">![Static Badge](https://img.shields.io/badge/element--data-blue)</a> 

</div>

</section>

<section id="referencepointsandmeshdata">
<div id="referencepointsandmeshdata" class="example-block-even">
<h3>ReferencePointsAndMeshData — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/data_interfaces/ReferencePointsAndMeshData/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/reference-points-and-mesh-data">download</a>
<a class="headerlink" href="#referencepointsandmeshdata" title="Link to this heading"></a></h3>


:Description:
    This example demonstrates how to access the reference points in a measurement and the mesh from Python.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/python_api_introduction/python_api_introduction.html#element-data-interfaces)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#reference-points">![Static Badge](https://img.shields.io/badge/reference--points-blue)</a> <a href="#mesh">![Static Badge](https://img.shields.io/badge/mesh-blue)</a> <a href="#measurement">![Static Badge](https://img.shields.io/badge/measurement-blue)</a> 

</div>

</section>

<section id="volumesectionimagedata">
<div id="volumesectionimagedata" class="example-block-odd">
<h3>VolumeSectionImageData — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/data_interfaces/VolumeSectionImageData/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/volume-section-image-data">download</a>
<a class="headerlink" href="#volumesectionimagedata" title="Link to this heading"></a></h3>


:Description:
    This example demonstrates how to access the image data of a volume section.

:Example Projects:
    [volume_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/python_api_introduction/python_api_introduction.html#element-data-interfaces)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#element-data">![Static Badge](https://img.shields.io/badge/element--data-blue)</a> 

</div>

</section>


## dialog_widgets &mdash; How to use custom dialogs and handle user input events

<hr class="small-margin">
<section id="dropdownwidget">
<div id="dropdownwidget" class="example-block-odd">
<h3>DropdownWidget — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/dialog_widgets/DropdownWidget/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/dropdown-widget">download</a>
<a class="headerlink" href="#dropdownwidget" title="Link to this heading"></a></h3>


:Description:
    This basic example shows how to use the dropdown widget and how to define items at script runtime.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/python_api_introduction/user_defined_dialogs.html#selection-list-widget)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#dialog">![Static Badge](https://img.shields.io/badge/dialog-blue)</a> <a href="#selection-list-widget">![Static Badge](https://img.shields.io/badge/selection--list--widget-blue)</a> 

</div>

</section>

<section id="explorerselectedelementsindialog">
<div id="explorerselectedelementsindialog" class="example-block-even">
<h3>ExplorerSelectedElementsInDialog — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/dialog_widgets/ExplorerSelectedElementsInDialog/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/explorer-selected-elements-in-dialog">download</a>
<a class="headerlink" href="#explorerselectedelementsindialog" title="Link to this heading"></a></h3>


:Description:
    This example shows how to get a list of elements selected in the element explorer and use it in a script dialog. 

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/python_api_introduction/user_defined_dialogs.html#selection-element-widget)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#dialog">![Static Badge](https://img.shields.io/badge/dialog-blue)</a> <a href="#selection-element-widget">![Static Badge](https://img.shields.io/badge/selection--element--widget-blue)</a> 

</div>

</section>

<section id="unitdialogeventhandler">
<div id="unitdialogeventhandler" class="example-block-odd">
<h3>UnitDialogEventHandler — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/dialog_widgets/UnitDialogEventHandler/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/unit-dialog-event-handler">download</a>
<a class="headerlink" href="#unitdialogeventhandler" title="Link to this heading"></a></h3>


:Description:
    This basic example demonstrates how to use an event handler on a script dialog to set the unit to multiple widgets.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/python_api_introduction/user_defined_dialogs.html#unit-widget)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#dialog">![Static Badge](https://img.shields.io/badge/dialog-blue)</a> <a href="#unit-widget">![Static Badge](https://img.shields.io/badge/unit--widget-blue)</a> 

</div>

</section>

<section id="widgetvisibility">
<div id="widgetvisibility" class="example-block-even">
<h3>WidgetVisibility — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/dialog_widgets/WidgetVisibility/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/widget-visibility">download</a>
<a class="headerlink" href="#widgetvisibility" title="Link to this heading"></a></h3>


:Description:
    This example shows how to use a dialog event handler to turn on/off widget visibilities.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/python_api_introduction/user_defined_dialogs.html)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#dialog">![Static Badge](https://img.shields.io/badge/dialog-blue)</a> <a href="#widget-properties">![Static Badge](https://img.shields.io/badge/widget--properties-blue)</a> 

</div>

</section>


## misc &mdash; Miscellaneous

<hr class="small-margin">
<section id="csvexample">
<div id="csvexample" class="example-block-odd">
<h3>CSVExample — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/CSVExample/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/csv-example">download</a>
<a class="headerlink" href="#csvexample" title="Link to this heading"></a></h3>


:Description:
    This example demonstrates how to read and write CSV files (comma separated values) from an App.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#import">![Static Badge](https://img.shields.io/badge/import-blue)</a> <a href="#export">![Static Badge](https://img.shields.io/badge/export-blue)</a> <a href="#project-keywords">![Static Badge](https://img.shields.io/badge/project--keywords-blue)</a> 

</div>

</section>

<section id="dialogreopenexample">
<div id="dialogreopenexample" class="example-block-even">
<h3>DialogReopenExample — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/DialogReopenExample/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/dialog-reopen-example">download</a>
<a class="headerlink" href="#dialogreopenexample" title="Link to this heading"></a></h3>


:Description:
    This examples demonstrates, how a dialog can be closed from its own handler, just to be opened again.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/python_api_introduction/user_defined_dialogs.html#executing-dialogs)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#dialog">![Static Badge](https://img.shields.io/badge/dialog-blue)</a> 

</div>

</section>

<section id="displayimage">
<div id="displayimage" class="example-block-odd">
<h3>DisplayImage — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/DisplayImage/doc/Documentation.md">view</a> 
<a class="headerlink" href="#displayimage" title="Link to this heading"></a></h3>


:Description:
    Display measurement as a single image

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#image-widget">![Static Badge](https://img.shields.io/badge/image--widget-blue)</a> <a href="#measurement">![Static Badge](https://img.shields.io/badge/measurement-blue)</a> 

</div>

</section>

<section id="excelexample">
<div id="excelexample" class="example-block-even">
<h3>ExcelExample — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/ExcelExample/doc/Documentation.md">view</a> 
<a class="headerlink" href="#excelexample" title="Link to this heading"></a></h3>


:Description:
    Example for reading and writing Excel files from an App

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#import">![Static Badge](https://img.shields.io/badge/import-blue)</a> <a href="#export">![Static Badge](https://img.shields.io/badge/export-blue)</a> <a href="#project-keywords">![Static Badge](https://img.shields.io/badge/project--keywords-blue)</a> 

</div>

</section>

<section id="fileselectionandfiltering">
<div id="fileselectionandfiltering" class="example-block-odd">
<h3>FileSelectionAndFiltering — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/FileSelectionAndFiltering/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/file-selection-and-filtering">download</a>
<a class="headerlink" href="#fileselectionandfiltering" title="Link to this heading"></a></h3>


:Description:
    File Selection and Filtering Examples

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#file">![Static Badge](https://img.shields.io/badge/file-blue)</a> <a href="#directory">![Static Badge](https://img.shields.io/badge/directory-blue)</a> <a href="#folder">![Static Badge](https://img.shields.io/badge/folder-blue)</a> <a href="#path">![Static Badge](https://img.shields.io/badge/path-blue)</a> 

</div>

</section>

<section id="ipcwebsocketbasics">
<div id="ipcwebsocketbasics" class="example-block-even">
<h3>IPCWebsocketBasics — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/IPCWebsocketBasics/doc/Documentation.md">view</a> 
<a class="headerlink" href="#ipcwebsocketbasics" title="Link to this heading"></a></h3>


:Description:
    Basic example for triggering command execution in ZEISS INSPECT from command line via WebSocket protocol

:Required Software:
    ZEISS INSPECT 2027


</div>

</section>

<section id="ipcwebsocketexample">
<div id="ipcwebsocketexample" class="example-block-odd">
<h3>IPCWebsocketExample — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/IPCWebsocketExample/doc/Documentation.md">view</a> 
<a class="headerlink" href="#ipcwebsocketexample" title="Link to this heading"></a></h3>


:Description:
    Example for triggering command execution via WebSocket protocol

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#import">![Static Badge](https://img.shields.io/badge/import-blue)</a> 

</div>

</section>

<section id="getscript">
<div id="getscript" class="example-block-even">
<h3>GetScript — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/My App/doc/Documentation.md">view</a> 
<a class="headerlink" href="#getscript" title="Link to this heading"></a></h3>


:Description:
    Get path and filename of a script

:Required Software:
    ZEISS INSPECT 2026 Service Pack 3


</div>

</section>

<section id="pyside6setup">
<div id="pyside6setup" class="example-block-odd">
<h3>PySide6Setup — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/My App_1/doc/Documentation.md">view</a> 
<a class="headerlink" href="#pyside6setup" title="Link to this heading"></a></h3>


:Description:
    

:Required Software:
    ZEISS INSPECT 2027


</div>

</section>

<section id="pointpixeltransformations">
<div id="pointpixeltransformations" class="example-block-even">
<h3>PointPixelTransformations — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/PointPixelTransformations/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/point-pixel-transformations">download</a>
<a class="headerlink" href="#pointpixeltransformations" title="Link to this heading"></a></h3>


:Description:
    This example demonstrates how to find the 2D pixel coordinates of a 3D point coordinate and vice versa.

:Example Projects:
    [zeiss_part_test_measurement](#example-projects)

:References:
    [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/python_api.html#gom-api-imaging)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#measurement">![Static Badge](https://img.shields.io/badge/measurement-blue)</a> <a href="#reference-points">![Static Badge](https://img.shields.io/badge/reference--points-blue)</a> 

</div>

</section>

<section id="progressbar">
<div id="progressbar" class="example-block-odd">
<h3>ProgressBar — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/ProgressBar/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/progress-bar">download</a>
<a class="headerlink" href="#progressbar" title="Link to this heading"></a></h3>


:Description:
    This example shows how to display a progress bar at the bottom of the ZEISS INSPECT main window

:Required Software:
    ZEISS INSPECT 2025


</div>

</section>

<section id="pyside6setup">
<div id="pyside6setup" class="example-block-even">
<h3>PySide6Setup — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/PySide6Setup/doc/Documentation.md">view</a> 
<a class="headerlink" href="#pyside6setup" title="Link to this heading"></a></h3>


:Description:
    Example demonstrating how to run a PySide6 GUI using wheels from the ZEISS INSPECT wheel cache

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#PySide6">![Static Badge](https://img.shields.io/badge/PySide6-blue)</a> <a href="#Qt">![Static Badge](https://img.shields.io/badge/Qt-blue)</a> <a href="#GUI">![Static Badge](https://img.shields.io/badge/GUI-blue)</a> 

</div>

</section>

<section id="pytesttemplate">
<div id="pytesttemplate" class="example-block-odd">
<h3>PytestTemplate — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/PytestTemplate/doc/Documentation.md">view</a> 
<a class="headerlink" href="#pytesttemplate" title="Link to this heading"></a></h3>


:Description:
    App template for running integration tests and unit tests with coverage using pytest

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2027/howtos/testing_apps/testing_apps.html)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#testing">![Static Badge](https://img.shields.io/badge/testing-blue)</a> 

</div>

</section>

<section id="pywin32example">
<div id="pywin32example" class="example-block-even">
<h3>Pywin32Example — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/Pywin32Example/doc/Documentation.md">view</a> 
<a class="headerlink" href="#pywin32example" title="Link to this heading"></a></h3>


:Description:
    Example demonstrating how to use the pywin32 package in a ZEISS INSPECT App

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#pywin32">![Static Badge](https://img.shields.io/badge/pywin32-blue)</a> <a href="#windows">![Static Badge](https://img.shields.io/badge/windows-blue)</a> <a href="#python">![Static Badge](https://img.shields.io/badge/python-blue)</a> 

</div>

</section>

<section id="sqlexample">
<div id="sqlexample" class="example-block-odd">
<h3>SQLExample — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/SQLExample/doc/Documentation.md">view</a> 
<a class="headerlink" href="#sqlexample" title="Link to this heading"></a></h3>


:Description:
    Example for SQL Database Access

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#sql-database">![Static Badge](https://img.shields.io/badge/sql--database-blue)</a> <a href="#project-keywords">![Static Badge](https://img.shields.io/badge/project--keywords-blue)</a> 

</div>

</section>

<section id="serviceexample">
<div id="serviceexample" class="example-block-even">
<h3>ServiceExample — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/ServiceExample/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/service-example">download</a>
<a class="headerlink" href="#serviceexample" title="Link to this heading"></a></h3>


:Description:
    Service API Example

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/using_services/using_services.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/python_api.html#gom-api-services)

:Required Software:
    ZEISS INSPECT 2025

:Tags:
    <a href="#service">![Static Badge](https://img.shields.io/badge/service-blue)</a> 

</div>

</section>

<section id="settingsapi">
<div id="settingsapi" class="example-block-odd">
<h3>SettingsAPI — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/SettingsAPI/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/settings-api">download</a>
<a class="headerlink" href="#settingsapi" title="Link to this heading"></a></h3>


:Description:
    Example App demonstrating usage of the settings API

:References:
    [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/python_api.html#gom-api-settings)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#settings">![Static Badge](https://img.shields.io/badge/settings-blue)</a> 

</div>

</section>

<section id="textdetection">
<div id="textdetection" class="example-block-even">
<h3>TextDetection — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/TextDetection/doc/Documentation.md">view</a> 
<a class="headerlink" href="#textdetection" title="Link to this heading"></a></h3>


:Description:
    Text detection example

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#measurement">![Static Badge](https://img.shields.io/badge/measurement-blue)</a> <a href="#image-widget">![Static Badge](https://img.shields.io/badge/image--widget-blue)</a> 

</div>

</section>

<section id="workflowassistants">
<div id="workflowassistants" class="example-block-odd">
<h3>WorkflowAssistants — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/WorkflowAssistants/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/workflow-assistants">download</a>
<a class="headerlink" href="#workflowassistants" title="Link to this heading"></a></h3>


:Description:
    Examples for Workflow Assistants

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/workflow_assistant/workflow_assistant.html)

:Required Software:
    ZEISS INSPECT 2025

:Tags:
    <a href="#workflow-assistant">![Static Badge](https://img.shields.io/badge/workflow--assistant-blue)</a> <a href="#workspace">![Static Badge](https://img.shields.io/badge/workspace-blue)</a> 

</div>

</section>

<section id="workspace">
<div id="workspace" class="example-block-even">
<h3>Workspace — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/misc/Workspace/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/workspace">download</a>
<a class="headerlink" href="#workspace" title="Link to this heading"></a></h3>


:Description:
    Template for custom workspaces

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/adding_workspaces_to_apps/adding_workspaces_to_apps.html)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#api">![Static Badge](https://img.shields.io/badge/api-blue)</a> <a href="#workspace">![Static Badge](https://img.shields.io/badge/workspace-blue)</a> 

</div>

</section>


## projects &mdash; ZEISS INSPECT projects

<hr class="small-margin">
<section id="exampleprojects">
<div id="exampleprojects" class="example-block-odd">
<h3>ExampleProjects — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/projects/ExampleProjects/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/example-projects">download</a>
<a class="headerlink" href="#exampleprojects" title="Link to this heading"></a></h3>


:Description:
    ZEISS INSPECT Example Projects

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#project">![Static Badge](https://img.shields.io/badge/project-blue)</a> 

</div>

</section>


## script_icons &mdash; How to set icons for scripts or buttons

<hr class="small-margin">
<section id="scripticon">
<div id="scripticon" class="example-block-odd">
<h3>ScriptIcon — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/script_icons/ScriptIcon/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/script-icon">download</a>
<a class="headerlink" href="#scripticon" title="Link to this heading"></a></h3>


:Description:
    This example shows how an icon can be set to a script, whereas the icon itself resides in the App as a resource.

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#menu">![Static Badge](https://img.shields.io/badge/menu-blue)</a> 

</div>

</section>


## script_resources &mdash; How to access binary data of your App (resources)

<hr class="small-margin">
<section id="resourceaccess">
<div id="resourceaccess" class="example-block-odd">
<h3>ResourceAccess — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/script_resources/ResourceAccess/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/resource-access">download</a>
<a class="headerlink" href="#resourceaccess" title="Link to this heading"></a></h3>


:Description:
    Accessing an image as an App based resources

:References:
    [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/resource_api.html)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#resources">![Static Badge](https://img.shields.io/badge/resources-blue)</a> <a href="#image-widget">![Static Badge](https://img.shields.io/badge/image--widget-blue)</a> 

</div>

</section>

<section id="scriptresources">
<div id="scriptresources" class="example-block-even">
<h3>ScriptResources — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/script_resources/ScriptResources/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/script-resources">download</a>
<a class="headerlink" href="#scriptresources" title="Link to this heading"></a></h3>


:Description:
    A simple example showing the usage of script resources.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/python_api_introduction/using_script_resources.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/resource_api.html)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#resources">![Static Badge](https://img.shields.io/badge/resources-blue)</a> 

</div>

</section>


## scripted_actuals &mdash; Building custom actual elements (deprecated)

<hr class="small-margin">
<section id="scriptedactualcircle">
<div id="scriptedactualcircle" class="example-block-odd">
<h3>ScriptedActualCircle — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualCircle/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-circle">download</a>
<a class="headerlink" href="#scriptedactualcircle" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'circle' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/scripted_elements_api.html#circle)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#circle">![Static Badge](https://img.shields.io/badge/circle-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualcone">
<div id="scriptedactualcone" class="example-block-even">
<h3>ScriptedActualCone — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualCone/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-cone">download</a>
<a class="headerlink" href="#scriptedactualcone" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'cone' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/scripted_elements_api.html#cone)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#cone">![Static Badge](https://img.shields.io/badge/cone-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualcurve">
<div id="scriptedactualcurve" class="example-block-odd">
<h3>ScriptedActualCurve — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualCurve/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-curve">download</a>
<a class="headerlink" href="#scriptedactualcurve" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'curve' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#curve)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#curve">![Static Badge](https://img.shields.io/badge/curve-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualcylinder">
<div id="scriptedactualcylinder" class="example-block-even">
<h3>ScriptedActualCylinder — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualCylinder/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-cylinder">download</a>
<a class="headerlink" href="#scriptedactualcylinder" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'cylinder' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/scripted_elements_api.html#cylinder)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#cylinder">![Static Badge](https://img.shields.io/badge/cylinder-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualdistance">
<div id="scriptedactualdistance" class="example-block-odd">
<h3>ScriptedActualDistance — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualDistance/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-distance">download</a>
<a class="headerlink" href="#scriptedactualdistance" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'distance' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/scripted_elements_api.html#distance)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#distance">![Static Badge](https://img.shields.io/badge/distance-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualpoint">
<div id="scriptedactualpoint" class="example-block-even">
<h3>ScriptedActualPoint — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualPoint/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-point">download</a>
<a class="headerlink" href="#scriptedactualpoint" title="Link to this heading"></a></h3>


:Description:
    These are two examples for scripted actual points, which serve as an introduction to the concept of scripted actual elements.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#point)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#point">![Static Badge](https://img.shields.io/badge/point-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualpointcloud">
<div id="scriptedactualpointcloud" class="example-block-odd">
<h3>ScriptedActualPointCloud — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualPointCloud/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-point-cloud">download</a>
<a class="headerlink" href="#scriptedactualpointcloud" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'point cloud' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#point-cloud)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#point-cloud">![Static Badge](https://img.shields.io/badge/point--cloud-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualsection">
<div id="scriptedactualsection" class="example-block-even">
<h3>ScriptedActualSection — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualSection/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-section">download</a>
<a class="headerlink" href="#scriptedactualsection" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'section' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#section)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#section">![Static Badge](https://img.shields.io/badge/section-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualsurface">
<div id="scriptedactualsurface" class="example-block-odd">
<h3>ScriptedActualSurface — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualSurface/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-surface">download</a>
<a class="headerlink" href="#scriptedactualsurface" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'surface' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#surface)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#surface">![Static Badge](https://img.shields.io/badge/surface-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualsurfacecurve">
<div id="scriptedactualsurfacecurve" class="example-block-even">
<h3>ScriptedActualSurfaceCurve — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualSurfaceCurve/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-surface-curve">download</a>
<a class="headerlink" href="#scriptedactualsurfacecurve" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'surface curve' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#surface-curve)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#surface-curve">![Static Badge](https://img.shields.io/badge/surface--curve-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualvolume">
<div id="scriptedactualvolume" class="example-block-odd">
<h3>ScriptedActualVolume — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualVolume/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-volume">download</a>
<a class="headerlink" href="#scriptedactualvolume" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'volume' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#volume)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume">![Static Badge](https://img.shields.io/badge/volume-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualvolumedefects">
<div id="scriptedactualvolumedefects" class="example-block-even">
<h3>ScriptedActualVolumeDefects — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualVolumeDefects/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-volume-defects">download</a>
<a class="headerlink" href="#scriptedactualvolumedefects" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'volume defects' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#volume-defects)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume-defects">![Static Badge](https://img.shields.io/badge/volume--defects-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualvolumeregion">
<div id="scriptedactualvolumeregion" class="example-block-odd">
<h3>ScriptedActualVolumeRegion — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualVolumeRegion/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-volume-region">download</a>
<a class="headerlink" href="#scriptedactualvolumeregion" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'volume region' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#volume-region)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume-region">![Static Badge](https://img.shields.io/badge/volume--region-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedactualvolumesection">
<div id="scriptedactualvolumesection" class="example-block-even">
<h3>ScriptedActualVolumeSection — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedActualVolumeSection/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-actual-volume-section">download</a>
<a class="headerlink" href="#scriptedactualvolumesection" title="Link to this heading"></a></h3>


:Description:
    This is an example for a scripted actual 'volume section' element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#volume-section)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#xray">![Static Badge](https://img.shields.io/badge/xray-blue)</a> <a href="#volume-section">![Static Badge](https://img.shields.io/badge/volume--section-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>

<section id="scriptedelementprogress">
<div id="scriptedelementprogress" class="example-block-odd">
<h3>ScriptedElementProgress — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/ScriptedElementProgress/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-element-progress">download</a>
<a class="headerlink" href="#scriptedelementprogress" title="Link to this heading"></a></h3>


:Description:
    This examples demonstrates how to show progress information to the user while calculating a scripted element.

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/scripted_elements/scripted_actuals.html)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#computation-progress">![Static Badge](https://img.shields.io/badge/computation--progress-blue)</a> 

</div>

</section>

<section id="trimeshdeformmesh">
<div id="trimeshdeformmesh" class="example-block-even">
<h3>TrimeshDeformMesh — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_actuals/TrimeshDeformMesh/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/trimesh-deform-mesh">download</a>
<a class="headerlink" href="#trimeshdeformmesh" title="Link to this heading"></a></h3>


:Description:
    This example demonstrates how to generate a custom surface element using a scripted element. The example script accesses mesh information from an existing mesh in the project and adds a random deformation to each point.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_actuals.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#surface)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#mesh">![Static Badge](https://img.shields.io/badge/mesh-blue)</a> <a href="#surface">![Static Badge](https://img.shields.io/badge/surface-blue)</a> <a href="#scripted-actual">![Static Badge](https://img.shields.io/badge/scripted--actual-blue)</a> 

</div>

</section>


## scripted_checks &mdash; Building custom checks (deprecated)

<hr class="small-margin">
<section id="scriptedcurvecheck">
<div id="scriptedcurvecheck" class="example-block-odd">
<h3>ScriptedCurveCheck — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_checks/ScriptedCurveCheck/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-curve-check">download</a>
<a class="headerlink" href="#scriptedcurvecheck" title="Link to this heading"></a></h3>


:Description:
    This example demonstrates how to create a scalar curve check by a script. Also, the usage of custom coordinate systems in scripted checks is shown.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_checks.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#scalar-curve)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#scripted-check">![Static Badge](https://img.shields.io/badge/scripted--check-blue)</a> <a href="#curve">![Static Badge](https://img.shields.io/badge/curve-blue)</a> 

</div>

</section>

<section id="scriptedscalarcheck">
<div id="scriptedscalarcheck" class="example-block-even">
<h3>ScriptedScalarCheck — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_checks/ScriptedScalarCheck/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-scalar-check">download</a>
<a class="headerlink" href="#scriptedscalarcheck" title="Link to this heading"></a></h3>


:Description:
    This example shows how to create a scalar check by script. A scalar check is the most basic check, as it assigns a scalar value to an element. Nearly all elements you can find in the software can be checked like this.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/scripted_elements/scripted_checks.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2025/python_api/scripted_elements_api.html#scalar)

:Required Software:
    ZEISS INSPECT 2023

:Tags:
    <a href="#scripted-check">![Static Badge](https://img.shields.io/badge/scripted--check-blue)</a> <a href="#scalar">![Static Badge](https://img.shields.io/badge/scalar-blue)</a> 

</div>

</section>

<section id="scriptedsurfacecheck">
<div id="scriptedsurfacecheck" class="example-block-odd">
<h3>ScriptedSurfaceCheck — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_checks/ScriptedSurfaceCheck/doc/Documentation.md">view</a>  / <a class="reference external" href="https://software-store.zeiss.com/products/apps/scripted-surface-check">download</a>
<a class="headerlink" href="#scriptedsurfacecheck" title="Link to this heading"></a></h3>


:Description:
    This example demonstrates how to create a scalar surface check by a script. Also, the usage of custom coordinate systems and element preview in scripted checks is shown.

:Example Projects:
    [zeiss_part_test_project](#example-projects)

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2026/howtos/scripted_elements/scripted_checks.html), [API](https://zeiss.github.io/zeiss-inspect-app-api/2026/python_api/scripted_elements_api.html#scalar-surface)

:Required Software:
    ZEISS INSPECT 2027

:Tags:
    <a href="#scripted-check">![Static Badge](https://img.shields.io/badge/scripted--check-blue)</a> <a href="#surface">![Static Badge](https://img.shields.io/badge/surface-blue)</a> 

</div>

</section>


## scripted_diagrams &mdash; Creating custom diagrams (deprecated)

<hr class="small-margin">
<section id="osmmapdiagram">
<div id="osmmapdiagram" class="example-block-odd">
<h3>OSMMapDiagram — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_diagrams/OSMMapDiagram/doc/Documentation.md">view</a> 
<a class="headerlink" href="#osmmapdiagram" title="Link to this heading"></a></h3>


:Description:
    Display geolocation using a scripted diagram

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/using_scripted_diagrams/using_scripted_diagrams.html)

:Required Software:
    ZEISS INSPECT 2025

:Tags:
    <a href="#settings">![Static Badge](https://img.shields.io/badge/settings-blue)</a> <a href="#scripted-diagrams">![Static Badge](https://img.shields.io/badge/scripted--diagrams-blue)</a> 

</div>

</section>

<section id="scripteddiagrambasics">
<div id="scripteddiagrambasics" class="example-block-even">
<h3>ScriptedDiagramBasics — <a class="reference external" href="https://github.com/ZEISS/zeiss-inspect-app-examples/blob/main/AppExamples/scripted_diagrams/ScriptedDiagramBasics/doc/Documentation.md">view</a> 
<a class="headerlink" href="#scripteddiagrambasics" title="Link to this heading"></a></h3>


:Description:
    Scripted diagram basics

:References:
    [HowTo](https://zeiss.github.io/zeiss-inspect-app-api/2025/howtos/using_scripted_diagrams/using_scripted_diagrams.html)

:Required Software:
    ZEISS INSPECT 2025

:Tags:
    <a href="#settings">![Static Badge](https://img.shields.io/badge/settings-blue)</a> <a href="#scripted-diagrams">![Static Badge](https://img.shields.io/badge/scripted--diagrams-blue)</a> 

</div>

</section>


## Example projects

| Project name | Description |
| ------------ | ----------- |
| zeiss_part_test_project | Simple optically measured part with a CAD, mesh and some basic inspections |
| zeiss_part_test_measurement | Optical measurement series and preliminary mesh of ZEISS part |
| volume_test_project | A small test volume for CT related inspections |

[Download Example Projects App](https://software-store.zeiss.com/products/apps/example-projects)

## Tag Index

<a name="GUI"></a>![Static Badge](https://img.shields.io/badge/GUI-blue)

* <a href="#pyside6setup">PySide6Setup</a>


<a name="PySide6"></a>![Static Badge](https://img.shields.io/badge/PySide6-blue)

* <a href="#pyside6setup">PySide6Setup</a>


<a name="Qt"></a>![Static Badge](https://img.shields.io/badge/Qt-blue)

* <a href="#pyside6setup">PySide6Setup</a>


<a name="api"></a>![Static Badge](https://img.shields.io/badge/api-blue)

* <a href="#workspace">Workspace</a>


<a name="cartopy"></a>![Static Badge](https://img.shields.io/badge/cartopy-blue)

* <a href="#osmmapcustomdiagram">OSMMapCustomDiagram</a>


<a name="circle"></a>![Static Badge](https://img.shields.io/badge/circle-blue)

* <a href="#customcircle">CustomCircle</a>
* <a href="#scriptedactualcircle">ScriptedActualCircle</a>


<a name="computation-progress"></a>![Static Badge](https://img.shields.io/badge/computation--progress-blue)

* <a href="#scriptedelementprogress">ScriptedElementProgress</a>


<a name="cone"></a>![Static Badge](https://img.shields.io/badge/cone-blue)

* <a href="#customcone">CustomCone</a>
* <a href="#scriptedactualcone">ScriptedActualCone</a>


<a name="curve"></a>![Static Badge](https://img.shields.io/badge/curve-blue)

* <a href="#customcurve">CustomCurve</a>
* <a href="#scriptedactualcurve">ScriptedActualCurve</a>
* <a href="#scriptedcurvecheck">ScriptedCurveCheck</a>


<a name="curve-check"></a>![Static Badge](https://img.shields.io/badge/curve--check-blue)

* <a href="#customcurveinspection">CustomCurveInspection</a>


<a name="custom-diagrams"></a>![Static Badge](https://img.shields.io/badge/custom--diagrams-blue)

* <a href="#customdiagramexamples">CustomDiagramExamples</a>
* <a href="#osmmapcustomdiagram">OSMMapCustomDiagram</a>


<a name="custom-element"></a>![Static Badge](https://img.shields.io/badge/custom--element-blue)

* <a href="#customcircle">CustomCircle</a>
* <a href="#customcone">CustomCone</a>
* <a href="#customcurve">CustomCurve</a>
* <a href="#customcurveinspection">CustomCurveInspection</a>
* <a href="#customcylinder">CustomCylinder</a>
* <a href="#customdistance">CustomDistance</a>
* <a href="#customplane">CustomPlane</a>
* <a href="#custompoint">CustomPoint</a>
* <a href="#custompointcloud">CustomPointCloud</a>
* <a href="#customprobemeasuredcurve">CustomProbeMeasuredCurve</a>
* <a href="#customscalarinspection">CustomScalarInspection</a>
* <a href="#customsection">CustomSection</a>
* <a href="#customsequence">CustomSequence</a>
* <a href="#customsurface">CustomSurface</a>
* <a href="#customsurfacecurve">CustomSurfaceCurve</a>
* <a href="#customsurfacedeformmesh">CustomSurfaceDeformMesh</a>
* <a href="#customsurfaceinspection">CustomSurfaceInspection</a>
* <a href="#customvalueelement">CustomValueElement</a>
* <a href="#customvolume">CustomVolume</a>
* <a href="#customvolumedefects">CustomVolumeDefects</a>
* <a href="#customvolumedefects2d">CustomVolumeDefects2d</a>
* <a href="#customvolumeregion">CustomVolumeRegion</a>
* <a href="#customvolumesection">CustomVolumeSection</a>
* <a href="#customvolumesegmentation">CustomVolumeSegmentation</a>


<a name="custom-elements"></a>![Static Badge](https://img.shields.io/badge/custom--elements-blue)

* <a href="#customdiagramexamples">CustomDiagramExamples</a>
* <a href="#osmmapcustomdiagram">OSMMapCustomDiagram</a>


<a name="custom-sequence"></a>![Static Badge](https://img.shields.io/badge/custom--sequence-blue)

* <a href="#customsequence">CustomSequence</a>


<a name="cylinder"></a>![Static Badge](https://img.shields.io/badge/cylinder-blue)

* <a href="#customcylinder">CustomCylinder</a>
* <a href="#scriptedactualcylinder">ScriptedActualCylinder</a>


<a name="datum-plane"></a>![Static Badge](https://img.shields.io/badge/datum--plane-blue)

* <a href="#customsequence">CustomSequence</a>


<a name="dialog"></a>![Static Badge](https://img.shields.io/badge/dialog-blue)

* <a href="#dialogreopenexample">DialogReopenExample</a>
* <a href="#dropdownwidget">DropdownWidget</a>
* <a href="#explorerselectedelementsindialog">ExplorerSelectedElementsInDialog</a>
* <a href="#unitdialogeventhandler">UnitDialogEventHandler</a>
* <a href="#widgetvisibility">WidgetVisibility</a>


<a name="directory"></a>![Static Badge](https://img.shields.io/badge/directory-blue)

* <a href="#fileselectionandfiltering">FileSelectionAndFiltering</a>


<a name="distance"></a>![Static Badge](https://img.shields.io/badge/distance-blue)

* <a href="#customdistance">CustomDistance</a>
* <a href="#scriptedactualdistance">ScriptedActualDistance</a>


<a name="element-data"></a>![Static Badge](https://img.shields.io/badge/element--data-blue)

* <a href="#checkresultsdataarray">CheckResultsDataArray</a>
* <a href="#volumesectionimagedata">VolumeSectionImageData</a>


<a name="element-properties"></a>![Static Badge](https://img.shields.io/badge/element--properties-blue)

* <a href="#checkresultsdataarray">CheckResultsDataArray</a>


<a name="export"></a>![Static Badge](https://img.shields.io/badge/export-blue)

* <a href="#csvexample">CSVExample</a>
* <a href="#excelexample">ExcelExample</a>


<a name="file"></a>![Static Badge](https://img.shields.io/badge/file-blue)

* <a href="#fileselectionandfiltering">FileSelectionAndFiltering</a>


<a name="folder"></a>![Static Badge](https://img.shields.io/badge/folder-blue)

* <a href="#fileselectionandfiltering">FileSelectionAndFiltering</a>


<a name="image-widget"></a>![Static Badge](https://img.shields.io/badge/image--widget-blue)

* <a href="#displayimage">DisplayImage</a>
* <a href="#resourceaccess">ResourceAccess</a>
* <a href="#textdetection">TextDetection</a>


<a name="import"></a>![Static Badge](https://img.shields.io/badge/import-blue)

* <a href="#csvexample">CSVExample</a>
* <a href="#excelexample">ExcelExample</a>
* <a href="#ipcwebsocketexample">IPCWebsocketExample</a>


<a name="inspection"></a>![Static Badge](https://img.shields.io/badge/inspection-blue)

* <a href="#customcurveinspection">CustomCurveInspection</a>
* <a href="#customscalarinspection">CustomScalarInspection</a>
* <a href="#customsurfaceinspection">CustomSurfaceInspection</a>


<a name="matplotlib"></a>![Static Badge](https://img.shields.io/badge/matplotlib-blue)

* <a href="#customdiagramexamples">CustomDiagramExamples</a>


<a name="measurement"></a>![Static Badge](https://img.shields.io/badge/measurement-blue)

* <a href="#displayimage">DisplayImage</a>
* <a href="#pointpixeltransformations">PointPixelTransformations</a>
* <a href="#referencepointsandmeshdata">ReferencePointsAndMeshData</a>
* <a href="#textdetection">TextDetection</a>


<a name="menu"></a>![Static Badge](https://img.shields.io/badge/menu-blue)

* <a href="#scripticon">ScriptIcon</a>


<a name="mesh"></a>![Static Badge](https://img.shields.io/badge/mesh-blue)

* <a href="#customsurfacedeformmesh">CustomSurfaceDeformMesh</a>
* <a href="#referencepointsandmeshdata">ReferencePointsAndMeshData</a>
* <a href="#trimeshdeformmesh">TrimeshDeformMesh</a>


<a name="openstreetmap"></a>![Static Badge](https://img.shields.io/badge/openstreetmap-blue)

* <a href="#osmmapcustomdiagram">OSMMapCustomDiagram</a>


<a name="overlay"></a>![Static Badge](https://img.shields.io/badge/overlay-blue)

* <a href="#customdiagramexamples">CustomDiagramExamples</a>


<a name="path"></a>![Static Badge](https://img.shields.io/badge/path-blue)

* <a href="#fileselectionandfiltering">FileSelectionAndFiltering</a>


<a name="plane"></a>![Static Badge](https://img.shields.io/badge/plane-blue)

* <a href="#customplane">CustomPlane</a>


<a name="point"></a>![Static Badge](https://img.shields.io/badge/point-blue)

* <a href="#custompoint">CustomPoint</a>
* <a href="#scriptedactualpoint">ScriptedActualPoint</a>


<a name="point-cloud"></a>![Static Badge](https://img.shields.io/badge/point--cloud-blue)

* <a href="#custompointcloud">CustomPointCloud</a>
* <a href="#scriptedactualpointcloud">ScriptedActualPointCloud</a>


<a name="probe-measured-curve"></a>![Static Badge](https://img.shields.io/badge/probe--measured--curve-blue)

* <a href="#customprobemeasuredcurve">CustomProbeMeasuredCurve</a>


<a name="project"></a>![Static Badge](https://img.shields.io/badge/project-blue)

* <a href="#exampleprojects">ExampleProjects</a>


<a name="project-keywords"></a>![Static Badge](https://img.shields.io/badge/project--keywords-blue)

* <a href="#csvexample">CSVExample</a>
* <a href="#excelexample">ExcelExample</a>
* <a href="#sqlexample">SQLExample</a>


<a name="python"></a>![Static Badge](https://img.shields.io/badge/python-blue)

* <a href="#pywin32example">Pywin32Example</a>


<a name="pywin32"></a>![Static Badge](https://img.shields.io/badge/pywin32-blue)

* <a href="#pywin32example">Pywin32Example</a>


<a name="reference-points"></a>![Static Badge](https://img.shields.io/badge/reference--points-blue)

* <a href="#customsequence">CustomSequence</a>
* <a href="#pointpixeltransformations">PointPixelTransformations</a>
* <a href="#referencepointsandmeshdata">ReferencePointsAndMeshData</a>


<a name="resources"></a>![Static Badge](https://img.shields.io/badge/resources-blue)

* <a href="#resourceaccess">ResourceAccess</a>
* <a href="#scriptresources">ScriptResources</a>


<a name="scalar"></a>![Static Badge](https://img.shields.io/badge/scalar-blue)

* <a href="#scriptedscalarcheck">ScriptedScalarCheck</a>


<a name="scalar-check"></a>![Static Badge](https://img.shields.io/badge/scalar--check-blue)

* <a href="#customscalarinspection">CustomScalarInspection</a>


<a name="scripted-actual"></a>![Static Badge](https://img.shields.io/badge/scripted--actual-blue)

* <a href="#scriptedactualcircle">ScriptedActualCircle</a>
* <a href="#scriptedactualcone">ScriptedActualCone</a>
* <a href="#scriptedactualcurve">ScriptedActualCurve</a>
* <a href="#scriptedactualcylinder">ScriptedActualCylinder</a>
* <a href="#scriptedactualdistance">ScriptedActualDistance</a>
* <a href="#scriptedactualpoint">ScriptedActualPoint</a>
* <a href="#scriptedactualpointcloud">ScriptedActualPointCloud</a>
* <a href="#scriptedactualsection">ScriptedActualSection</a>
* <a href="#scriptedactualsurface">ScriptedActualSurface</a>
* <a href="#scriptedactualsurfacecurve">ScriptedActualSurfaceCurve</a>
* <a href="#scriptedactualvolume">ScriptedActualVolume</a>
* <a href="#scriptedactualvolumedefects">ScriptedActualVolumeDefects</a>
* <a href="#scriptedactualvolumeregion">ScriptedActualVolumeRegion</a>
* <a href="#scriptedactualvolumesection">ScriptedActualVolumeSection</a>
* <a href="#trimeshdeformmesh">TrimeshDeformMesh</a>


<a name="scripted-check"></a>![Static Badge](https://img.shields.io/badge/scripted--check-blue)

* <a href="#scriptedcurvecheck">ScriptedCurveCheck</a>
* <a href="#scriptedscalarcheck">ScriptedScalarCheck</a>
* <a href="#scriptedsurfacecheck">ScriptedSurfaceCheck</a>


<a name="scripted-diagrams"></a>![Static Badge](https://img.shields.io/badge/scripted--diagrams-blue)

* <a href="#osmmapdiagram">OSMMapDiagram</a>
* <a href="#scripteddiagrambasics">ScriptedDiagramBasics</a>


<a name="section"></a>![Static Badge](https://img.shields.io/badge/section-blue)

* <a href="#customsection">CustomSection</a>
* <a href="#scriptedactualsection">ScriptedActualSection</a>


<a name="selection-element-widget"></a>![Static Badge](https://img.shields.io/badge/selection--element--widget-blue)

* <a href="#explorerselectedelementsindialog">ExplorerSelectedElementsInDialog</a>


<a name="selection-list-widget"></a>![Static Badge](https://img.shields.io/badge/selection--list--widget-blue)

* <a href="#dropdownwidget">DropdownWidget</a>


<a name="service"></a>![Static Badge](https://img.shields.io/badge/service-blue)

* <a href="#serviceexample">ServiceExample</a>


<a name="settings"></a>![Static Badge](https://img.shields.io/badge/settings-blue)

* <a href="#osmmapdiagram">OSMMapDiagram</a>
* <a href="#scripteddiagrambasics">ScriptedDiagramBasics</a>
* <a href="#settingsapi">SettingsAPI</a>


<a name="sql-database"></a>![Static Badge](https://img.shields.io/badge/sql--database-blue)

* <a href="#sqlexample">SQLExample</a>


<a name="surface"></a>![Static Badge](https://img.shields.io/badge/surface-blue)

* <a href="#customsurface">CustomSurface</a>
* <a href="#customsurfacedeformmesh">CustomSurfaceDeformMesh</a>
* <a href="#scriptedactualsurface">ScriptedActualSurface</a>
* <a href="#scriptedsurfacecheck">ScriptedSurfaceCheck</a>
* <a href="#trimeshdeformmesh">TrimeshDeformMesh</a>


<a name="surface-check"></a>![Static Badge](https://img.shields.io/badge/surface--check-blue)

* <a href="#customsurfaceinspection">CustomSurfaceInspection</a>


<a name="surface-curve"></a>![Static Badge](https://img.shields.io/badge/surface--curve-blue)

* <a href="#customsurfacecurve">CustomSurfaceCurve</a>
* <a href="#scriptedactualsurfacecurve">ScriptedActualSurfaceCurve</a>


<a name="testing"></a>![Static Badge](https://img.shields.io/badge/testing-blue)

* <a href="#pytesttemplate">PytestTemplate</a>


<a name="trimesh"></a>![Static Badge](https://img.shields.io/badge/trimesh-blue)

* <a href="#customsurfacedeformmesh">CustomSurfaceDeformMesh</a>


<a name="unit-widget"></a>![Static Badge](https://img.shields.io/badge/unit--widget-blue)

* <a href="#unitdialogeventhandler">UnitDialogEventHandler</a>


<a name="value-element"></a>![Static Badge](https://img.shields.io/badge/value--element-blue)

* <a href="#customvalueelement">CustomValueElement</a>


<a name="volume"></a>![Static Badge](https://img.shields.io/badge/volume-blue)

* <a href="#customvolume">CustomVolume</a>
* <a href="#scriptedactualvolume">ScriptedActualVolume</a>


<a name="volume-defects"></a>![Static Badge](https://img.shields.io/badge/volume--defects-blue)

* <a href="#customvolumedefects">CustomVolumeDefects</a>
* <a href="#scriptedactualvolumedefects">ScriptedActualVolumeDefects</a>


<a name="volume-defects-2d"></a>![Static Badge](https://img.shields.io/badge/volume--defects--2d-blue)

* <a href="#customvolumedefects2d">CustomVolumeDefects2d</a>


<a name="volume-region"></a>![Static Badge](https://img.shields.io/badge/volume--region-blue)

* <a href="#customvolumeregion">CustomVolumeRegion</a>
* <a href="#scriptedactualvolumeregion">ScriptedActualVolumeRegion</a>


<a name="volume-section"></a>![Static Badge](https://img.shields.io/badge/volume--section-blue)

* <a href="#customvolumesection">CustomVolumeSection</a>
* <a href="#scriptedactualvolumesection">ScriptedActualVolumeSection</a>


<a name="volume-segmentation"></a>![Static Badge](https://img.shields.io/badge/volume--segmentation-blue)

* <a href="#customvolumesegmentation">CustomVolumeSegmentation</a>


<a name="widget-properties"></a>![Static Badge](https://img.shields.io/badge/widget--properties-blue)

* <a href="#widgetvisibility">WidgetVisibility</a>


<a name="windows"></a>![Static Badge](https://img.shields.io/badge/windows-blue)

* <a href="#pywin32example">Pywin32Example</a>


<a name="workflow-assistant"></a>![Static Badge](https://img.shields.io/badge/workflow--assistant-blue)

* <a href="#workflowassistants">WorkflowAssistants</a>


<a name="workspace"></a>![Static Badge](https://img.shields.io/badge/workspace-blue)

* <a href="#workflowassistants">WorkflowAssistants</a>
* <a href="#workspace">Workspace</a>


<a name="xray"></a>![Static Badge](https://img.shields.io/badge/xray-blue)

* <a href="#customvolume">CustomVolume</a>
* <a href="#customvolumedefects">CustomVolumeDefects</a>
* <a href="#customvolumedefects2d">CustomVolumeDefects2d</a>
* <a href="#customvolumeregion">CustomVolumeRegion</a>
* <a href="#customvolumesection">CustomVolumeSection</a>
* <a href="#customvolumesegmentation">CustomVolumeSegmentation</a>
* <a href="#scriptedactualvolume">ScriptedActualVolume</a>
* <a href="#scriptedactualvolumedefects">ScriptedActualVolumeDefects</a>
* <a href="#scriptedactualvolumeregion">ScriptedActualVolumeRegion</a>
* <a href="#scriptedactualvolumesection">ScriptedActualVolumeSection</a>


## Related

* [ZEISS IQS GitHub &mdash; App Development Documentation](https://zeiss.github.io/zeiss-inspect-app-api/main/index.html)
* [ZEISS Quality Software Store](https://software-store.zeiss.com)

