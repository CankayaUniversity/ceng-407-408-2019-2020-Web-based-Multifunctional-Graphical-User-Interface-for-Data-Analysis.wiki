## Welcome to the Graphical User Interface for Data Analysis Page
# Software Design Document(SDD)
## 1. Introduction
 This document is the Software Design Document for the Web-based Multifunctional Graphical User Interface for Data Analysis and Visualization-WMGUIDAV Project, briefly Web App Data Analysis and Visualization - WADAV. This system allows users to analyze their data without using any desktop application. In this document, the project will be detailed.
### 1.1 Purpose
 The purpose of this Software Design Document is to provide the details of the project titled Web-Based Multifunctional Graphical User Interface for Data Analysis. The target audience is people who would like to visualize, interpret their data. Analysts, scientists, and engineers commonly employ this visual method of data analysis. In this project, we will create a Web-based application that is used for visualization data. Data visualization refers to techniques used to communicate insights from data through visual representation. Its main goal is to distill large datasets into visual graphics to allow for an easy understanding of complex relationships within the data. By using visual elements like charts, graphs, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.
However, before we start to visualize the given data, since real-world data is often incomplete, inconsistent, and/or lacking in certain behaviors or trends, and is likely to contain many errors, we firstly preprocess the data. Therefore, preprocessing data is one of the important aims of our project.  
## 2. Scope of Project
 In this project, we aimed to present statistical and variable information units in a different and creative way by isolating them from classical schematic forms. One of the most important goals of data visualization is to make complex and confusing data normally presented in the classic format easy to understand with easy-to-understand graphical interfaces. We needed to present the data in a comprehensible way and get the right design in line with the overall objectives of the project. The content of this design covers many fields such as tools, IDEs, protocols, back-end, front-end, etc. parts used in the project.
Firstly, we have decided to use Phyton as the language. Python is a powerful, dynamic programming language used in a wide range of fields. The Pandas library offers high-performance, easy-to-use data structures, and data analysis features. Thus, without the need for statistical programs such as R or Stata, we can do data analysis and modeling. Combined with tools and libraries such as IPython, statsmodels, and sci-kit-learn, a powerful data analysis environment can be achieved in terms of performance and productivity.
Secondly, The protocol can be used as Web Distributed Authoring and Versioning (WebDAV). İs a hypertext transfer (HTTP) protocol that allows you to manage files and documents stored on web servers.  With WebDAV, you can connect to the cloud environment like Google Drive, OneDrive, OwnCloud, and do a lot of things like deleting, writing, copying, moving, and you can do it using your internet browser without installing any applications.
As a storage system, we have thought of a platform where large amounts of data can be securely held, quick access to information, the integrity of information, and access to multiple users simultaneously.
Instead of stacking all the data in one place, we thought of using MySQL, which stores it in different tables and databases. The control, optimization, and repair of the tables are done quickly. Finally, we thought of using HTML5 and CSS3 to visualize the project (website). It has advantages such as working together using the same database common, making it easy to use for everyone.


## 3. Architecture Design
 In this process, during which the project report was prepared, we examined many similar applications and platforms to determine our development methods and the way we will take them. We have examined the methods of data preprocessing, data cleaning data analysis and data visualization of these applications and platforms. As a result of these investigations, we have determined the paths we want to follow. 

Sütun1	Big ML	Exploratory.io	Orange
Classification	Decision Tree - Deepnets	Decision Tree - Random Forest	Decision Tree - Random Forest - KNN
Regression	Linear Regression - Logistic Regression - Deepnets	Linear Regression Logistic Regression Random Forest	Linear Regression - Logistic Regression - SVM
Analysis	Cluster Analysis - Time Series - Anomaly Detection	Correlation - Distance - Market Basket - Principal Component	Distance - ROC Analysis - Time Series - Correspondence Analysis
Clustering	K-Mean & G-Mean	K-Mean	K-Mean - Hierarchical Clustering - Louvain Clustering
Visualization	Scatter & Histogram Plot - Pie Chart - Cluster & Tree Visualization	Pivot - Table - Bar - Line - Area - Density - Scatter - Histogram - Word Cloud - Heatmap	Scatter - Histogram - Line - Box Plot - Mosaic Sieve - Venn Diagram - Pythagorean Tree
Interactivity	Create a table by selected elements for graphics.	Select the part of data, analysis & visualize the selected part.	 Instruct visualization to send out a data subset that corresponds to the selected part of the visualization
User-Interface	Web-Based	Desktop Application	Desktop Application
Data Type	CSV - TSV - ZIP	CSV - Excel - JSON - Log File - SAS/SPSS/STATA	
Extras		Wilconox Test - Kruskal-Wallis Test - Chi-Square Test - Normality Test	
Table of similar applications and methods
### 3.1 Data Preprocessing
 The data preprocessing step is one of the most important steps. We basically prepare the dataset we will be using. We make it more useful, convenient. On this data preprocessing step, we will follow the steps as Data Cleaning, Data Transformation, Data Reduction. These are the general steps on Data Preprocessing.

