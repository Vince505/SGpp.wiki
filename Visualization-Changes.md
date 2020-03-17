
### fitter
<table>
<tr><th>Attribute Name</th><th>Attribute Type</th><th>Valid value range</th><th>Comment</th><th>Depends on</th><th>Default Value</th></tr>
<tr><td>type</td><td>String</td><td>"regressionLeastSquares", "densityEstimation", "classification", "clustering"</td><td></td><td></td><td><b>Mandatory to specify</b></td></tr>
<tr><td>gridConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>adaptivityConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>crossValidation</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>densityEstimationConfig</td><td>Dictionary</td><td>see table below</td><td></td><td>type="densityEstimation" or type="classification"</td><td></td></tr>
<tr><td>database</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>solverRefineConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>solverFinalConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>regularizationConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>learner</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>parallelConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>geometryConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>clusteringConfig</td><td>Dictionary</td><td>see table below</td><td></td><td>type = "clustering"</td><td></td></tr>
</table>


The clustering configuration allows to specify parameters related to density based clustering models. 
### clusteringConfig
<table>
<tr><th>Attribute Name</th><th>Attribute Type</th><th>Valid value range</th><th>Comment</th><th>Depends on</th><th>Default Value</th></tr>
<tr><td>kNearestNeighbors</td><td>Integer</td><td>[1, numberDataPoints]</td><td>This parameters establish the number of nearest neighbors uses to generate the graph</td><td></td><td>10</td></tr>
<tr><td>minDensityThreshold</td><td>Float</td><td>[0,1]</td><td>Percentage of the max density threshold to be used as the minimum density threshold when generating the hierarchical clustering</td><td></td><td>0.1</td></tr>
<tr><td>maxDensityThreshold</td><td>Float</td><td>[0,1]</td><td>Percentage of the max density threshold to be used as the maximum density threshold when generating the hierarchical clustering</td><td></td><td>0.5</td></tr>
<tr><td>splitThreshold</td><td>Float</td><td>[0,1]</td><td>Split Threshold to determine if a cluster should be replaced by its children when generating the Hierarchy Tree</td><td></td><td>0.4</td></tr>
<tr><td>steps</td><td>Integer</td><td>[1,inf)</td><td>Number of steps to run the post processing clustering step to generate a hierarchical clustering</td><td></td><td>10</td></tr>
<tr><td>storeHierarchy</td><td>Boolean</td><td>True, False</td><td>Determines if the metadata of the hierarchy should be stored</td><td></td><td>False</td></tr>
<tr><td>outputDirectory</td><td>String</td><td>Any valid directory</td><td>Directory to store the Hierarchy's Information</td><td>storeHierarchy=True</td><td>The executable current directory</td></tr>
</table>

# Visualization Module
This module generates csv and json outputs which are to be used to generate plots. This in turn will help the user to get a visual output of their models and their data. Note that the json output is to be used as input for the plotly library. This library is available in python, R, Matlab and Javascript programming languages.

As for this version, the visualization module generates outputs for Density Estimation, Classification and Clustering Models. Visualization for Regression Models are still under development. The output is to be used to generate scatterplots, heatmaps or linear cuts plots. Heatmaps and linear cuts are generated per each batch trained, while scatterplots are generated per fold. The format and content of the plots will depend on the model trained and can be consulted in the following table:
<table>
<tr><th>Model type</th><th>Plots</th>
<tr><td>Density Estimation</td><td>Scatterplots: Shows all of the data points with the density values obtained from the model. If the data has 3 or more dimensions, a 2 dimensional embedding of the data will be shown.<br></br><br></br>
Heatmaps: Shows a density heatmap with the sparse grid used in the current batch to train the model. If the model has 3 or more dimensions, the module will generate multiple outputs in which 2 dimensions will be used to generate cuts in of 0.5 of length value and 2 dimensions will be used to evaluate the heatmap. The remaining dimensions will be fixed at a constant value of 0.5. All possible combinations will be generated.<br></br><br></br>

