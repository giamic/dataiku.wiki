To perform the audit, I plotted the result against each parameter singularly and analysed with the naked eye the results. I think this is a very good method to have a quick idea of what is going on inside: it is not too hard to see patterns, like in the age or in the number of employees; a more quantitative analysis will maybe be useful to fine-tune the model, sure, but what I have done sounded like a valid first step.

## Algorithm
* I divided the columns in numeric and categorical.
* For every numerical value, I created a table with a single variable in the rows and the probability of the outputs in the columns. I then plotted the numerical results separately for every numerical parameter. 
    * The age has some sort of a gaussian dependence. I then created a gaussian variable to transform its dependence in linear.
    * The number of employees has a linear or maybe a square root dependence (it is hard to tell, since there are just six points). For sake of simplicity, I started with a linear model.
    * The number of working week has a linear dependence.
    * Some parameters have no logical prediction value on the result and should thus be excluded a priori, for example the year: 1994 and 1995 are close enough to assume that inflation has no sensible effect on the results, at this level of precision
    * The rest of the parameters have apparently a lower predicting value on the probability of saving more than USD 50000 and are thus excluded from the first model.
