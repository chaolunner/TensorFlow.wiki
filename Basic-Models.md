[Mean squared error](https://en.wikipedia.org/wiki/Mean_squared_error) and Linear Regression
---

- **Source codes**

  **Linear Regression** ([code](https://github.com/chaolunner/TensorFlow/blob/master/examples/linear_regression.py)) - Implement a Linear Regression with TensorFlow.

  **Linear Regression (eager api)** ([code](https://github.com/chaolunner/TensorFlow/blob/master/examples/linear_regression_eager_api.py)) - Implement a Linear Regression using TensorFlow's Eager API.

- **Get a feel for the idea**

  Let’s say we have seven points, and our goal is to find a line that **minimizes** the squared distances to these different points.

  Let’s try to understand that.

  I will take an example and I will draw a line between the points. Of course, my drawing isn’t the best, but it’s just for demonstration purposes.

  [[https://github.com/chaolunner/TensorFlow/wiki/images/mean-squared-error-example.png]]

  You might be asking yourself, what is this graph?

  - the **purple dots** are the points on the graph. Each point has an x-coordinate and a y-coordinate.

  - The **blue line** is our prediction line. This is a line that passes through all the points and fits them in the best way. This line contains the predicted points.

  - The **red line** between each purple point and the prediction line are the **errors**. Each error is the distance from the point to its predicted point.

  You should remember this equation from your school days, **y=Mx+B**, where **M** is the slope of the line and **B** is y-intercept of the line.

  We want to find M (slope) and B (y-intercept) that **minimizes** the squared error!

  Let’s define a mathematical equation that will give us the mean squared error for all our points.

  [[https://github.com/chaolunner/TensorFlow/wiki/images/mean-squared-error-formula.png]]

  Let’s analyze what this equation actually means.

  - In mathematics, the character that looks like weird E is called summation (Greek sigma). It is the sum of a sequence of numbers, from i=1 to n. Let’s imagine this like an array of points, where we go through all the points, from the first (i=1) to the last (i=n).

  - For each point, we take the y-coordinate of the point, and the y’-coordinate. The y-coordinate is our purple dot. The y’ point sits on the line we created. We subtract the y-coordinate value from the y’-coordinate value, and calculate the square of the result.

  - The third part is to take the sum of all the (y-y’)² values, and divide it by n, which will give the mean.

  Our goal is to minimize this mean, which will provide us with the best line that goes through all the points.

- **Regression result**

  [[https://github.com/chaolunner/TensorFlow/wiki/images/linear-regression-result.png]]

  [[https://github.com/chaolunner/TensorFlow/wiki/images/linear-regression-train-plot.png]]

  [[https://github.com/chaolunner/TensorFlow/wiki/images/linear-regression-test-plot.png]]

Linear Regression | Logistic Regression | Softmax Regression
---

- **Logistic Regression** is specifically for two-dimensional problems, while **Softmax Regression** is for multiple-dimensional problems. From this point of view, we can also understand that **Logistic Regression** is a special case of **Softmax Regression**.

- **Logistic Regression** actually has a lot in common with **Multiple Linear Regression**. The biggest difference is that their dependent **Variables** are different, and the others are almost the same.