Linearcuts: Shows the linear cut projection of the density estimation model taking one dimension as variable. If the model has 2 or more dimensions, the module will generate multiple outputs in which 2 dimensions will be used to generate cuts in of 0.5 of length value and 1 dimension will be used to evaluate the graph. The remaining dimensions will be fixed at a constant value of 0.5. All possible combinations will be generated.<br></br><br></br>
</td></tr>
<tr><td>Classification</td><td>Scatterplots: Shows all of the data points with the predicted labels obtained from the model. If the data has 3 or more dimensions, a 2 dimensional embedding of the data will be shown.<br></br><br></br>
Heatmaps: Shows a classification heatmap with the sparse grids used in the current batch to train the each class' density estimation model and the data points with its predicted labels. If the model has 3 or more dimensions, the module will generate multiple outputs in which 2 dimensions will be used to generate cuts in intervals of 0.5 of length value and 2 dimensions will be used to evaluate the heatmap. The remaining dimensions will be fixed at a constant value of 0.5. The data will plotted by taking the values of the used dimensions. All possible combinations will be generated.<br></br>
<br></br>
Additionally per class, a heatmap of the class' density estimation model will be generated as described in the plots for density estimation models.<br></br><br></br>
Linearcuts: Shows per class the linear cut projection of the density estimation model as described in the plots for density estimation models.<br></br><br></br>
</td></tr>
<tr><td>Clustering</td><td>Scatterplots: There are 2 outputs: <br></br><br></br>
The first output will show all of the data points with the values obtained by the density estimation model and the connections generated through the nearest neighbors graph. If the data has 3 or more dimensions, a 2 dimensional embedding of the data will be shown. <br></br><br></br>
The second output will be a graph with all of the data set with their corresponding cluster labels and a slider in which the user will be able to visualize the clusters obtained per level in the hierarchy. In each level, the graph connections will be shown for the newly created clusters.If the data has 3 or more dimensions, a 2 dimensional embedding of the data will be shown. <br></br><br></br>
Heatmaps: Shows the density estimation heatmap of the trained density estimation as described in the plots for density estimation models.<br></br><br></br>
Linearcuts: Shows linear cut projection of the density estimation model as described in the plots for density estimation models.<br></br><br></br></td></tr>
<tr><td>Regression</td><td>Currently not available</td>
</table>

## Plotting using plotly
### Python
You will need to install the plotly library version 4.0.0 or higher in your python environment
```
from plotly.offline import plot
import json

with open(PATH_TO_JSON_FILE, 'r') as f:
   fig = json.load(f)

plot(fig, filename=PATH_TO_HTML_FILE+".html")
```
### R Studio
You will need to install the plotly library version 4.0.0 or higher in your R environment
```
install.packages("plotly")

library(jsonlite)
library(plotly)

fig <- read_json(PATH_TO_JSON_FILE)

plotly_build(fig)

```
### Matlab
Install the plotly library in Matlab by following this steps. <br></br>
https://plot.ly/matlab/getting-started/<br></br><br></br>
You will need to create a free plotly account in order to use plotly in Matlab. Since the installation requires a username and an API key.<br></br><br></br>

**Note: The only plot that cannot be generated within Matlab is the Hierarchical Clustering output from Clustering Models, since Plotly for Matlab doesn't give support for animations.**


```
fname = PATH_TO_JSON_FILE;
value = jsondecode(fileread(fname));
value.layout.width = 800; % Plotly in matlab needs a resolution explicitly.
value.layout.height = 650; % set the resolution to an adequate value

p = plotlyfig; % empty figure object
if length(value.data)>1 % Gives the data trace the correct list format
    p.data = value.data;
else
    p.data = {value.data};
end  
p.layout = value.layout;

p.PlotOptions.FileName = FILE_NAME; % Set the filename of the plot
p.PlotOptions.Strip = 0;

% Create a standalone HTML file in the working directory
% Open the html file and verify that the plot was generated correctly
plotlyoffline(p);
```
## Plot Examples
### Density Estimation
Scatterplot
[[images/scatterPlotDE.png]]<br></br><br></br>
Heatmaps 2D
[[images/HeatmapDE2D.png]]<br></br><br></br>
Heatmaps Multidimensional 
[[images/HeatMapDEMultiD.png]]<br></br><br></br>
Linear Cuts
[[images/LinearCuts.png]]<br></br><br></br>

### Classification
Scatterplot
[[images/scatterPlotClassif.png]]<br></br><br></br>
Heatmaps 2D
[[images/HeatMapClass2d.png]]<br></br><br></br>
Heatmaps Multidimensional 
[[images/HeatMapClassMultiD.png]]<br></br><br></br>

### Clustering
Scatterplots: Graph with densities
[[images/Graph.png]]<br></br><br></br>
Scatterplots: Hierarchy Animation
[[images/Hierarchy.png]]<br></br><br></br>
## Visualization Configuration

This attribute contains all the parameters necessary to run the visualization module. Note that this module is entirely optional so it must be defined in order to execute it. If the user wants to execute the module with all of the default parameters, an empty dictionary with key they "visualization" in the config file will suffice.

