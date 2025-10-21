# Self-Driving-Car
This project implements a neural network for autonomous vehicle steering angle prediction.

It is built using TensorFlow within a Jupyter notebook environment.

The core is a Convolutional Neural Network (CNN) based on NVIDIA's "PilotNet" architecture.

The model takes a 66x200x3 (height, width, channels) pre-processed image as input.

It outputs a single value representing the predicted steering angle for the vehicle.

The architecture features five convolutional layers for feature extraction from road images.

These are followed by four fully connected (dense) layers to map features to a steering command.

Dropout layers are included to prevent overfitting and improve the model's generalization.

The final output uses an atan activation function, scaled to predict angles in radians.

The dataset is loaded from a file containing image paths and corresponding steering angles.

Steering angles from the dataset are converted from degrees to radians for training.

The data is split into an 80/20 ratio for training and validation sets.

Helper functions are defined to load batches of training and validation data during the training process.

Images are pre-processed by resizing to the required 66x200 dimension and normalizing pixel values.

The project sets up the foundational framework for an end-to-end learning self-driving car model.

The next logical steps would involve defining a loss function, choosing an optimizer, and starting the model training process.
