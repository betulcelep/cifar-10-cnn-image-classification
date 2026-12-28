# CIFAR-10 Image Classification with a CNN

Classification of small colour images into ten categories with a convolutional neural network built from scratch in Keras, using the [CIFAR-10 dataset](https://www.cs.toronto.edu/~kriz/cifar.html) (60,000 images of 32×32 pixels: 50,000 for training and 10,000 for testing).

## Approach
- Data loaded directly from `tensorflow.keras.datasets`, pixel values scaled to 0–1.
- **CNN:** three convolution and max-pooling blocks (32, 64 and 128 filters), a dense layer with dropout and a softmax output.
- Trained for 15 epochs with the Adam optimizer.

## Results
| | Accuracy | Loss |
|---|---|---|
| Training | 86.2% | 0.39 |
| Test | 73.4% | 0.93 |

The model performed best on vehicles: automobile (F1 0.86), ship (0.84) and truck (0.81). Animals were harder, especially cat (0.56), dog (0.61) and bird (0.62).

**Limitations:** the model overfits, and its test loss stopped improving after epoch 8. The test images were also used to follow training. Data augmentation, a deeper network or transfer learning could improve the results.

## Files
- `CIFAR10_Image_Classification.ipynb` – full notebook

## Tools
Python · TensorFlow / Keras · scikit-learn · Matplotlib · Google Colab (GPU)

---
Part of my [data science portfolio](https://betulcelep.github.io/#data-science), completed during the *Mastering Applied Data Science with Deep Learning* programme.
