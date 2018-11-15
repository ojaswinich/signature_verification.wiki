Hierarchical Siamese Triple Ranking Convolution Network in Signature Forgery Detection

Solution Design
Signature fraud or forgery can be broadly of two types: 
1.	Blind Forgery: The first type of forgery is where the forger has no idea what the signature to be forged looks like. This should be easy to detect by machine because it is usually not very close to the appearance of a genuine signature. 
2.	Skilled Forgery: The second type of forgery is either simulation or tracing, in which the forger has a sample of the signature to be forged. In this case, detecting fraud requires more sophisticated tools to differentiate minute but critical details between genuine and forged signatures.

We propose a hierarchical framework to detect fraud signatures using Image processing and Deep convolutional Siamese networks wherein we first detect forgeries of the first type (blind forgery), and then subsequently detect skilled forgeries in the second step of the hierarchy.

In the first stage of the hierarchical framework, we plan to implement a pairwise training to compute the dissimilarity score between each pair of image embeddings of signatures, whether they are intended for the same person or otherwise. So, each pair will have a dissimilarity score, and the label whether they are supposed to be genuine or blind forgery. We model this to using Siamese Convolutional Nets coupled with generalized linear model architecture with logistic loss functions. The images which will be blind forged will be detected in this step and filtered out and the other ones will be sent to the next step. 

In the second stage, which is the most critical, we deal with forgeries where the signature looks very similar to the original. Here we propose a deep triplet ranking network using Siamese Convolution Network and triplet loss as the objective function using Bayesian optimization for the model hyperparameters.

The best part about this framework is once the model is trained, we require just one base image to determine whether another signature image is genuine or not with one shot learning.

Tech Stack 
•	Python
•	R
•	Keras
•	Tensorflow
•	OpenCV
