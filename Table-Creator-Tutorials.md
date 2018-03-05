# Tutorial One: OLS Regression
This tutorial will demonstrate how to use the GAUSS table creator library to customize and export a publication quality table in GAUSS. This tutorial will demonstrate how to use the a number of features in the GAUSS table creator library including:
* Creating a table using `outputTable`
* Setting the table title using `tableSetTitle`
* Setting the values to include in the table using `tableSetVars`
* Setting variable names included in the table using `tableSetVarNames`
* Setting the column headers using `tableSetColumnHeaders`
* Setting the number of significant figures to use in the table using `tableSetSigFig`
* Adding significance asterisks to the table using `tableSetAsterisk`
* Placing brackets on a value in the table using `tableSetBrackets`

## Loading the tabout library
Prior to using any of the tabout library tools, the library must be loaded. Detailed directions on loading the library are included in the repository [README file](https://github.com/ec78/gauss_table_creator/blob/master/README.md). This tutorial uses the `library tabout` statement to load the file:

```
library tabout;
``` 
## Run GAUSS OLS regression
Though the emphasis in this tutorial is on using the table creator library, we must have some results to work with prior to customizing our table. For this tutorial, we use OLS results generated using the built-in GAUSS dataset, auto.dat, and the GAUSS procedure `olsmt`. 
```
//Run OLS with auto data
struct olsmtControl oc0;
struct olsmtOut oOut;
oc0 = olsmtControlCreate;

//Load filename
filename = getGAUSShome() $+ "examples/auto.dat";

//Run ols
oOut = olsmt(oc0, filename, "mpg~weight + length");
print;
print;
```
### Creating a table using `outputTable`
The table creator function for generating publication tables is `outputTable`:
>  struct regressEstimateTable regEstTab;  
>  regEstTab = outputTable(tableCtl, regEst)  

This function requires two inputs, the `regEstimateTable` structure and the `tableControl` structure. The `regEstimateTable` is used to house the results that are to be added to the table while the `tableControl` structure houses the specifications that determine the look and format of the table. 

### The `regEstimateTable` structure

