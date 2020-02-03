
### fitter
<table>
<tr><th>Attribute Name</th><th>Attribute Type</th><th>Valid value range</th><th>Comment</th><th>Depends on</th><th>Default Value</th></tr>
<tr><td>type</td><td>String</td><td>"regressionLeastSquares", "densityEstimation", "classification"</td><td></td><td></td><td><b>Mandatory to specify</b></td></tr>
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
<tr><td>clusteringConfig</td><td>Dictionary</td><td>see table below</td><td></td><td></td><td></td></tr>
</table>
##clusteringConfig





# Visualization Configuration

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

## Plot types
Different plot types exists for different model
<table>
<tr><th>Plot type</th><th>Plot Description</th>
<tr><th>"Scatterplots"</th><th></th>
<tr><th>Model</th><th>Plot Description</th>
<tr><th>Model</th><th>Plot Description</th>
<tr><th>Regression</th><th>Currently not available</th>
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
    },
    "parameters": {
        "perplexity": 30,
        "theta": 0.5,
        "maxNumberIterations": 1000,
        "numberCores": 1
    }
},
```
Note that the _seed_ is taken from the system’s current time.

