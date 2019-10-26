# Regression

Regression is a method of estimating the relationships between variables.
In particular, regression analysis gives an illustration of how a dependent variable is changed according to changes in one or more independent variables. There are several types of regression used in statistical analysis which include, but are not limited to, linear regression, logistical regression and softmax regression.

## Linear Regression

Some data sets have an approximately linear relationship between a dependent variable and one or more independent variables. The case of one independent variable is called *simple linear regression* while cases with more than one are called *multiple linear regression*. In the case of a simple linear regression model, it is possible to predict the changes in the dependent variable using a known value for another using a best-fit line, which has the form

![linear regression](http://latex.codecogs.com/gif.latex?y%20%3D%20ax%20&plus;%20b)

that follows the trends in the data as closely as possible.

We can easily see here that x is the independent variable, and y is the dependent variable.
In other words, y can be predicted by manipulating x.
This technique is called linear regression, which forms the basis of most machine learning techniques.

### Minimizing Cost in Linear Regression

When we try to see how well a certain best-fit line explains a data set, we usually formulate what is called a *hypothesis*. This hypothesis can be defined as follows:

![Hypothesis](http://latex.codecogs.com/gif.latex?H%28x%29%20%3D%20Wx%20&plus;%20b)

Then, we can use this hypothesis to calculate *cost*, which is basically the summation of the *difference* between our hypothesis output and out target output. This is shown in the formula:

![cost function](http://latex.codecogs.com/gif.latex?cost%28W%2C%20b%29%20%3D%20%5Cfrac%7B1%7D%7Bm%7D%5Csum_%7Bi%20%3D%201%7D%5E%7Bm%7D%28H%28x%5E%7B%28i%29%7D%29%20-%20y%5E%7B%28i%29%29%7D%29%5E%7B2%7D)


In this case, it is possible to manipulate the cost function so that it is *easier to differentiate*. We do this by multiplying 1/2 to both sides. Thus, we get the following equation:


![cost_function2](http://latex.codecogs.com/gif.latex?cost%28W%2C%20b%29%20%3D%20%5Cfrac%7B1%7D%7B2m%7D%5Csum_%7Bi%20%3D%201%7D%5E%7Bm%7D%28H%28x%5E%7B%28i%29%7D%29%20-y%5E%7B%28i%29%7D%29%5E%7B2%7D)


Notice that we have added an extra 1/2 at the end. However, this does not affect the overall equation since all we're trying to do is minimize the cost.

In Ordinary Least Squares (OLS) Linear Regression, our goal is to find the line (or hyperplane) that minimizes the sum of the squares of the difference between our *target* variable *y* and our predicted output. We can do this in one of two ways:

1) Solving the model parameters analytically (closed-form equations)
2) Using an optimization algorithm (Newton's method of nonlinear optimization, Gradient Descent, Stochastic Gradient Descent, etc.)

Two of the most common ways to solve this problem is to use gradient descent, or stochastic gradient descent.

### Gradient Descent

In the gradient descent algorithm, the weights in our initial guess are updated incrementally after each pass through the data set. From the cost function above, we can calculate the magnitude and direction of the weight *W* update by taking the step in the **opposite** direction of the cost gradient.

![gradient_weight](https://latex.codecogs.com/gif.latex?%5CDelta%20w_%7Bj%7D%20%3D%20-%5Ceta%20%5Cfrac%7B%5Cpartial%20%28cost%28W%2Cb%29%29%7D%7B%5Cpartial%20w_%7Bj%7D%7D)

where ![eta](https://latex.codecogs.com/gif.latex?%5Ceta)  is called the *learning rate*.

The weights are then updated after each pass through the data set by the following formula.

![update_weight_simple](https://latex.codecogs.com/gif.latex?w%20%3D%20w%20&plus;%20%5CDelta%20w)


or equivalently,


![update_weight](https://latex.codecogs.com/gif.latex?w%20%3A%3D%20w%20-%20%5Ceta%5Cfrac%7B%5Cpartial%20%28cost%28W%2Cb%29%29%7D%7B%5Cpartial%20w_j%7D)