### 3.2 Data Cleaning
 We basically start the preprocessing first cleaning the data. While collecting data, data is not always presented to us as we want. During the collection phase, data may be missing, that is, missing values. If we do not have enough data, we can delete or ignore that tuple because we will not have a good analysis.  If we have enough data but have a small number of missing values then we can fill the gaps. On this step, we have to decide how to fill the gaps. There are certain ways. We can fill the gaps with the mean of the attribute or with the most possible value in the attribute values.

Again, the data may not be in the range we want during the collection phase. At this point, the machine may not be able to detect this. There are also certain methods to handle these kinds of data.   
#### 3.2.1 Binding method
 On sorted data, we can use this method to be able to have smooth data. The data in the attribute is divided into equal parts and each part of the dataset is handled individually.
#### 3.2.2 Regression
 To make the data smooth, it is fitted to a regression function. The regression function may be linear or non-linear. 
### 3.3 Data Transformation 
 This is another good way to prepare our data. In this step, data is transformed into appropriate forms. There are also several types of doing this step.
#### 3.3.1 Normalization
 It used to scale the data in a specific range.
Attribute Selection: sometimes it is necessary to add a new attribute except for the attribute used in the dataset. On the other hand, we may have to delete an attribute/attribute.
#### 3.3.2 Dicrezetization
 I divide the range of a continuous attribute into intervals.
### 3.4. Data Reduction
 Data may be repeated in a huge amount of data. This data reduction handling method, we deal with data reduction. 
Dimensionality reduction: It removes unnecessary and unimportant attributes.
After all of the data preprocessing steps, we can play with our data with better results.
We will apply certain algorithms to cluster or to classify our data. Then we can visualize the uploaded data.

### 3.5. Classification
#### 3.5.1. Decision Tree
 This supervised learning algorithm is one of the most used and one of the most important algorithm. On the decision tree, each node will represent the attributes of the dataset. Besides, each branch represents a rule and each of the leaves represent the our outcomes.
		The user will have the right to visualize the built tree and the path of the data will be visualized on the tree. In this Project, the path of the data will be visualized on the tree.

Advantages:

•	Model  Interpretability is high which means it is easy to understand.
•	Model maintenability is low which means modifying the model is easy.
•	Classification for classifying an unseen record is low.


#### 3.5.2. Random Forest
 This algorithm is another supervised algorithm that will be used. The algorithm can do the task of classification for categorical values.

#### 3.5.3. KNN
 This is another classifiction algorithm that we are going to use. 
The aim of this study is to examine the closeness of the new individual to the k from the previous individuals. The k-nearest neighborhood (KNN) algorithm is easy-to-implement supervised learning algorithms. Although it is used to solve both classification and regression problems, it is mostly used to solve classification problems.


Advantages:

•	Modifying the model is easy.
•	Model training cost is low.
•	It is easy to understand.

### 3.6. Clustering
#### 3.6.1. K-Means Clustering
 This machine learning algorithm is one of the simplest and popular unsupervised algorithm. The goal of this algorithm is to find groups in the data, with the number of groups represented by the variable K.

Advantages:

•	The algorithm is easy to implement.
•	It scales to large data sets.
•	Adaptivity is high to new data.

#### 3.6.2. Hierarchical Clustering
 One of the worst aspects of the knn algorithm is the difficulty of deciding on the number of clusters. On Hierarchical Clustering algorithm we don’t have to dicide the number of clusters.

