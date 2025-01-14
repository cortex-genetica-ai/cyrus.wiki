_**Keras Applications**_

**Xception**

Uses depthwise separable convolutions for efficient computation. Delivers high accuracy with fewer parameters compared to VGG models.

**VGG16 and VGG19**

A Simple and deep architecture with 16 or 19 layers. Both are easy to understand and implement, provide a good baseline for classification, and provide high computational costs due to the large number of parameters. Ideal for baseline comparisons and image classification tasks.

**ResNet Family**

ResNet50, ResNet101, ResNet152, ResNet50V2, ResNet101V2, ResNet152V2

ResNet models introduced the concept of residual connections to mitigate the vanishing gradient problem and allow the training of very deep networks.

ResNet50, ResNet101, ResNet152: Networks with 50, 101, or 152 layers.

ResNet50V2, ResNet101V2, ResNet152V2: Improved variants of ResNet with modifications in preactivation and identity mappings for better performance.

ResNets are excellent for deep architectures, offering a good tradeoff between depth and efficiency in image classification, object detection, and transfer learning.

**InceptionV3**

It is designed to optimize computational efficiency by using parallel multiscale convolutions, enhance efficiency with factorised convolutions, and provide high accuracy, efficiency, and robustness for diverse datasets.  

**InceptionResNetV2**

It is also designed to optimize computational efficiency by using parallel multiscale convolutions.
InceptionResNetV2: Combines Inception modules with residual connections for deeper and more accurate models. It provides high accuracy, efficiency, and robustness for diverse datasets and is ideal for image classification, transfer learning, and feature extraction.

**MobileNet**

Lightweight models optimized for mobile and edge devices.

It uses depthwise separable convolutions and is very good for low memory and computational requirements. It is also ideal for edge computing, mobile applications, and low-power devices.

**MobileNetV2**

Adds inverted residuals and linear bottlenecks for better performance.

It is very good for applications with low memory and computational requirements, such as edge computing, mobile applications, and low-power devices.

**DenseNet Family**

DenseNet121, DenseNet169, DenseNet201

These introduce dense connectivity, where each layer is connected to every other layer. This helps reduce vanishing gradients and improve feature reuse.

DenseNet121, DenseNet169, DenseNet201: Differ based on the number of layers.

Highly parameter efficient, good accuracy.  

Image classification, transfer learning, feature extraction.

**NASNetMobile**

(Neural Architecture Search Network) It uses reinforcement learning to search for the best convolutional cell structure.

A NASNetMobile is optimized for mobile and embedded devices.

**NASNetLarge**

(Neural Architecture Search Network). It uses reinforcement learning to search for the best convolutional cell structure.

NASNetLarge is optimized for high-performance tasks on powerful hardware and for advanced classification and detection tasks.

_**Hub Layers**_

**Hub**

Refers to the integration of models or modules from TensorFlow Hub, a repository of pre-trained models.  

Transfer learning with models like BERT, ResNet, or MobileNet.  

_**Core Layers**_

Core layers are the building blocks of a neural network, offering fundamental operations like fully connected layers, regularization, and reshaping.

**ActivityRegularization**

Adds regularization (like L1/L2 penalties) to the network’s output during training.  

Penalize certain output patterns or behaviors.  

**BatchNormalization**

Normalizes activations of the previous layer for each mini-batch to stabilize and speed up training. 
 
Usage: Deep networks to reduce internal covariate shift.  

**Dense**

A fully connected layer where each neuron connects to every neuron in the previous layer.  

It is a standard building block for feedforward networks.  

**Dropout**

Randomly set a fraction of input units to 0 during training to prevent overfitting.  

Leveraged for regularization in dense and convolutional networks. 
 
**Embedding**

Turns integer-encoded categories into dense vectors of fixed size.  

NLP tasks for word embeddings.  

**Flatten**

Converts multi-dimensional tensors to 1D for dense layers.  

Used to transition from convolutional layers to fully connected layers.  

**Lambda**

Wraps custom operations as layers.  

