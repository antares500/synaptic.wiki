The purpose of this article is to serve as an introduction to understand what Neural Networks are and how they work, without all the heavy math. If you want something more advanced with fancy equations and what not, you should check the links at the end of the article (;

So, let's start from the basics

## Neuron

Neurons are the basic unit of a neural network. In nature, neurons have a number of dendrites (inputs), a cell nucleus (processor) and an axon (output). When the neuron activates, it accumulates all its incoming inputs, and if it goes over a certain threshold it fires a signal thru the axon.. sort of. The important thing about neurons is that they can **learn**.

Artificial neurons look more like this:

*neuron j:*

![Artificial Neuron](http://i.imgur.com/d6T7K93.png "Artificial Neuron")


As you can see they have several inputs, for each input there's a weight (the weight of that specific connection). When the artificial neuron activates, it computes its state, by adding all the incoming inputs multiplied by its corresponding connection weight. But neurons always have one extra input, the **bias**, which is always 1, and has its own connection weight. This makes sure that even when all the inputs are none (all 0s) there's gonna be an activation in the neuron.

![](http://latex.codecogs.com/gif.latex?s_j%20%3D%20%5Csum_%7Bi%7D%20w_%7Bij%7D.y_%7Bi%7D)

*where y_i is all the inputs (bias included)*

After computing its state, the neuron passes it through its activation function, which normalizes the result (normally between 0-1).

![](http://latex.codecogs.com/gif.latex?y_j%20%3D%20f_j%28S_j%29)

######activation function

The activation function is usually a sigmoid function, either a [Logistic](http://en.wikipedia.org/wiki/Logistic_function) or an [Hyperbolic Tangent](http://mathworld.wolfram.com/HyperbolicTangent.html).

![Logistic](http://upload.wikimedia.org/wikipedia/commons/thumb/8/88/Logistic-curve.svg/320px-Logistic-curve.svg.png)

## Feed-forward Network

This is the simplest architecture, it consists of organizing the neurons in layers, and connecting all the neurons in one layer to all the neurons in the next one, so the output of every layer (which is the output of every neuron in that layer) becomes the input for the next layer.

![Feed-forward Network](http://i.imgur.com/3u9ORal.jpg?1)

The first layer (input layer) receives its inputs from the environment, activates, and its output serves as an input for the next layer. This process is repeated until reaching the final layer (output layer).

#### So how does a Neural Network learn?

A neural network learns by training. The algorithm used to do this is called **backpropagation**. After giving the network an input, it will produce an output, the next step is to teach the network what should have been the correct output for that input (the ideal output). The network will take this ideal output and start adjusting the weights to produce a more accurate output next time, starting from the output layer and going backwards until reaching the input layer. So next time we show that same input to the network, it's going to give an output closer to that ideal one that we trained it to output. This process is repeated for many iterations until we consider the error between the ideal output and the one output by the network to be small enough.

#### But how does the backpropagation work?

This algorithm adjusts the weights using [Gradient Descent](http://en.wikipedia.org/wiki/Gradient_descent) calculation. Let's say we make a graphic of the relationship between a certain weight and the error in the network's output:

![](http://i.imgur.com/6VZeBpn.png)

This algorithm calculates the gradient, also called the instant slope (the arrow in the image), of the actual value of the weight, and it moves it in the direction that will lead to a lower error (red dot in the image). This process is repeated for every weight in the network.

![Slope](http://latex.codecogs.com/gif.latex?slope%20%3D%20%5Cfrac%7B%5Cpartial%20E%7D%7B%5Cpartial%20w_i_j%7D)

To calculate the gradient (slope) and adjust the weights we use the Delta (δ) Rule:

#### Delta Rule

For the output layer (θ) the deltas are computed using the *injected error* (difference between the network's output and the ideal or target output).

![](http://latex.codecogs.com/gif.latex?E_%5CTheta%20%3D%20t%20-%20y_%5CTheta)

![](http://latex.codecogs.com/gif.latex?%5Cdelta%20_%5CTheta%20%3D%20E_%5CTheta%20.f%27%28s_%5CTheta%20%29)

*where f' is the derivative of the [activation function](#activation-function)*

The error is propagated backwards through the network until the input layer is reached.

Each layer uses the δs from the previously calculated layer to compute its own δ

![](http://latex.codecogs.com/gif.latex?E_j%20%3D%20%5Csum%20%5Cdelta%20_k%20w_k_j)

![](http://latex.codecogs.com/gif.latex?%5Cdelta_j%20%3D%20E_j.f%27%28S_j%29)

We use the delta to calculate the gradient of each weight:

![](http://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Cpartial%20E_j%7D%7B%5Cpartial%20w_i_j%7D%20%3D%20%5Cdelta_j%20.%20y_i)

Now we can update the weight using the backpropagation algorithm:

![](http://latex.codecogs.com/gif.latex?%5CDelta%20w_i_j%20%3D%20%5Cvarepsilon%20%5Cfrac%7B%5Cpartial%20E_j%7D%7B%5Cpartial%20w_i_j%7D)

*where ε is the learning rate*

## Recurrent Neural Networks 

Neurons in these networks have self-connections (with a fixed weight of 1) that allow them to have some sort of *short-term memory*.

![Recurrent Neural Network](http://upload.wikimedia.org/wikipedia/commons/d/dd/RecurrentLayerNeuralNetwork.png)

This extra input of the past activation gives the network some context information that helps it to produce a better output on certain tasks. This kind of networks prove to be very efficient in sequence prediction tasks, although they can't remember relevant information for many steps in the past.

#### Constant Error Carousel 

The CEC consists of self-connected neuron (we'll call it *memory cell*), with a **linear activation** function. This helps the error to persist for longer time, fixing the fading gradient problem from Recurrent Neural Networks that scaled the error on each activation due to the derivation of the squashing function, making it exponentially decrease or diverge while it **travels backwards through time and space**. That sounds *so cool*.

#### Gates

There are architectures that not only use neurons to make connections between each other, but also to regulate the information that flows through those connections, those architectures are called **second order neural networks**. 

One way to protect the memory cells from noisy inputs and injected errors is to use gates to scale the connections between the memory cell and the input/output layers:

![](http://www.willamette.edu/~gorr/classes/cs449/figs/lstm.gif)

This was how the [Long Short-Term Memory](http://en.wikipedia.org/wiki/Long_short_term_memory) network architecture started. LSTM is an architecture well-suited to learn from experience to classify, process and predict time series when there are very long time lags of unknown size between important events. 

Since its conception it has been improved with a third gate, called the Forget Gate, which regulates the memory cell's self-connection, deciding how much of the error should be memorized and when to forget, by scaling the feedback from the cell state after each time-step. This protects the state from diverging and collapsing.

LSTM has been also augmented with peephole connections from the memory cell to all of its gates, this improves their performance since they have information about the cell they are protecting. The actual LSTM architecture looks like this:

![LSTM](http://i.imgur.com/JpF65wc.png)

The math for the Recurrent and Second Order Neural Networks is a bit more complicated than the equations for the Feed-forward neural networks. I'm not going to get into that in this article, but if you are interested you should totally read [Derek Monner's paper](http://www.overcomplete.net/papers/nn2012.pdf).

## That's it

Now you are ready to start your journey to become a Neural Network master, you could start by checking Synaptic's [demos](http://github.com/cazala/synaptic#demos) and [documentation](https://github.com/cazala/synaptic/wiki#documentation), taking a look at the [source code](https://github.com/cazala/synaptic/tree/master/src), or reading this [paper](http://www.overcomplete.net/papers/nn2012.pdf).