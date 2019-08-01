# Short Name 
Create a predictive system for image classification using deep learning as a service

# Short Description
This pattern takes you through end to end process of using IBM deep learning as a service to generate predictive system for image classification. 

# Offering Type
Computer vision, Artificial Intelligence, Deep Learning

# Introduction

Computer vision usability is on the rise these days and there could be scenarios where a machine has to classify images based on their class to aid the decision making process. In this pattern, we will demonstrate a methodology to do multi class classification (with 3 classes) using Watson Studio & DLAAS. We will be using yoga postures data to identify the class given an image. This methodology can be applied to any domain and dataset which requires multiple classes of images to be classified accurately which can be extended for further analysis. Some of the advantages of computer vision are reliability, accuracy, cost reduction & wide range of applicability.

# Authors

By [Sharath Kumar RK](https://www.linkedin.com/in/sharath-kumar-52aa2562), [Manjula G Hosurmath](https://www.linkedin.com/in/manjula-g-hosurmath-0b47031)

# Code

https://github.com/IBM/create-a-predictive-system-for-image-classification-using-deep-learning-as-a-service

# Demo

  N/A

# Video

  N/A

# Overview

The use-case is to do multi class image classification using IBM technologies like Watson Studio & DLAAS using Tensorflow framework. 

We understand that, to solve this problem there's a need to use deep learning techniques to achieve state of the art results. But how? Can we automate the process of hyper parameters optimization which is the key aspect to achieve great results & use GPU's for quick computation? The answer is Yes!

IBM's Deep Learning as a Service enables organizations to overcome the common barriers to deep learning deployment: skills, standardization, and complexity. It embraces a wide array of popular open source frameworks like TensorFlow, Caffe, PyTorch and others, and offers them truly as a cloud-native service on IBM Cloud, lowering the barrier to entry for deep learning. It combines the flexibility, ease-of-use, and economics of a cloud service with the compute power of deep learning. With easy to use REST APIs, one can train deep learning models with different amounts of resources per user requirements, or budget.

When the reader has completed this code pattern, they will understand how to:

Preprocess the images to get them ready for model building.
Access images data from cloud object storage and write the predicted output to cloud object storage.
Create a step by step deep learning model (code based) which includes flexible hyper parameters to classify the images accurately.
Create experiments in Watson Studio (GUI based) for deploying state of the art models with hyper parameters optimization.
Create visualizations for better understanding of the model predictions.
Interpret the model summary and generate predictions using the test data.
Analyze the results for further processing to generate recommendations or taking informed decisions.

## Flow Diagram

![](https://github.com/IBM/create-a-predictive-system-for-image-classification-using-deep-learning-as-a-service/blob/master/doc/source/images/architecture.png)

1. User uploads images data to IBM Cloud Storage.
2. User accesses the data in Jupyter notebook.
3. User runs the baseline model notebook which has the deep learning convnets model along with tunable hyper parameters.
4. Notebook will train on the sample images from train and validation datasets and classifies the test data images using the deep learning model.
5. User can classify images into different classes using a REST client.
6. User can write the predicted output to cloud object storage in csv format which can be downloaded for further analysis.


## Included components

* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio): Analyze data using RStudio, Jupyter, and Python in a configured, collaborative environment that includes IBM value-adds, such as managed Spark.

* [IBM Watson Machine Learning](https://www.ibm.com/in-en/cloud/machine-learning): IBM Watson Machine Learning helps data scientists and developers work together to accelerate the process of moving to deployment and integrate AI into their applications.

* [IBM Deep Learning As A Service](https://www.ibm.com/blogs/watson/2018/03/deep-learning-service-ibm-makes-advanced-ai-accessible-users-everywhere/): Making Deep Learning More Accessible, and Easier to Scale.

* [IBM Cloud Object Storage](https://console.bluemix.net/catalog/services/cloud-object-storage): An IBM Cloud service that provides an unstructured cloud data store to build and deliver cost effective apps and services with high reliability and fast speed to market. This code pattern uses Cloud Object Storage.

* [Jupyter Notebooks](http://jupyter.org/): An open-source web application that allows you to create and share documents that contain live code, equations, visualizations and explanatory text.

## Featured technologies

* [Data Science](https://developer.ibm.com/code/technologies/data-science/): Systems and scientific methods to analyze structured and unstructured data in order to extract knowledge and insights.
* [Artificial Intelligence](https://www.ibm.com/in-en/services/artificial-intelligence): Create systems that accelerate, enhance, and scale the human expertise.
* [Analytics](https://developer.ibm.com/code/technologies/analytics/): Analytics delivers the value of data for the enterprise.
* [Python](https://www.python.org/): Python is a programming language that lets you work more quickly and integrate your systems more effectively.

## Blog

Computer vision is one of the buzz words in the recent times due to its wider applicability like autonomous vehicles, crowd analytics, analyze and classify medical images, recognize faces & objects as part of authentication & security to name a few. The process to enabling the computer to `see` the images is actually hard due to number of samples required for training & computational resources to support it. Computers can see what we like it to see & interpret unlike humans who can see & interpret different things simultaneously. But after it is trained, the computer can perform better than humans in some of image classifications like radiology images. In this pattern, we have tried to process images in the same way the human brain does using deep learning framework Tensorflow & IBM technologies stack by teaching and learning. Images were given labels and through models, computers have started classifying the images by those labels.

Our aim is to enable the reader to demonstrate the methodologies to create & deploy state of the art models which can be part of end to end solution. 

View the entire [Create a predictive system for image classification using deep learning as a service](https://github.com/IBM/create-a-predictive-system-for-image-classification-using-deep-learning-as-a-service/blob/master/README.md) pattern, including demos, code and more. 


# Links
* [Artificial Intelligence](https://developer.ibm.com/technologies/artificial-intelligence/)
* [Data Science](https://developer.ibm.com/code/technologies/data-science/)
* [Analytics](https://developer.ibm.com/code/technologies/analytics/)
* [Python](https://www.python.org/)
* [Jupyter Notebooks](http://jupyter.org/)
* [IBM Watson Studio](https://www.ibm.com/cloud/watson-studio)