For integrating custom computations into the model.  

**Masking**

Masks certain time steps in a sequence for models like RNNs.  

Leveraged for time-series and sequence data where padding needs to be ignored.  

**Permute**

Permutes the dimensions of input tensors.  

Used to rearrange dimensions for compatibility or experimentation.  

**RepeatVector**

Repeats a 1D tensor multiple times along a new dimension.  

Used to transition between dense layers and RNNs or sequence models.  

**Reshape**

Reshape tensors to a specified shape without changing their data.  

Used to prepare data for specific layers like convolutional or recurrent.  These layers combine inputs from multiple sources in specific ways.

**Add**

Element-wise addition of two inputs.  

**Average**

Element-wise, the average of two or more inputs.  

**Concatenate**

Concatenates inputs along a specified axis. 
 
**Dot**

Computes the dot product between two inputs.  

**Maximum**

Element-wise, maximum of two inputs.  

**Minimum**

Computes the element-wise minimum of two or more inputs.

It is useful when you need to find the smallest values across inputs for each element.

**Multiply**

Computes the element-wise product of two or more inputs.

Often used for scaling one input by another, such as attention mechanisms or element-wise feature interactions.

**Subtract**

Computes the element-wise difference between two inputs (input_a - input_b).

Useful in contrastive models or when calculating differences between feature sets.

_**Activation Layers**_

Activation Layers in Keras define the transformation applied to the outputs of a given layer, helping the model capture non-linear relationships.

**ELU (Exponential Linear Unit)**

It smoothly transitions for negative values, avoids dead neurons (unlike ReLU), and outputs closer to 0, which can speed up learning.

Ideal for networks requiring fast convergence or networks requiring smooth learning curves.

**LeakyReLU (Leaky Rectified Linear Unit)**

Allows a small gradient for alternative to ReLU for deep networks to ensure some gradient flow for negative inputs.

Best for deep networks with sparse activations

**PReLU (Parametric Rectified Linear Unit)**

Similar to LeakyReLU but allows the slope 

It is best for complex networks where adaptability in activation functions improves performance.

**ReLU (Rectified Linear Unit)**

It is simple, efficient, and effective in many scenarios. However, it can suffer from the dying ReLU problem, where neurons get stuck outputting 0.

Default activation for many architectures.

Converts raw scores into probabilities that sum to 1, often used in the output layer for multi-class classification.

It is also the final activation layer for classification tasks.

**ThresholdedReLU**

Similar to ReLU, it introduces a threshold, effectively setting values below it to 0.

It is best used for specialized use cases where you want stronger suppression of small values.


_**Convolutional Layers**_

They are used to process and learn spatial hierarchies in data like images, videos, and sequences. 

**Conv1D**

Applies 1D convolution along one spatial dimension.

Typically used for text, time-series, or sequential data.

**Conv2D**

Applies 2D convolution across height and width (spatial dimensions).

Used for image data processing.

**Conv2DTranspose**

A “deconvolution” or transpose convolution layer that performs upsampling.

For image generation, upsampling in segmentation networks.

**Conv3D**

Applies 3D convolution across three spatial dimensions (depth, height, width).

Typically used for video processing, volumetric data like CT scans.

**Conv3DTranspose**

A 3D transpose convolution layer for upsampling in volumetric data.

Used for video generation and 3D segmentation tasks.

**Cropping1D**

Crops 1D data along the spatial dimension.

Used for sequence models needing specific spatial input trimming.

**Cropping2D**

Crops 2D data (height and width).

Used for trimming spatial dimensions in images.

**Cropping3D**

Operation: Crops 3D data along depth, height, and width.

Used for removing unwanted edges in volumetric data.

**DepthwiseConv2D**

Performs separate convolutions for each input channel, followed by a pointwise convolution.

Used for Mobile and lightweight networks like MobileNet.

**SeparableConv1D**

Factorizes 1D convolution into depthwise and pointwise steps.

Used for efficient sequence processing.

**SeparableConv2D**

