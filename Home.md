# Documentation

## Create a dataset

### How the dataset should look like

#### Split

When processing a huge dataset, it is usually split into smaller parts that are write to disk to save computer memory. This also makes it easier to randomly shuffle data when training the model or subset it based on statistics calculated in each part to keep a diverse dataset.

#### Gridded

The model used in this project is mainly based on convolutional neural networks that process one or more images covering a certain geographical space. To avoid overlapping data that would lead to using the same region twice during training session, each sub-image is extracted from the main image based on a unique regular grid used for each different product.

#### Padded

A problem encountered in models that use convolutional layers is the loss of information at the boundary of the array where the convolution cannot be performed. To deal with this problem, many solutions exist, such as padding the borders with extra columns and rows with fill values before convolution. While this allow to keep control of the size of the array throughout the process, the edges of the array are likely to be "spoiled" if filling values are chosed instead of actual data, thus propagating an error of estimation towards the center with each layer of convolution.

To avoid this, fill values are provided by extending the cropping area by a certain size equivalent to the number of pixels that will be discarded during convolutions. This number can be estimated from the equation below:

(add figure)
add the number of convolution layers, each multiplied by the ratio of the cell size of said layer and the cell size of the product

#### Aligned

When multiple "gridded" data types are used for a model, they must perfectly share the same area when interacting together (when merging data during the process or comparing two products during the evaluation for example). This means that they must share the same coordinate reference system, the same coverage (extent?) and the same resolution. Note that since this should only be true during operations between products (concatenation for example), it is acceptable to provide inputs that do not satisfy these properties initially if this is rectified by the operations. This is typically the case in this project since we use inputs that start with different resolutions and paddings but the pooling layers change the resolution and the padding is gradually eliminated with the convolutional layers.

#### Complete

Translated with www.DeepL.com/Translator (free version)