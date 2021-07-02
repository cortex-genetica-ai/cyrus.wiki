Often “machine learning algorithm” is used interchangeably with “machine learning model.” Are they the same thing or something different?

**An “algorithm” in machine learning is a procedure that is run on data to create a machine learning “model.”**

Machine learning algorithms perform “pattern recognition.” Algorithms “learn” from data, or are “fit” on a dataset.

There are many machine learning algorithms.

For example, we have algorithms for classification, such as k-nearest neighbors. We have algorithms for regression, such as linear regression, and we have algorithms for clustering, such as k-means.

Examples of machine learning algorithms:

* Linear Regression
* Logistic Regression
* Decision Tree
* Artificial Neural Network
* k-Nearest Neighbors
* k-Means


You can think of a machine learning algorithm like any other algorithm in computer science.

For example, some other types of algorithms you might be familiar with include bubble sort for sorting data and best-first for searching.

As such, machine learning algorithms have a number of properties:

Machine learning algorithms can be described using math and pseudocode.

The efficiency of machine learning algorithms can be analyzed and described.
Machine learning algorithms can be implemented with any one of a range of modern programming languages.
For example, you may see machine learning algorithms described with pseudocode or linear algebra in research papers and textbooks. You may see the computational efficiency of a specific machine learning algorithm compared to another specific algorithm.

Academics can devise entirely new machine learning algorithms and machine learning practitioners can use standard machine learning algorithms on their projects. This is just like other areas of computer science where academics can devise entirely new sorting algorithms, and programmers can use the standard sorting algorithms in their applications.


**A “model” in machine learning is the output of a machine learning algorithm run on data.**

A model represents what was learned by a machine learning algorithm.

The model is the “thing” that is saved after running a machine learning algorithm on training data and represents the rules, numbers, and any other algorithm-specific data structures required to make predictions.

Some examples might make this clearer:

* The linear regression algorithm results in a model comprised of a vector of coefficients with specific values.
* The decision tree algorithm results in a model comprised of a tree of if-then statements with specific values.
* The neural network/backpropagation/gradient descent algorithms together result in a model comprised of a graph structure with vectors or matrices of weights with specific values.
* A machine learning model is more challenging for a beginner because there is not a clear analogy with other algorithms in computer science.

For example, the sorted list output of a sorting algorithm is not really a model.

The best analogy is to think of the machine learning model as a “program.”

The machine learning model “program” is comprised of both data and a procedure for using the data to make a prediction.

For example, consider the linear regression algorithm and the resulting model. The model is comprised of a vector of coefficients (data) that are multiplied and summed with a row of new data taken as input in order to make a prediction (prediction procedure).

We save the data for the machine learning model for later use.

We often use the prediction procedure for the machine learning model provided by a machine learning library. Sometimes we may implement the prediction procedure ourselves as part of our application. This is often straightforward to do given that most prediction procedures are quite simple.