Factorizes 2D convolution into depthwise and pointwise steps.

Used for lightweight alternatives to Conv2D.

**UpSampling1D**

Upsamples 1D data by repeating values along the spatial dimension.

It is best used for sequence models requiring an increase in resolution.

**UpSampling2D**

Operation: Upsamples 2D data (images) by repeating pixels.

For image generation, super-resolution tasks.

**UpSampling3D**

Operation: Upsamples 3D data (volumetric) by repeating along depth, height, and width.

For 3D super-resolution, volumetric reconstruction.

**ZeroPadding1D**

Pads 1D tensors with zeros.

Used to ensure compatibility in sequence models.

**ZeroPadding2D**

Pads 2D tensors (images) with zeros.

Typically used for spatial alignment in image models.

**ZeroPadding3D**

Pads 3D tensors (volumes) with zeros.

Used for volumetric data processing.

_**Locally Connected Layers **_

They are similar to convolutional layers, but unlike convolutional layers, they do not share weights across spatial locations. Each spatial position has its own set of learnable weights, making them useful for tasks where spatial invariance is not desirable.

**LocallyConnected1D**

Applies a 1D locally connected operation to the input, with unique weights for each position.

Used for sequence data where spatial relationships vary locally (e.g., time series with unique localized patterns).


**LocallyConnected2D**

Applies a 2D locally connected operation to the input, with unique weights for each spatial location.

It is typically used for Image data where spatial relationships vary locally, such as detecting features that differ in specific regions of the image.


_**Noise Layers **_

They are used to add randomness to a model during training. This regularization helps prevent overfitting and makes the model more robust to variations in data. Here’s a detailed look at the noise layers you mentioned:

**AlphaDropout**

Randomly set a fraction of inputs to 0 during training, similar to Dropout, but is designed to maintain the self-normalising properties of SELU (Scaled Exponential Linear Unit) activations.

Scales and shift inputs during training preserve the mean and variance of the activations, which is crucial for SELU activations to perform well.

Used for neural networks with SELU activations, typically in self-normalizing architectures.


**GaussianDropout**

Multiplies the inputs by random noise sampled from a Gaussian distribution with a mean of 1 and variance of rate/(1−rate)\text{rate} / (1 - \text{rate})rate/(1−rate)

Regularizes the network by introducing multiplicative noise instead of setting inputs to 0.

Used for situations where Gaussian noise fits the problem better than standard dropout.

**GaussianNoise**

Adds random noise sampled from a Gaussian distribution with a mean of 0 and a specified standard deviation.

Injects additive noise to the inputs during training, improving the model’s robustness.

Used for augmenting data to improve generalization, particularly in cases where the data is noisy (e.g., sensor data).

_**Pooling layers **_

It is a type of operation commonly used in convolutional neural networks (CNNs) to reduce the spatial dimensions of feature maps, making computations more efficient and reducing the risk of overfitting. Here's an explanation of the pooling types listed:

**Average Pooling**

Computes the average value of elements in the defined pool region (e.g., a 2x2 window).

Smoother dimensionality reduction by preserving average feature values.

AveragePooling1D - for 1D data (e.g., time-series, sequences) & operates over temporal dimensions.

AveragePooling2D - for 2D data (e.g., images) & operates over spatial dimensions (height & width).

AveragePooling3D - dor 3D data (e.g., volumetric or video data) & operates over 3D regions (height, width, depth).

Global Average Pooling - GlobalAveragePooling1D, 2D, 3D. It averages over all spatial dimensions, reducing the feature map to a single value per channel.

**Max Pooling**

Computes the maximum value in the pool region.

Captures prominent features like edges or activations.

MaxPooling1D - for 1D data.

MaxPooling2D – for 2D data.

MaxPooling3D – for 3D data.

Regular pooling operates on fixed window sizes, while global pooling considers the entire spatial extent.

AveragePooling: Better for capturing general feature distribution. Whereas MaxPooling focuses on dominant features.


_**Recurrent Layers **_

