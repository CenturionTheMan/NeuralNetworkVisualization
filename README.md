# Introduction

<img width="800" height="630" alt="animation" src="https://github.com/user-attachments/assets/8dc49577-f738-4282-a1c0-33e00f044243" />

The NeuralNetworkVisualization project is a desktop application designed to visualize,
step by step, how a neural network learns and makes predictions.
The user builds their own network, then watches every stage of its work -
from passing the data forward through the layers,
through calculating the error, to updating the weights during backpropagation.

The project was created as part of a university course on neural networks.
Its goal is to make the inner workings of a neural network easy to see and understand,
instead of treating it as a black box.

The network is trained to recognize handwritten digits (0-9) from the
[digits dataset](https://scikit-learn.org/stable/datasets/toy_dataset.html#digits-dataset)
included in scikit-learn. Each digit is an 8×8 pixel image.

The neural network is implemented from scratch using only NumPy, and uses:

- ReLU activation in the hidden layers
- softmax activation in the output layer
- cross-entropy as the error function
- backpropagation with gradient descent

# Project structure

```
NeuralNetworkVisualization/
├── src/
│   ├── main.py                 # Entry point: opens the configurator window
│   ├── configuratorWindow.py   # Window for building the network structure
│   ├── animationWindow.py      # Window with the network visualization and controls
│   ├── neural_network.py       # Neural network implemented step by step (NumPy)
│   ├── digits_manager.py       # Loads and prepares the digits dataset
│   ├── style.py                # Colors and styles of the interface
│   └── test.ipynb              # Accuracy tests of the network
├── test_res/                   # Results of the accuracy tests
└── requirements.txt
```

# User guide

### Installation

To run the application, the user needs Python 3.10 or newer with Tkinter
(included in most Python installations).
The application can be launched with the following commands:

```bash
git clone https://github.com/CenturionTheMan/NeuralNetworkVisualization.git
cd NeuralNetworkVisualization
pip install -r requirements.txt
cd src
python main.py
```

### Configurator window

Upon launching the application, the configurator window appears. Using it, the user can design the structure of the network:

- the input layer has a fixed size of 64 neurons (one for each pixel of the image)
- the output layer has a fixed size of 10 neurons (one for each digit)
- hidden layers can be added and removed freely, each with 1 to 32 neurons

After pressing the **Run animation** button, the network is created and the animation window opens.

### Animation window

The animation window, shown at the top of this page, displays the whole network - neurons, connections and their current values.
On the right side, the user can see the current sample (the digit image)
and the controls for training and testing.

In the training section, the user can:

- **Training Step** - perform a single step of training
  (one layer forward, the error calculation, or one layer backward)
- **Train Epoch** - train the network on the whole training set once
- **Train Full** - train the network for all 10 epochs
- **Reset Network** - start again with new random weights

During training, the window shows the current state of the network,
the epoch number and the number of processed samples.

In the testing section, the **Predict Step** button passes a test sample through the trained network
layer by layer, so the user can see how the network reaches its answer.

The visualization can be explored with the mouse and keyboard:

- hovering over a neuron highlights its connections
- clicking a neuron selects it and shows only its connections with their weights
- dragging with the left mouse button moves the view
- the `→` (right arrow) key performs the next training or prediction step

# Results

To check that the network works correctly, it was trained 100 times with a structure of
64-32-10 neurons, a learning rate of 0.01 and 10 epochs.
After every epoch, the accuracy was measured on the test set (20% of the data).

<img width="800" height="450" alt="const-vs-squared" src="https://github.com/user-attachments/assets/b0ad89e0-4195-4619-9203-f5d2b812a198" />


| Epoch | Median accuracy |
|-------|-----------------|
| 1     | 72.2%           |
| 2     | 88.3%           |
| 5     | 93.6%           |
| 10    | 95.3%           |

The network reaches over 95% accuracy after 10 epochs.

# License

The project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
