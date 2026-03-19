# MNIST-CLASSIFICATION USING CNN & RNN

## Dataset
The MNIST database is a database of handwritten digits that is commonly used for training various image processing systems .The MNIST database is handwritten digits from 0 to 9 of 28 X 28 grayscale image 

Training dataset=60,000 and Test dataset=10,000

# Image classification using CNN

The model consist of 3 convolutional layer followed by 3 maxpool layers 

The train dataset is passed through all the 3 convolutional and maxpool layer then flatten the final output and feed to the fully connected layer to generate the output .

Then accuracy of the model is calculated on test dataset.

CNN model accuracy 98%

# Image classification using RNN

The model consist of Input ,Hidden and output layer.

Each row of the image is feed at a time with 28 features in a row and then probability of the output is calculated .

Then the accuracy of the model is calculated on test dataset

RNN model accuracy 94%

## hence we can conclude that CNN model perform better than RNN model for image classification 





