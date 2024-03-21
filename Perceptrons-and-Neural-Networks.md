# Perceptrons
Linear classifier that are capable of performing binary classification: true/false, present/not present, 1/-1.

## Neurons

![](https://github.com/ua-datalab/Workshops/blob/main/images/neuron.webp)

Biological motivation: whether or not a neuron in your brain fires depends on whether connected neurons are firing, and the strength of the connections with the neighboring neurons. So in a very simple model, we have a neuron that just implements some threshold function, and fires if the weighted input reaches a certain level.

## Perceptron model
We have some neuron, which is influenced by the inputs $\vec{x}$. Each feature/dimension is weighted by a corresponding element of $\vec{w}$, and then summed together. A bias $b$ is added, so overall the output is a linear combination of the inputs with some offset due to the bias.

![](https://github.com/ua-datalab/Workshops/blob/main/images/perceptron.JPG)

$$y = \sum_i w_ix_i + b$$

And equivalently, using vector notation:

$$y = \vec{w}^T\vec{x} + b$$

Once we have calculated y, we use the [Heaviside function](https://en.wikipedia.org/wiki/Heaviside_step_function) as a threshold to calculate the class, either 0 or 1. Insufficiently large values of y do not cause a positive class prediction. Note that any other binary classification problem can be mapped to this output, and that this is also equivalent to the decision to use the sign function here, which would map y to -1 or 1.

More formally, the weights and biases together form a hyperplane. Consider this geometric interpretation and example in two dimensions.

![](https://github.com/ua-datalab/Workshops/blob/main/images/perceptron-hyperplane.JPG)

$$\vec{w}^T = \begin{bmatrix} 1 \\ 1 \end{bmatrix}$$ 

## Linear separability and the XOR Problem
More formally, the weights and biases form a hyperplane. Then, predictions can be made based on the sign of the inner product and the weights. All positives fall on one side of the hyperplane, all negatives fall on the other side of the hyperplane.

In two dimensions, the hyperplane is simply a line.

In three dimensions, it is a plane.

One problem here... without going into too much detail around the training algorithm, it only converges (settles on one answer) if the data is perfectly separable by a plane, and that is rarely the case for interesting data.

One common and simple example of where a perceptron would fail is known as the XOR problem.

# Neural Networks
## Black box function approximators
## Activation functions
## Gradient descent
## Training