### visualization
This part of the configuration is comprised of 2 dictionaries:
<table>
<tr><th>Attribute Name</th><th>Attribute Type</th><th>Valid value range</th><th>Comment</th><th>Depends on</th><th>Default Value</th></tr>
<tr><td>generalConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
<tr><td>parameters</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
</table>

## generalConfig

The generalConfig attribute contains the general parameters for configuration, like which algorithm to use, which plots to generate,
output format and the folder to store the data. Note that the heatmaps' and cuts' resolution **will depend on the level of the grid defined** at gridConfig in the Fitter module.
The tsne algorithm is the only additional algorithm so far implemented for the visualization which reduces the dimensionality.

Also note that the json output is to be used as an input for the plotly graph library.

<table>
<tr><th>Attribute Name</th><th>Attribute Type</th><th>Valid value range</th><th>Comment</th><th>Depends on</th><th>Default Value</th></tr>
<tr><td>algorithm</td><td>Array of Strings</td><td>"tsne"
Plus additional algorithms to be implemented in the future</td><td>Algorithm to be executed to reduce the dimensionality of the model.</td><td>Only runs if "scatterplots" is given as a plot option</td><td>"tsne"</td></tr>
<tr><td>plots</td><td>Array of Strings</td><td>"scatterplots", "linearcuts", "heatmaps". </td><td></td>Types of plots to generate<td></td><td>["scatterplots", "heatmaps", "linearcuts"]</td></tr>
<tr><td>targetDirectory</td><td>String</td><td>Absolute or relative path</td><td>Path to the file in which the data will be stored after the algorithm is applied</td><td></td><td>./output</td></tr>
<tr><td>targetFileType</td><td>String</td><td>csv, json</td><td>Format of the file in which to present the output of the visualization algorithm.</td><td></td><td>csv</td></tr>
<tr><td>numBatches</td><td>Integer</td><td>[1,Inf)</td><td>Number which determine after how many batches the visualization module will be executed. Note that the first batch is always executed.</td><td></td><td>1</td></tr>
<tr><td>numberCores</td><td>Integer</td><td>[1,Inf)</td><td>Number of cores to used to run the module</td><td></td><td>1</td></tr>
</table>

## Parameters

parameters contains the technical parameters to run the visualization algorithm determined in the algorithm attribute of generalConfig

<table>
<tr><th>Attribute Name</th><th>Attribute Type</th><th>Valid value range</th><th>Comment</th><th>Depends on</th><th>Default Value</th></tr>
<tr><td>perplexity</td><td>Integer</td><td>[5,50]</td><td>Perplexity value used to run the tsne algorithm. More information to be found in [this paper](https://lvdmaaten.github.io/publications/papers/JMLR_2008.pdf) at Section 2. Note: It should be not be bigger than the total amount of points to be processed by the algorithm
</td><td>algorithm="tsne"</td><td>30</td></tr>
<tr><td>theta</td><td>Float</td><td>(0,1]</td><td>Summarization threshold of a set of points used by the algorithm to approximate the probability distributions. More information about this parameter can be found in [this paper](https://lvdmaaten.github.io/publications/papers/JMLR_2014.pdf) at Section 4.2.</td><td>algorithm="tsne"</td><td>0.5</td></tr>
<tr><td>seed</td><td>Integer</td><td>(0,Inf)</td><td>The seed to set in order to initialize the algorithm</td><td>algorithm="tsne"</td><td>System’s current time</td></tr>
<tr><td>maxNumberIterations</td><td>Integer</td><td>[1,Inf)</td><td>Maximum number of iteration in which the gradient descent will be run</td><td>Algorithm which uses gradient descent</td><td>1000</td></tr>
</table>


# Default and Mandatory Configuration

## visualization

<b>Developer Note:</b> Default values for the visualization configuration are set up in the method setupDefaults of class VisualizationConfiguration.

<b>Mandatory Values:</b> <i>none</i>

Defining the json just like this will enable and run the visualization module:
```
"visualization":{ },
```

**Default Values:**
```
"visualization": {
    "generalConfig": {
        "algorithm": "tsne",
        "plots":["scatterplots", "heatmaps", "linearcuts"]
        "targetDirectory": "./output",
        "targetFileType": "csv",
        "numBatches": 1,
        "numberCores": 1
    },
    "parameters": {
        "perplexity": 30,
        "theta": 0.5,
        "maxNumberIterations": 1000
    }
},
```
Note that the _seed_ is taken from the system’s current time.

