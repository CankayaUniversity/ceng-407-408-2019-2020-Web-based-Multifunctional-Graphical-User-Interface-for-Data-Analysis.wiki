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

### 2.1.	Development Responsibility
*  •      Different data import option
*  •	Mapping capability
*  •	Visualizations can make complex topics easy to understand.
*  •	Compare data by time intervals
*  •	Ability to obtain snapshots of data
*  •	Highly customizable and extensible
*  •	Embedding graphics into websites and applications should be easy.
*  •	Stacked graph charts are an effective way to compare and contrast data.
*  •	Scatter plots are a simple way to represent data trends.
*  •	Line charts are effective at showing trends and comparisons.
*  •	Scatter plots can show a multitude of data, especially when color-coded to show more points
*  •	Chord diagrams show relationships between groups of entries.
*  •	Dashboards can showcase numerous data visualizations side by side.
*  •	Bubble charts can showcase numerous data points simultaneously.
*  •	Multi-axis line charts are better when they're annotated (this one uses tooltips when hovering over points on the lines).
*  •	Stacked area line charts are visually striking visualizations.



## 3.	Architecture Design
In this process, during which the project report was prepared, we examined many similar applications and platforms to determine our development methods and the way we will take them. We have examined the methods of data preprocessing, data cleaning data analysis and data visualization of these applications and platforms. As a result of these investigations, we have determined the paths we want to follow. The following table shows different platforms’  techniques for doing the visualization.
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
### Data Preprocessing
The data preprocessing step is one of the most important steps. We basically prepare the dataset we will be using. We make it more useful, convenient. On this data preprocessing step, we will follow the steps as Data Cleaning, Data Transformation, Data Reduction. These are the general steps on Data Preprocessing.

### DATA CLEANING
We basically start the preprocessing first cleaning the data. While collecting data, data is not always presented to us as we want. During the collection phase, data may be missing, that is, missing values. If we do not have enough data, we can delete or ignore that tuple because we will not have a good analysis.  If we have enough data but have a small number of missing values then we can fill the gaps. On this step, we have to decide how to fill the gaps. There are certain ways. We can fill the gaps with the mean of the attribute or with the most possible value in the attribute values.

Again, the data may not be in the range we want during the collection phase. At this point, the machine may not be able to detect this. There are also certain methods to handle these kinds of data.   
### Binding method
 On sorted data, we can use this method to be able to have smooth data. The data in the attribute is divided into equal parts and each part of the dataset is handled individually.
### Regression
 To make the data smooth, it is fitted to a regression function. The regression function may be linear or non-linear. 
### DATA TRANSFORMATION
 This is another good way to prepare our data. In this step, data is transformed into appropriate forms. There are also several types of doing this step.
### Normalization
 It used to scale the data in a specific range.
Attribute Selection: sometimes it is necessary to add a new attribute except for the attribute used in the dataset. On the other hand, we may have to delete an attribute/attribute.
### Dicrezetization
 I divide the range of a continuous attribute into intervals.
### DATA REDUCTION
 Data may be repeated in a huge amount of data. This data reduction handling method, we deal with data reduction. 
Dimensionality reduction: It removes unnecessary and unimportant attributes.
After all of the data preprocessing steps, we can play with our data with better results.
We will apply certain algorithms to cluster or to classify our data. Then we can visualize the uploaded data.

### 3.1.	Classification
#### 3.1.1.	Decision Tree
The decision tree is one of the most popular machine learning algorithms. This algorithm is used for classification and regression. It is a part of Supervised Learning. A decision tree is a tree where each node represents a feature(attribute), each link(branch) represents a decision(rule) and each leaf represents an outcome(categorical or continuous value).
In this Project, the path of the data will be visualized on the tree.

Advantages:

•	Model  Interpretability is high which means it is easy to understand.
•	Model maintainability is low which means modifying the model is easy.
•	Classification for classifying an unseen record is low.

#### 3.1.2.	Random Forest
This algorithm is another algorithm of classification. This algorithm can also use both for classification and the regression kind of problems and also a supervised classification.

Advantages:
	
•	The same random forest algorithm or the random forest classifier can use for both classification and the regression task.
•	The random forest classifier will handle the missing values.
•	When we have more trees in the forest, a random forest classifier won’t overfit the model.
•	The model can do the classification for categorical values.

#### 3.1.3.	KNN
This is another classification algorithm that we are going to use. 
The aim of this study is to examine the closeness of the new individual to the k from the previous individuals.

Advantages:

•	Modifying the model is easy.
•	The model training cost is low.
•	It is easy to understand.


