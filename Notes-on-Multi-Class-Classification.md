**Different Methods, how they work and advantages and disadvantages**


***


1. One Vs All 

2. One Vs One
_disadvantage:_
    * we have 10 classes and therefore we would have 10*9/2=45 binary classifiers that we would have to train, since we also have a large number of training data, the computation it takes is (very) large* 

3. Error Correcting Output Code
    * computation time depends on how we choose our minimum Hamming distance, suppose we choose 


**What tests have we done? **
ONE VS ALL
(1 for the one we want, -1 otherwise)

just using a linear classifier: results

using a linear classifier with closest center when unsure, results

same for gaussian kernel

ECOC

now also using a linear classifier
(adding in closest center?)

now gaussian kernel
