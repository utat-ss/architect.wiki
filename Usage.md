# How to run tradebooks

1. set up environement as in readme
1. click run
1. see plots
1. play with variables


# Multi-dimensional Visualization
If you want to draw plots in higher dimensions than 2D, here's how. The `hypercast()` function is built exactly for this purpose.

Code snippet:
```
import pandas as pd
import plot
from architect.libs.utillib import hypercast

# region parameters
x = np.arange(start=0, stop=10, step=1)
y = np.arange(start=0, stop=20, step=1)

# region broadcasting
x_hyper, y_hyper = hypercast(x, y)

# region evaluation
z = some_function(x, y)

# region plot
dfd = {"x": x.flatten(), "y": y.flatten()}
df = pd.DataFrame(data=dfd)
```
What's happening under the hood is that the function is converting the input of multiple 1D arrays into multiple hypercubes that can be described by an n-dimensional array.

![Image of 4-D Hypercube (Image from Wikimedia Commons)](https://upload.wikimedia.org/wikipedia/commons/0/0f/Hypercube.png)

The most important feature to note that is that all of these hypercubes will be of the shape size-wise, allowing us to easily use them in functions. Another feature that is important to mention is that the orientation of the array will depend on the order in which the 1D arrays are passed into the function.

Using hypercast and the plot dependency, we can create four different types of multi-dimensional visualizations: a line plot, a scatter plot, a 3D scatter plot, and a surface plot.