### 3.7. Regression
#### 3.7.1. Linear Regression
 It is a statistical method to examine the mathematical relationship between two or more quantitative variables. When we have only one predictor variable, then we call the prediction method as simple regression. It finds the best line between the data points.This line is called as a regression line. [3]

#### 3.7.2. Logistic Regression
 Logistic regression is another technique used by machine learning. The probability of the default class is modeled by logistic regression. If the variable permission type we want to guess is categorical, we can use Logistic Regression.

#### 3.7.3. Support Vector  Machine (SVM)
 Support Vector Machines are basically used to separate the data of two classes in the most appropriate way. For this, decision boundaries or in other words, hyper planes are determined. SVMs are used in many classification problems from face recognition systems to voice analysis.


### 3.8.	Analysis
#### 3.8.1. Cluster
 Cluster analysis is the process of dividing information into groups according to certain proximity criteria. Each of these 
groups is called "cluster". Cluster analysis is briefly called “clustering”. In clustering, the similarity of the elements with clusters is high, and the similarity between clusters is less. Clustering falls from data mining techniques to descriptive models, namely unattended classification. In unattended classification, the aim is to cluster the data so that it is a cluster that was originally given and not yet classified, for meaningful subsets. Clustering is done completely according to the properties of the incoming data.

#### 3.8.2. Time Series
 Analyzing and transforming events and processes that develop over time is an important technique to understand historical effects. Implications to be obtained from events that change with time effect and marking these effects are very useful for establishing causality and meaning relationship.
•	Time series data: This kind of data is a set of data on the values that at different times, in the data set, a varible takes different values.
•	Cross-sectional data: If data is collected at the same point in time, then it is called cross-sectional data.
•	Pooled data: Both time series data and cross-sectional data are combined here.


#### 3.8.3. Principal Component Analysis (PCA)
 Principal component analysis (PCA) is the mathematical technique of explaining information in a multivariable numerical data set with fewer variables but with minimal loss of information. The information in a data set is explained by the total variability here. PCA reduces dimensionality in large datasets. Based on the spectral analysis methods of symmetric matrices, PCA requires users to have advanced knowledge of mathematics, statistics and linear algebra.

PCA generally consists of 5 basic steps:
1.	Prepare the data.
2.	Create the Covariance / Korel final matrix. Both are the same in scaled data.
3.	Calculate the eigenvalue and eigenvectors of the covariance / Korean final matrix.
4.	Select Principal Components. Eigenvalues are sorted from large to small and there are corresponding eigenvectors.
5.	Calculate the new dataset.

### 3.9.	Visualization
The table shows the methods that used the most stable and functional applications and platforms (BigML, Exploratory and Orage). We aim to adapt these basic methods to our Project and use them.

Visualization Methods	Interactivity Method	Extra
Scatter Plot	Creates a table showing the information on the hovered point.	When preparing data for analysis, this graph is created for each attribute.
Histogram Chart	Have a scrolling interface for the appropriate data types.	When preparing data for analysis, this graph is created for each attribute.
Pie Chart	Shows the percentage values of the pie chart by hovering.	
Area Chart 	A graph of a single variable or a graph showing the interaction of multiple variables.	
Heat Map	Presents correlation between attributes in a table supported by colors. Values can be viewed by hover.	
Decision Tree	After hover shows the path of the point.	
Box Plot	Value tables of selected points are displayed.	
Table of Visualization Methods

## 4.	Interactivity
On this step, users will be able to use the interactivity. They will be able to select a time interval if the data has a relationship between time. If there is an index, they can choose index interval. 
The user also will be able to select a part of the data types that has high value of correlations.


Referances


[1]Dataaspirant. (2020). How the random forest algorithm works in machine learning. [online] Available at: https://dataaspirant.com/2017/05/22/random-forest- algorithm-machine-learing/ [Accessed 10 Jan. 2020].

[2]Trevino, A. (2020). Introduction to K-means Clustering. [online] Blogs.oracle.com. Available at: https://blogs.oracle.com/datascience/introduction-to-k- means-clustering [Accessed 10 Jan. 2020].

            [3]Onlinestatbook.com. (2020). Introduction to Linear Regression. [online] Available
at: http://onlinestatbook.com/2/regression/intro.html [Accessed 10 Jan. 2020].



