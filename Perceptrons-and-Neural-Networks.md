# Neurons

![](https://github.com/ua-datalab/Workshops/blob/main/images/neuron.webp)

Biological motivation: whether or not a neuron in your brain fires depends on whether connected neurons are firing, and the strength of the connections with the neighboring neurons. So in a very simple model, we have a neuron that just implements some threshold function, and fires if the weighted input reaches a certain level.

# Perceptrons
Linear classifier that are capable of performing binary classification: 0/1, true/false.

## Perceptron model
We have some neuron, which takes as input the input/feature vector $\vec{x}$, an n-dimensional vector, and outputs a class prediction $y$. Each feature is weighted by a corresponding element of $\vec{w}$. A bias $b$ is added to obtain the input to the threshold function, $a$. We can see that $a$ is simply a linear combination of the feature vector with a bias applied.

![](https://github.com/ua-datalab/Workshops/blob/main/images/perceptron.JPG)

$$a = \sum_i w_ix_i + b$$

Equivalently, using vector notation:

$$a = \vec{w}^T\vec{x} + b$$

Once we have calculated y, we use the [Heaviside function](https://en.wikipedia.org/wiki/Heaviside_step_function) H as a threshold to calculate the class, either 0 or 1. Insufficiently large values of $a$ do not cause a positive class prediction. Note that any other binary classification problem can be mapped to this output.

Consider the geometric interpretation of the perceptron. Together, the weights and biases together form a hyperplane in n-dimensional space. We will look at a simpler example in two dimensions. The hyperplane, or decision boundary, is just a line and can be written with the implicit equation $\vec{w}^t\vec{x} - b = 0$. It separates the positive class predictions from the negative class predictions.

![](https://github.com/ua-datalab/Workshops/blob/main/images/perceptron-hyperplane.JPG)

The weights define the normal vector to the plane:
$`\vec{w}^T = \begin{bmatrix} 1 & 1 \end{bmatrix}`$

The bias can be computed by picking a point on the decision boundary:
$`b = \vec{w}^T \vec{X} = \begin{bmatrix} 1 & 1 \end{bmatrix} \begin{bmatrix} 4 \\ 0 \end{bmatrix} = 4`$

Lets work out the math when we query the point:
$`\vec{X} = \begin{bmatrix} 4 \\ 2 \end{bmatrix}`$
$`a = \begin{bmatrix} 1 & 1 \end{bmatrix} \begin{bmatrix} 4 \\ 2 \end{bmatrix} - 4 = 2`$

And the Heaviside function predicts that this point will have a positive class label:
$`H(2) = 1`$

## Perceptron algorithm
![](https://github.com/ua-datalab/Workshops/blob/main/images/perceptron_algorithm.png)

## Linear separability and the XOR problem
Notice that in the classification example, all of the positive/1 class training points fall on one side of the hyperplane, and all of the negative/0 class training points fall on the other. This means the dataset is linearly separable, that is there exists some $\vec{w}$ such that for all $(\vec{x}, y)$ pairs, $H(\vec{w}^Tx) = y$. In fact, the perceptron algorithm only converges if the data is linearly separable.

One common and simple example of where a perceptron would fail is known as XOR, as there is no single line which can perfectly delineate the boundary between the positive and negative classes.

![](https://github.com/ua-datalab/Workshops/blob/main/images/xor-example.JPG)

# Neural Networks
## Black box function approximators
## Activation functions
## Gradient descent
## Training
