# Rock, Paper, Scissors with a camera

**Play rock-paper-scissors against the computer by showing your hand. A small neural network recognises your move from a photo.**

| | |
|---|---|
| **What it does** | You show rock, paper or scissors. The model classifies the image and the computer plays its move. |
| **How** | A convolutional neural network trained with TensorFlow on the public *rock_paper_scissors* image dataset, images resized to 150×150, plus background removal to make photos look like the training data. |
| **What I learned** | A model that scores well on its dataset can still fail on real photos: lighting and background matter as much as the network. |

**Stack:** Python · TensorFlow / Keras · TensorFlow Datasets

[← Back to all projects](../README.md)
