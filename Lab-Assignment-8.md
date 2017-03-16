# Lab Assignment #8 - Report

## Question:

Write a TensorFlow program for the following Task. a. Implement SoftMax Classification for Image Dataset that is not covered in class. Report accuracy,  b.Visualizations(Tensor Board): training and testing both.        Reference:https://www.tensorflow.org/programmers_guide/reading_dataIn the Wiki Page, include a brief description of your dataset and your approach/results for this task. 

## Answer:

Input Dataset (Images): https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/tree/master/Assignment_8/Source/TensorFlow_Programming/MNIST_Generator/training-images

Converting images into MNIST dataset. The input images are about climate change awareness. Here I have chosen acid rain and global warming as my dataset.

Input Dataset (Vectors): https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/tree/master/Assignment_8/Source/TensorFlow_Programming/MNIST_SOFTMAX/MNIST_data

### Sample Conversion Code (PNG to MNIST Vectors):

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/sample_generate.png)

### Output (Conversion)

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/output_generate.png)

### Sample Training Code:

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/sample_training.png)

### Output (Training):

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/output_training.png)

### Sample Testing Code:

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/sample_test.png)

### Output (Testing):

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/output_test.png)

Using **TensorBoard** to visualize the data as histograms and graphs.

### Loss:

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/loss.png)

### Histogram:

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/histogram.png)

### Histogram (Loss):

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/histogram_loss.png)

### Histogram (Weights):

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/histogram_weights.png)

### Maximum Weight:

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/max_weight.png)

### Graph:

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/TensorFlow/graph.png)

## Question:

Develop a Cardboard App that is relevant to your own project360 Video Viewer with an additional feature such as  a.Spatial audio:  i.https://developers.google.com/vr/android/spatial-audioii.https://developers.google.com/vr/ios/ndk/reference/group/audiob.Head tracking. i.https://developers.google.com/vr/ios/ndk/reference/group/headtracking c.User input event handling. i.https://developers.google.com/vr/android/samples/treasure-hunt#handling_inputs d.Game:  i.https://developers.google.com/vr/android/samples/treasure-hunt

## Answer:
Input Dataset: https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/tree/master/Assignment_8/Source/VR_Programming/VideoApplication/app/src/main/assets

The dataset is a video which is a 360 video encoded in MP4 format. It is chosen based on our project to create climate change awareness and its short term and long term impacts towards the environment.

### Application:

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/VRApplication/Screenshot_2017-03-15-23-14-33.jpg)

Addition feature has been implemented in treasure hunt game.

* Spatial Audio
* Head Tracking
* Event Handling

Code: https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Source/VR_Programming/TreasureHunt/src/main/java/com/google/vr/sdk/samples/treasurehunt/TreasureHuntActivity.java

### Treasure hunt

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/VRApplication/Screenshot_20170315-225646.png)

![](https://github.com/sibicramesh/Big-Data-Analytics-and-Apps-Assignments-SP2017/blob/master/Assignment_8/Documentation/VRApplication/Screenshot_20170315-225828.png)

Source: https://github.com/googlevr/gvr-android-sdk