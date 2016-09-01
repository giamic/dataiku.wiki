To perform the audit, I plotted the result against each parameter singularly and analysed with the naked eye the results. I think this is a very good method to have a quick idea of what is going on inside: it is not too hard to see patterns, like in the age or in the number of employees; a more quantitative analysis will maybe be useful to fine-tune the model, sure, but what I have done sounded like a valid first step.

## Procedure
* I divided the columns in numeric and categorical.
* For every numerical value, I created a table with a single variable in the rows and the probability of the outputs in the columns. I then plotted the numerical results separately for every numerical parameter. 
    * The age has some sort of a gaussian dependence. I divided it in 4 big bins to account for the variation.
    * The number of employees has a linear or maybe a square root dependence (it is hard to tell, since there are just six points). For sake of simplicity, I started with a linear model.
    * The number of working week has a linear dependence.
    * Some parameters have no logical prediction value on the result and should thus be excluded a priori, for example the year: 1994 and 1995 are close enough to assume that inflation has no sensible effect on the results, at this level of precision
    * The rest of the parameters have apparently a lower predicting value on the probability of saving more than USD 50000 and are thus excluded from the first model.
* For every categorical parameter, I have done a similar analysis. Differently from the numerical parameters, there are some fields with NA values which can cause trouble with some types of model. I have analysed if the information in this field is important for the result plotting how they influence the probability of being rich. 
    * It seems that all the fields starting with MIG (migration) influence very little the result; I then excluded them from the model altogether. 
    * The fields starting PE (that regard the birthplace) seem to have a larger influence; however, around 90% of the population in the census fall in the same bin, United States. At first order I decided to ignore these fields as well.
* One should be careful with the instance weighting: I have included it in the audit, even if the results seem not to change a lot in this case.

The results of this audit are used to give an idea on what is the most important information and what can be disregarded. This is very important from a theoretical point of view to better understand the problem and from a applicative point of view to reduce the complexity of some algorithms like neural networks, logistic regression etc which are very demanding.

![AAGE](https://github.com/giamic/dataiku/blob/master/P%2B_age.png)
The probability of saving more than USD 50000 against the age, a numerical variable.

![AMJOCC](https://github.com/giamic/dataiku/blob/master/P%2B_AMJOCC.png)
The probability of saving more than USD 50000 against the kind of occupation, a categorical variable.