This project is the modified version of a project in Kaggle:
"The tutorial of deep learning on FashionMNIST dataset using Pytorch. Build a Convolutional Neural Network for predicting the classes of Dataset."
https://www.kaggle.com/code/pankajj/fashion-mnist-with-pytorch-93-accuracy

The project trains a Convolutional Neural Network (CNN) on the Fashion-MNIST dataset using PyTorch.
My goal was not to redesign the entire architecture, but to keep the original structure while applying a few small, meaningful improvements to training stability and generalization.

The original notebook had learning rate of 0.01, which can sometimes cause unstable training behavior, I reduced the learning rate to 0.001. This smaller LR leads to smoother and more stable convergence and
reduced risk of diverging gradients.
The original model included only one dropout layer before the first fully connected layer.I added an additional dropout layer before the final classifier. This provides mild regularization and reduced overfitting in the final dense layers. This change is small and does not modify the CNN block; it only improves robustness.
I added a simple Kaiming Normal initialization for convolutional connected layers, Kaiming initialization is recommended for ReLU-based networks.
Reduced batch size to 64 from 100 in the original project.
The batch size was slightly reduced from 100 to 64. Batch size 64 is a common default in PyTorch examples.
Removed test set checks inside the training loop. The original notebook evaluated the model on the test set during training.This keeps the workflow cleaner.