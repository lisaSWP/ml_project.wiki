Here are some basic instructions to our code and how to run it:

You can choose between the 
 * One-vs-All and the 
 * Error-Correcting Output Code (ECOC)


solvers. Just pick the corresponding .ipynb notebooks. The training data gets loaded there and you can specify the training points, as well as all other parameters. If you do not want to specify them there is an implemented default option with our optimized parameters. You can also choose between a linear and a gaussian kernel. The notebooks call our most important class, which is the `my_SVMclass`. In there we create individual SVM objects, that call on our SMO solver during the training phase and also have predict and cross validation methods. These can also be called from the .ipynb notebooks where at the end we do more comparisons. 

Additionally we have some notebooks where we created some graphics for toy data sets and the benchmarking as well as the saved data sets for the trained algorithms for training sets of different sizes. 

Have fun exploring!

Vanessa, Paul, Lisa & Lisa