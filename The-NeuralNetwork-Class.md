# The `NeuralNetwork` Class Deep Dive

Welcome back! In this section of the wiki, we're going to dive deep into the heart of the harryNET project: the `NeuralNetwork` class. This class is the engine behind the neural network, bringing together the various components and techniques necessary for the network to function.

## Overview

The `NeuralNetwork` class represents the entire neural network in our project. It houses the architecture of our network, including the layers, neurons, weights, and biases, along with other properties and methods essential for a functioning neural network.

## Properties

Here's a breakdown of the key properties of the `NeuralNetwork` class:

- **Layers**: This is a vector of `Layer` objects that make up the network. Each `Layer` contains several `Neuron` objects, which hold the neuron's state, including its output value and gradient.

- **Weights and Biases**: These are vectors of matrices that hold the weights and biases for each layer in the network. Weights control how much influence a neuron's output has on the next layer, while biases allow us to shift the activation function.

- **Learning Rate**: This is a tunable parameter that affects how much the network learns during each training iteration.

## Methods

The `NeuralNetwork` class also has several methods that implement the logic of the neural network:

- **Forward Propagation**: This method is responsible for computing the output of the network given an input.

- **Backward Propagation**: This function computes gradients for the weights and biases based on the error of the network's output. It forms the basis for learning in the network.

- **Update Weights**: This method uses the gradients computed during backward propagation to update the weights and biases, facilitating the learning process.

- **Train**: This method combines the above steps into a single function that trains the network on a given set of inputs and targets.

- **Predict**: Once the network is trained, this function uses forward propagation to generate predictions for new, unseen inputs.

- **Save**: Once the network is trained, this function writes the weights and biases of each neuron to a .txt file. 

- **Load**: With a saved network, you can call 'load' on a defined other network to import the neuron weights and biases and the layers. 



## Future Enhancements

I am planning to add more functionality to the `NeuralNetwork` class, including:

- [ ] Adding **more activation functions** to provide more options for the neurons' non-linear transformations.
- [ ] Implementing **regularization techniques** to reduce overfitting and improve model generalization.
- [ ] Adding support for **convolutional and pooling layers** to handle image data more effectively.

This is just the beginning! There's a lot more to cover as I continue to enhance the `NeuralNetwork` class. Stay tuned for more updates as I progress further on this exciting journey of developing a neural network library from scratch in C++.
