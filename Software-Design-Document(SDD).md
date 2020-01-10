## Welcome to the Graphical User Interface for Data Analysis Page
# Software Design Document(SDD)
## 1. Introduction
This document is the Software Design Document for the Web-based Multifunctional Graphical User Interface for Data Analysis and Visualization-WMGUIDAV Project, briefly Web App Data Analysis and Visualization - WADAV. This system allows users to analyze their data without using any desktop application. In this document, the project will be detailed.
### 1.1 Purpose
The purpose of this Software Design Document is providing the details of project titled as Web Based Multifunctional Graphical User Interface for Data Analysis. The target audience is people who would like to visualize, interpret their data. Analysts, scientists, and engineers commonly employ this visual method of data analysis. In this project, we will create a Web-based application that is used for visualization data. Data visualization refers to techniques used to communicate insights from data through visual representation. Its main goal is to distill large datasets into visual graphics to allow for easy understanding of complex relationships within the data. By using visual elements like charts, graphs, data visualization tools provide an accessible way to see and understand trends, outliers, and patterns in data.
However, before we start to visualize the given data, since real world data is often incomplete, inconsistent, and/or lacking in certain behaviors or trends, and is likely to contain many errors, we firstly preprocess the data. Therefore, preprocessing data is one of the important aim of our project.  
## 2. Scope of Project
In this project, we aimed to present statistical and variable information units in a different and creative way by isolating them from classical schematic forms. One of the most important goals of data visualization is to make complex and confusing data normally presented in the classic format easy to understand with easy-to-understand graphical interfaces. We needed to present the data in a comprehensible way and get the right design in line with the overall objectives of the project. The content of this design covers many fields such as tools,IDEs, protocols, back-end, front-end etc. parts used in the project.
Firstly, we have decided to use Phyton as the language . Python is a powerful, dynamic programming language used in a wide range of fields. The Pandas library offers high-performance, easy-to-use data structures and data analysis features. Thus, without the need for statistical programs such as R or stata, we can do data analysis and modeling. Combined with tools and libraries such as IPython, statsmodels, and scikit-learn, a powerful data analysis environment can be achieved in terms of performance and productivity.
Secondly, The protocol can be used as Web Distributed Authoring and Versioning (WebDAV). İs a hyper text transfer (HTTP) protocol that allows you to manage files and documents stored on web servers.  With WebDAV, you can connect to the cloud environment like Google Drive, OneDrive, OwnCloud, and do a lot of things like deleting, writing, copying, moving, and you can do it using your internet browser without installing any applications.
As a storage system, we have thought of a platform where large amounts of data can be securely held, quick access to information, integrity of information, and access to multiple users simultaneously.
Instead of stacking all the data in one place, we thought of using MySQL, which stores it in different tables and databases. The control, optimization and repair of the tables are done quickly. Finally, we thought of using HTML5 and CSS3 to visualize the project (website). It has the advantages such as working together using the same database common, making it easy to use for everyone.

### 2.1.	Development Responsibility
•	Different data import option
•	Mapping capability
•	Visualizations can make complex topics easy to understand.
•	Compare data by time intervals
•	Ability to obtain snapshots of data
•	Highly customizable and extensible
•	Embedding graphics into websites and applications should be easy.
•	Stacked graph charts are an effective way to compare and contrast data.
•	Scatter plots are a simple way to represent data trends.
•	Line charts are effective at showing trends and comparisons.
•	Scatter plots can show a multitude of data, especially when color-coded to show more points
•	Chord diagrams show relationships between groups of entries.
•	Dashboards can showcase numerous data visualizations side by side.
•	Bubble charts can showcase numerous data points simultaneously.
•	Multi-axis line charts are better when they're annotated (this one uses tooltips when hovering over points on the lines).
•	Stacked area line charts are visually striking visualizations.



## 3.	Architecture Design
In this process, during which the project report was prepared, we examined many simlar applications and platforms to determine  our development methods and the way we will take. We have examined the methods of data preprocessing, data cleaning data analysis, and data visualization of these applications and platforms. As a result of these investigations, we have determined the paths we want to follow.
Sütun1	Big ML	Exploratory.io	Orange
Classification	Desigion Tree - Deepnets	Desigion Tree - Random Forest	Desigion Tree - Random Forest - kNN
Regression	Linear Regression - Logistic Regression - Deepnets	Linear Regression Logistic Regression Random Forest	Linean Regression - Logistic Regression - SVM
Analysis	Cluster Analysis - Time Series - Anomaly Detection	Correlation - Distance - Market Basket - Principal Component	Distance - ROC Analysis - Time Series - Correspondence Analysis
Clustering	K-Mean & G-Mean	K-Mean	K-Mean - Hierarchical Clustering - Louvain Clustering
Visualization	Scatter & Histogram Plot - Pie Chart - Cluster & Tree Visualization	Pivot - Table - Bar - Line - Area - Density - Scatter - Histogram - Word Cloud - Heatmap	Scatter - Histogram - Line - Box Plot - Mosaic Sieve - Venn Diagram - Pythagorean Tree
Interractivity	Create a tables by selected element for graphics.	Select the part of data, analysis & visualize the selected part.	 Instruct visualization to send out a data subset that corresponds to the selected part of visualization
User-Interface	Web - Based	Desktop Application	Desktop Application
Data Type	CSV - TSV - ZIP	CSV - Excel - JSON - Log File - SAS/SPSS/STATA	
Extras		Wilconox Test - Kruskal-Wallis Test - Chi-Square Test - Normality Test	
Table of similar applications and methods
### 3.1.	Classification
#### 3.1.1.	Decision Tree
Decision tree is one of the most popular machine learning algorithms. This algorithm is used for classification and regression. It is  a part of Supervised Learning. A decision tree is a tree where each node represents a feature(attribute), each link(branch) represents a decision(rule) and each leaf represents an outcome(categorical or continues value).
In this Project, the path of the data will be visualized on the tree.