### 3.2.	Clustering
#### 3.2.1.	K-Means Clustering
This machine-learning algorithm is one of the simplest and popular unsupervised algorithms. The goal of this algorithm is to find groups in the data, with the number of groups represented by the variable K. The algorithm works iteratively to assign each data point to one of K groups based on the features that are provided.

Advantages:

•	The algorithm is easy to implement.
•	It scales to large data sets.
•	Adaptivity is high to new data.

#### 3.2.2.	Hierarchical Clustering
This is another clustering algorithm. It groups similar objects.
Hierarchical clustering can be performed with either a distance matrix or raw data.

### 3.3.	Regression
#### 3.3.1.	Linear Regression
Linear regression is a basic and commonly used type of predictive analysis. attempts to model the relationship between two variables by fitting a linear equation to observed data. we predict scores on one variable from the scores on a second variable. When there is only one predictor variable, the prediction method is called simple regression. Linear regression consists of finding the best-fitting straight line through the points. The best-fitting line is called a regression line.

•	The principal advantage of linear regression is its simplicity, interpretability, scientific acceptance, and widespread availability. 
•	Linear regression is the first method to use for many problems. 
•	Analysts can use linear regression together with techniques such as variable recoding, transformation, or segmentation.

#### 3.3.2.	Logistic Regression
Logistic regression is another technique borrowed by machine learning from the field of statistics. It models the probability of the default class. Logistic regression is a linear method, but the predictions are transformed using the logistic function

Advantages:

•	Logistic regression is a linear method, but the predictions are transformed using the logistic function. Logistic regression is less prone to over-fitting but it can overfit in high dimensional datasets.
•	Logistic regression is easier to implement, interpret and very efficient to train.

#### 3.3.3.	Support Vector  Machine (SVM)
The objective of the support vector machine algorithm is to find a hyperplane in N-dimensional space(N — the number of features) that distinctly classifies the data points.
To separate the two classes of data points, there are many possible hyperplanes that could be chosen. Our objective is to find a plane that has the maximum margin, i.e the maximum distance between data points of both classes. Maximizing the margin distance provides some reinforcement so that future data points can be classified with more confidence.

Advantages :
•	SVM works relatively well when there is a clear margin of separation between classes.
•	It is more effective in high dimensional spaces.
•	It is effective in cases where a number of dimensions is greater than the number of samples.
•	It is relatively memory efficient.

## 3.4.	Analysis
### 3.4.1.	Cluster
Cluster analysis is a class of techniques that are used to classify objects or cases into relative groups called clusters.  Cluster analysis is also called classification analysis or numerical taxonomy.  In cluster analysis, there is no prior information about the group or cluster membership for any of the objects. Cluster Analysis has been used in marketing for various purposes. Cluster analysis involves formulating a problem, selecting a distance measure, selecting a clustering procedure, deciding the number of clusters, interpreting the profile clusters and finally, assessing the validity of clustering.

### 3.4.2.	Time Series
Time series analysis is a statistical technique that deals with time-series data, or trend analysis.  Time series data means that data is in a series of particular time periods or intervals.  The data is considered in three types:

•	Time series data: A set of observations on the values that a variable takes at different times.
•	Cross-sectional data: Data of one or more variables, collected at the same point in time.
•	Pooled data: A combination of time series data and cross-sectional data.

#### 3.4.3.	Principal Component Analysis (PCA)
Principal component analysis (PCA) is a technique used to emphasize variation and bring out strong patterns in a dataset. It's often used to make data easy to explore and visualize and to reduce a large set of variables to a small set that still contains most of the information in the large set. Principal component analysis (PCA) is a mathematical procedure that transforms a number of (possibly) correlated variables into a (smaller) number of uncorrelated variables called principal components.

### 3.5.	Visualization
The table shows the methods that used the most stable and functional applications and platforms (BigML, Exploratory and Orage). We aim to adopt these basic methods to our Project and use them.

Visualization Methods	Interactivity Method	Extra
Scatter Plot	Creates a table showing the information on the hovered point.	When preparing data for analysis, this graph is created for each attribute.
Histogram Chart	Have a scrolling interface for the appropriate data types.	When preparing data for analysis, this graph is created for each attribute.
Pie Chart	Shows the percentage values of the pie chart by hovering.	
Area Chart 	A graph of a single variable or a graph showing the interaction of multiple variables.	
Heat Map	Presents correlation between attributes in a table supported by colors. Values can be viewed by hover.	
Decision Tree	After hover shows the path of the point.	
Box Plot	Value tables of selected points are displayed.	
Table of Visualization Methods

