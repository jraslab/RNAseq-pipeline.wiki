# Visualization of Data

After completing statistical analysis of the abundance data, we are able to visualize the data using **Ballgown** and various packages in **R**.

## Software Used:
1. R
2. Ballgown

### Any additional information and option descriptions can be found in the [Ballgown](https://www.bioconductor.org/packages/devel/bioc/manuals/ballgown/man/ballgown.pdf) and [R](https://www.r-project.org) documentations.

### The GitHub for [Ballgown](https://github.com/alyssafrazee/ballgown) provides figures and detailed instructions for visualizing data under many conditions

***
## Setting Up the Color Palette

This is an optional step but allows our plots to have nice color palette different from the default. This palette is taken from the aforementioned [Nature Protocol](https://www.nature.com/articles/nprot.2016.095).

```
tropical = c('darkorange', 'dodgerblue', 'hotpink', 'limegreen', 'yellow')

palette(tropical)
```
***

## Useful Types of Visualization

Below are tutorials on certain data visualizations we have found to be the most helpful and informative

### Visualizing Correlation Matrix Between Sample Replicates

This method can be used as a reality check to check the consistency and correlation between your sample replicates. This is a form of quality control to make sure that your sample replicates do not have too much variation.

#### Software Used
1. Ballgown
2. corrplot
3. PerformanceAnalytics

Before visualizing the correlation matrix, we will need to create the matrix first. For example, we will be using the data given by the function `gexpr(x)` from the Ballgown package.

#### Overview of Workflow
1. Create a Ballgown object containing all sample replicates for a given experimental condition
2. Run `gexpr(x)` on the Ballgown object to get per sample, per gene abundance levels
3. Create a correlation matrix with the `cor()` function from R
4. Use corrplot to create a visual representation of the correlation matrix
5. Use PerformanceAnalytics to create scatterplots of the correlation matrix data

#### Using corrplot

Firstly, we will need to load the package:

```
library(corrplot)
```
***

#### Using PerformanceAnalytics

Load the package:

```
library("PerformanceAnalytics")
```