Advantages:

•	Model  Interpretability is high which means it is easy to understand.
•	Model maintenability is low which means modifying the model is easy.
•	Classification for classifying an unseen record is low.

#### 3.1.2.	Random Forest
This algorithm is another algorithm of classification. This algorithm can also use both for classification and the regression kind of problems and also a supervised classification.

Advantages:
	
•	The same random forest algorithm or the random forest classifier can use for both classification and the regression task.
•	Random forest classifier will handle the missing values.
•	When we have more trees in the forest, random forest classifier won’t overfit the model.
•	Model can do classification for categorical values .

#### 3.1.3.	KNN
This is another classifiction algorithm that we are going to use. 
The aim of this study is to examine the closeness of the new individual to the k from the previous individuals.

Advantages:

•	Modifying the model is easy.
•	Model training cost is low.
•	It is easy to understand.


### 3.2.	Clustering
#### 3.2.1.	K-Means Clustering
This machine learning algorithm is one of the simplest and popular unsupervised algorithm. The goal of this algorithm is to find groups in the data, with the number of groups represented by the variable K. The algorithm works iteratively to assign each data point to one of K groups based on the features that are provided.

Advantages:

•	The algorithm is easy to implement.
•	It scales to large data sets.
•	Adabtivity is high to new data.

#### 3.2.2.	Hierarchical Clustering
This is an another clustering algorithm. It groups similar objects.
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
The objective of the support vector machine algorithm is to find a hyperplane in an N-dimensional space(N — the number of features) that distinctly classifies the data points.
To separate the two classes of data points, there are many possible hyperplanes that could be chosen. Our objective is to find a plane that has the maximum margin, i.e the maximum distance between data points of both classes. Maximizing the margin distance provides some reinforcement so that future data points can be classified with more confidence.

Advantages :
•	SVM works relatively well when there is clear margin of separation between classes.
•	It is more effective in high dimensional spaces.
•	It is effective in cases where number of dimensions is greater than the number of samples.
•	It is relatively memory efficient.

## 3.4.	Analysis
### 3.4.1.	Cluster
Cluster analysis is a class of techniques that are used to classify objects or cases into relative groups called clusters.  Cluster analysis is also called classification analysis or numerical taxonomy.  In cluster analysis, there is no prior information about the group or cluster membership for any of the objects. Cluster Analysis has been used in marketing for various purposes. Cluster analysis involves formulating a problem, selecting a distance measure, selecting a clustering procedure, deciding the number of clusters, interpreting the profile clusters and finally, assessing the validity of clustering.

### 3.4.2.	Time Series
Time series analysis is a statistical technique that deals with time series data, or trend analysis.  Time series data means that data is in a series of  particular time periods or intervals.  The data is considered in three types:

•	Time series data: A set of observations on the values that a variable takes at different times.
•	Cross-sectional data: Data of one or more variables, collected at the same point in time.
•	Pooled data: A combination of time series data and cross-sectional data.

#### 3.4.3.	Principal Conponent Analysis (PCA)
Principal component analysis (PCA) is a technique used to emphasize variation and bring out strong patterns in a dataset. It's often used to make data easy to explore and visualize and  to reduce a large set of variables to a small set that still contains most of the information in the large set. Principal component analysis (PCA) is a mathematical procedure that transforms a number of (possibly) correlated variables into a (smaller) number of uncorrelated variables called principal components.

### 3.5.	Visualization
The table shows the methods that used the most stable and functional applications and platforms (BigML, Exploratory and Orage). We aim to adapt these basic methods to our Project and use them.

Visualization Methods	Intteractivity Method	Extra
Scatter Plot	Creates a table showing the information of the hovered point.	When preparing data for analysis, this graph is created for each attribute.
Histogram Chart	Have a scrolling interface for the appropriate data types.	When preparing data for analysis, this graph is created for each attribute.
Pie Chart	Shows the percentage values of the pie chart by hovering.	
Area Chart 	A graph of a single variable or a graph showing the interaction of multiple variables.	
Heat Map	Presents correlation between attributes in a table supported by colors. Values can be viewed by hover.	
Desigion Tree	After hover shows the path of the point.	
Box Plot	Value tables of selected points are displayed.	
Table of Visualization Methods

