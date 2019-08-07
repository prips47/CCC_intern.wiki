# Application of Transfer Learning on Hand Written Digits Classification
## 1 Introduction
### 1.1 Problem Statement
The problem requires us to predict the handwritten digit of any person in just one or two samples. So with the help of transfer learning, we aim to build a universal model which can correctly output any handwritten digit written by anyone.
The problem requires us to classify a handwritten digits between 0 to 9 under the limitation of very small available dataset for training. The target dataset consists of only 20 handwritten images of digits.
### 1.2 Motivation
Machine learning and deep learning plays an important role in computer technology and artificial intelligence. With the use of deep learning and machine learning, human effort can be reduced in recognizing, learning, predictions and many more areas. Digit recognition system is the working of a machine to train itself or recognizing the digits from different sources like emails, bank cheque, papers, images, etc. and in different real-world scenarios for online handwriting recognition on computer tablets or system, recognize number plates of vehicles, processing bank cheque amounts, numeric entries in forms filled up by hand (say — tax forms) and so on.
## 2 Background
### 2.1.1 Convolutional Neural Networks
A convolutional neural network consists of an input and an output layer, as well as multiple hidden layers. The hidden layers of a CNN typically consist of a series of convolutional layers that convolve with a multiplication or other dot product. The activation function is commonly a RELU layer, and is subsequently followed by additional convolutions such as pooling layers, fully connected layers and normalization layers, referred to as hidden layers because their inputs and outputs are masked by the activation function and final convolution. The final convolution, in turn, often involves backpropagation in order to more accurately weight the end product. Mathematically, it is a sliding dot product or cross- correlation. This has significance for the indices in the matrix as it affects how weight is determined at a specific index point.
![](https://i2.wp.com/sefiks.com/wp-content/uploads/2017/11/cnn-procedure.png?resize=560%2C9999&ssl=1)

### 2.2 SVM
Support Vector Machine (SVM) is machine learning algorithm that analyzes data for classification and regression analysis. SVM is a supervised learning method that looks at data and sorts it into one of two categories. An SVM outputs a map of the sorted data with the margins between the two as far apart as possible. SVMs are used in text categorization, image classification, handwriting recognition and in the sciences. A support vector machine is also known as a support vector network (SVN). More formally, a support-vector machine constructs a hyperplane or set of hyperplanes in a high- or infinite-dimensional space, which can be used for classification, regression, or other tasks like outliers detection.
Intuitively, a good separation is achieved by the hyperplane that has the largest distance to the nearest training-data point of any class (so-called functional margin), since in general the larger the margin, the lower the generalization error of the classifier.

![](https://blog-c7ff.kxcdn.com/blog/wp-content/uploads/2017/02/Margin.png)

### 2.3 Transfer Learning
Transfer learning is a machine learning method in which a model developed for a particular task is reused as a model on another task. Transfer Learning differs from traditional Machine Learning as it is the use of pre-trained models that have been used for another task to kick start the development process on a new task or problem.

![](https://paperswithcode.com/media/tasks/transfer-learning_ZXA3KXi.jpg)

This figure shows how transfer learning is done in neural networks. Here weights of high level ConvNets are freezed and backpropagation is not done in these layers.



