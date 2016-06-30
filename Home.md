# Artificial Neural Network (ANN)
This project aims to implement a general purpose converging ANN in C++. It serves mostly as a hobby project and is heavily inspired by other machine learning/Neural Network tools such as WEKA and SciKit. If you are looking for a complete and well supported library, I recommend you look at those resources.
# Functionality

## Currently working
This program currently has the following features:
* Single threaded ANNs
* Instances ( See Instances sub section )
* Basic csv file reading and conversion to Instances

## In the works
* Shell program 

## Future plans
* Training evaluation (accuracy and f1 measure )
* Save networks
* Performance monitor
* Multi threaded ANNs
* Improved file reading
* Data Normalization and additional data preprocessing features
* Improved Neuron weight initialization
* Activation function customization
* Port to OpenCL?

# Getting Started
Currently the main.cpp file is not implemented. Instead, the tester.cpp file serves as the main. If you are implementing this on windows, ensure that you do not import the main.cpp or comment it out. On UNIX based systems simply enter the following command in the project directory. 
`make test`
This should make several object files and an executable file called testAnn. To run this file, simply enter this command.
`.\testAnn`
This should run all the tester functions seen in tester.cpp. Currently that involves several helper/utility functions for the neuron and ANN, testing random activations and training, reading files, and a few test cases such as XOR and the Iris data set. If you would like to create your own network you can do so by editing the main function in the tester.cpp or you can edit the main.cpp and just run "make" with no arguments. (Make sure to edit main.cpp to have all necessary imports ).

## Main Classes
### Neurons
These are the building blocks to the ANNs. They simply hold a vector of weights that are multiplied by their inputs. The result of these multiplications are sent to an activation function. This class may be deprecated in a far future when matrix representations are used in OpenCL.
### ANN
This is the meat of program. An instance of an ANN is a network which should be created to fit the input/output requirements of your dataset. Currently, the ANN only works on doubles and its outputs are only between the range 0 and 1. Input data can be sent as vectors of doubles, but it is advised you wrap the data in an Instance type.
### Instances
Instances are simply wrappers to input data for the ANN. They can be for testing, training, or general use. Ideally, input data should be formatted to instances since they will allow for the easy display of feature and output class names with little overhead or manual coding.
# Other notes
This is an open project and I encourage others to build upon it. Although if you wish to commercialize it please ask for permission. If you would like to become a contributor or have comments/questions, shoot me an email at urs.evora@gmail.com .  
 

