The ``FUSS.interactive_graph`` sub-module allows for selection of data or data ranges by interaction with plots. It is used by the ``FUSS.isp_emission`` sub-module.

## class DataRange
It is used to store 2D data and contains a method to find the centre of the range and it's average value.

Initialisation: DataRange(name, xdata, ydata, *args)

**Parameters**
- **xadata** (**1D Array**) : Values of x
- **ydata** (**1D Array**) : Values of y
- **ydata_err** (**1D Array**) : Error values for y. If none are provided, default is None.

### Attributes:
- x
- y
- yr: &#916;y
- start: ``min(x)``
- end: ``max(x)``

### Methods

**average()**
Defines 2 new attributes: 
- middle: The median of x
- avg: The average of y over x. If yr is not None, then the weighted average will be calculated.

**Parameters**
- self

**Returns**
- None

## onclick():

**Parameter**
- event: 

  


