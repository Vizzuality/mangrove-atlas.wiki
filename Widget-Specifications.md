# Widget specification

Widget have at least the following elements:

* Legend[1]
* Chart[1+]
* Associated layers[1]

*****
## Legend

**Type**: string

**Description**: It is the title of the Widget.
*****
## Chart

**Type**: component

**Description**: It is a chart, it is tied to a layer and its data.
*****
## Associated Layers

**Type**: array of ids

**Description**: An array of the associated layers to be used by the charts, the data is used by charts but layer visibility and interaction is handled by the widget.