Recurrent layers are specialized neural network layers designed for sequential data processing, such as time series, text, or audio. Here's an overview of the recurrent layers and cells listed:

**Standard Recurrent Layers**

These layers are used to process sequences by maintaining a hidden state across time steps.

**LSTM (Long Short-Term Memory)** 

Addresses the vanishing gradient problem. 

It uses a gating mechanism (input, forget, and output gates) to regulate the flow of information.

Suitable for long-range dependencies in sequences.

**GRU (Gated Recurrent Unit)**

A simpler alternative to LSTM with fewer parameters.

Combines the forget and input gates into an update gate.

It is faster to train and often performs similarly to LSTM.

**SimpleRNN**

A basic recurrent neural network layer.

Can quickly suffer from vanishing/exploding gradients in long sequences.

Mainly used for short sequence tasks.


_**Recurrent Cells**_

Recurrent cells are the building blocks of recurrent layers, defining the calculations at a single time step.

**LSTMCell**

Implements the computations for one time step of an LSTM.

Typically wrapped inside the LSTM layer for full sequence processing.

**GRUCell**

Implements one-time step of a GRU.

Used within the GRU layer.

**SimpleRNNCell**

Implements one-time step of a basic RNN.

Used within the SimpleRNN layer.


_**Advanced Variants**_

These are specialised or hardware-optimized versions of recurrent layers.

**ConvLSTM2D**

Combines convolutional layers with LSTM to process spatiotemporal data (e.g., video).

Uses convolutional operations for input-to-state and state-to-state transitions.

**ConvLSTM2DCell**

Implements a single time step of ConvLSTM2D.

Often used in custom RNN implementations.

**RNN**

A generic recurrent layer that can use any recurrent cell (e.g., SimpleRNNCell, GRUCell, or LSTMCell).

**CuDNNLSTM / CuDNNGRU**

NVIDIA's CuDNN library provides GPU-accelerated versions of LSTM and GRU layers.

Significantly faster than standard implementations, but only available on GPUs.

Not compatible with all configurations (e.g., custom initializers).


_**Spatial Dropout Layers**_

Spatial Dropout is a regularization technique designed to prevent overfitting in convolutional neural networks by randomly dropping entire feature maps (rather than individual neurons). This approach ensures that adjacent pixels, which often have strong correlations, are treated together.

**SpatialDropout1D**

Used with 1D data (e.g., sequences or time series).

Drops entire 1D feature channels across the temporal dimension.

Useful for models processing text, audio, or temporal signals.

**SpatialDropout2D**

Used with 2D data (e.g., images).

Drops entire 2D feature maps.

It helps maintain spatial correlations in image-based tasks.

**SpatialDropout3D**

Used with 3D data (e.g., video or volumetric data).

Drops entire 3D feature volumes.

Suitable for tasks involving spatiotemporal data.

**Autoencoder**

A type of neural network used for unsupervised learning.

Encodes input data into a lower-dimensional latent space (bottleneck) and reconstructs the original data from it.

Latent Space: The reduced-dimensional representation capturing essential features of the input.


**Conditional Random Field (CRF)**

CRF is often integrated with deep learning models for structured prediction tasks, such as:

Sequence Labeling: Named Entity Recognition (NER) or Part-of-Speech (POS) tagging.

Image Segmentation: Refining pixel-level predictions.

**Temporal Convolutional Network (TCN)**

A sequence modeling architecture using convolutional layers instead of recurrent layers (like RNNs or LSTMs).

Ensures causality (future information is not used to predict past data) by using dilated convolutions.

**Variational Autoencoder (VAE)**

A type of autoencoder where the latent space is treated as a probabilistic distribution rather than a fixed encoding.

The model learns a mean and variance for the latent representation, enabling:

Sampling: Generate new data by sampling from the latent space.

Interpretable Latent Space: Captures meaningful representations of input data.






[Back to ToC](https://github.com/cortex-genetica-ai/cyrus/wiki/Cortex-Cognitive-Platform-User-Guide)







