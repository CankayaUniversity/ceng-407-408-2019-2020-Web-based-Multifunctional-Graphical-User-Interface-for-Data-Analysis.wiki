# Software Requirements Specification
## 1. Introduction
This document is the software requirement specification document for the Web-based Multifunctional Graphical User Interface for Data Analysis and Visualization-WMGUIDAV Project, briefly Web App Data Analysis and Visualization - WADAV. This system allows users to analyze their data without using any desktop application. 
The graphic representation of the data, which does not make sense when examined alone, is called data visualization. Using visualization to understand the data that we have acquired more quickly is one of the best methods. In data visualization, we can interpret the patterns of our data, the correlations between them, the outliers, etc. Data visualization, which is a rapidly growing data interpretation technique in the world, is used by many people.
### 1.1 Purpose
According to the World Economic Forum, the world generates 2.5 quintillion bytes of data every single day, and 90% of all data has been generated in the last two years. When we look at the number, it is big enough and none of the people’s capabilities are enough to interpret and understand those amount of data. We can make it faster by using data visualization. We can understand that this product is very useful.  
This document describes the general concept and explains the required features of the system. It describes the interfaces, user characteristics, functionalities, and constraints of the system to make the specifications confirmed and refer to the development phase of the system.

### 1.2 What are we building?
We are building an interactive web-based data analysis system. that is useful for visualizing the data sets which are numeric. The datasets that we will be dealing with are completely numeric. Therefore, we don’t need to apply future engineering on the step of the data preprocessing. We will just focus on the general data preprocessing.

### 1.3 Scope of Project 
In this project, we aimed to present statistical and variable information units in a different and creative way by isolating them from classical schematic forms. One of the most important goals of data visualization is to make complex and confusing data normally presented in the classic format easy to understand with easy-to-understand graphical interfaces. We needed to present the data in a comprehensible way and get the right design in line with the overall objectives of the project. The content of this design covers many fields such as tools, IDEs, protocols, back-end, front-end, etc. parts used in the project.
Firstly, we have decided to use Phyton as the language. Python is a powerful, dynamic programming language used in a wide range of fields. The Pandas library offers high-performance, easy-to-use data structures, and data analysis features. Thus, without the need for statistical programs such as R or Stata, we can do data analysis and modeling. Combined with tools and libraries such as IPython, statemodels, and sci-kit-learn, a powerful data analysis environment can be achieved in terms of performance and productivity.
Secondly, the protocol can be used as Web Distributed Authoring and Versioning (WebDAV). İs a hypertext transfer (HTTP) protocol that allows you to manage files and documents stored on web servers. 
With WebDAV, you can connect to the cloud environment like Google Drive, OneDrive, OwnCloud, and do a lot of things like deleting, writing, copying, moving, and you can do it using your internet browser without installing any applications.
As a storage system, we have thought of a platform where large amounts of data can be securely held, quick access to information, the integrity of information, and access to multiple users simultaneously.
Instead of stacking all the data in one place, we thought of using MySQL, which stores it in different tables and databases. The control, optimization, and repair of the tables are done quickly.
Finally, we thought of using HTML5 and CSS3 to visualize the project (website). It has advantages such as working together using the same database common, making it easy to use for everyone.

### 1.4 Glossary
Analysis	 Detailed examination of the elements or structure of something.
Data Set	 A data source or data subset.
Data Source	 A collection of data, such as the contents of a CSV or JSON file.
Event	         A user interaction (click, hover, etc.) that triggers an action.
EU	         End-User
Visualization	 Any technique for creating images, diagrams to communicate a message.

### 1.5 Overview
WADAV is a web-based development environment that enables users of all technical skill levels to create interactive visualizations via a graphical user interface. Users upload data and decide how to visualize it on a chart or graph. As a user builds a project, he or she interacts with the visualization via a live preview. Once finished, download the graphs and report of data analysis. 

### 1.6 Development Responsibility

*	Different data import option.
*	Mapping capability.
*	On visualization, complex topics are easy to understand.
*	Compare data by time intervals.
*	Ability to obtain snapshots of data.
*	Highly customizable and extensible.
*	Embedding graphics into websites and applications should be easy.
*	In order to compare and contrast the data, it is the best to use stacked graph.
*	By using scatter plot, we can represent the data trends.
*	An effective way to show trends and comparisons is to us line charts.
*	Espacially, to show more points to color coded, scatter plots are useful to show a multitude of data.
*	Relationships between group of entities is shown by chord diagrams.
*	Using dashboards will help us numerous data visualizations edge to edge.
*	Bubble charts simultaneously, can showcase the numerous data points.
*	When multi-axis line charts are annotated, they're better.



### 1.7 Definitions, acronyms, and abbreviations
* Analysis - Detailed examination of the elements or structure of something.
* Data Set - A data source or data subset.
* Data Source - A collection of data, such as the contents of a CSV or JSON file.
* Event - A user interaction (click, hover, etc.) that triggers an action.
* EU - End-User
* Visualization - Any technique for creating images, diagrams to communicate a message.


## 2. Overall Description
The following section and subsections present an overall description of the WADAV. In particular, the product has been put into perspective through a detailed assessment of the system, user, software and hardware interfaces.
### 2.1 Product Perspective
WADAV is an interface that processes data to enable people, companies or businesses to develop or Express themselves better. It is an interface where they can simply load data, analyze and visualize the loaded data. It does not require membership, it provides fast and free use. Just load the data and select the process you want to do. 
### 2.2 User Interface
 This section describes the path a user will take after connecting to the website. After logging in to the web site, you reach the welcome page. And you can see the interface diagram of the web site below.


[User Interfaces Link](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Copy%20of%20uml.drawio#R%3Cmxfile%20pages%3D%222%22%3E%3Cdiagram%20id%3D%22WDk_cCPfT1Rbg4VeP-Tr%22%20name%3D%22Page-1%22%3E5Vtbc5s4FP41ftwMN2H7sYmT7st2s%2BN22uybYhRDi5EH5NrOr18JJEASjgmVMWU9mYl1ACG%2B852rxcS92xw%2BpnAb%2FoUDFE8cKzhM3MXEcWzPcSbszwqOhWTqgUKwTqOAn1QJltEr4kKLS3dRgDLpRIJxTKKtLFzhJEErIslgmuK9fNoLjuW7buEaaYLlCsa69GsUkLCQzpxpJf8TRetQ3Nn258WRDRQn8yfJQhjgfU3k3k%2FcuxRjUnzbHO5QzMATuBTXPZw4Wi4sRQlpc8Hj7b%2BHfz57B99avAafXpzl39b3P%2FgsP2G84w%2FMF0uOAgE6CwWbDm73YUTQcgtX7Mie6pvKQrKJ6cimX2G2LTTwEh0QventSxTHdzjGaT6Ra%2BUfKs9Iin%2Bg2pGZ8%2Bz6Pj2iP5NYIEoJOtRE%2FBk%2FIrxBJD3SU%2FhR1%2Bd4c8J5fLivtOdyUVhTnJBBzpd1OXEFKf3CUX0Hwk4LhJPgA6MqHa1imGXRSgYWHSLyjX63bgAfPdWOLNiDW2Jw5IOTSGZ4l67QeUqgQDIMHe8aoKABUCFLUQxJ9FM2pyaU%2BR0ecURXfFKdtqcoqngeflWd%2FupEUyBP5CgTEZiuEdEmypVePnZ3HrgaD5b0jkQjA6U5kdUvm0uCE6TYFhfBOFonjENU5YjKb5nRRNSVfeAHNlEQxKcMOcW7JGBm%2BzZ93mGIc1c2RKAZotfAG1UtxgzRbuHrZBDO%2BDsTGNkKKe25BlJJ1DpK%2FsVQ0v3VVxSv6OxU%2BMiC5XnCtidiirLoFT7nUzHEt8z68kcCtxOwYCDT6XYEZ0ViYAp2R4HdbYDd6pWcunsYepgQ2VjuNt860RtWQHHkgFLO%2B6sBxVEj04UDisD1TX8W4s3zLuvHlylGVabwklE5umK1SGzOqoAG0QLTaoKyNmT%2BbJdR90RrhxRBwsYJ2jMUUvw9T2QfRhycgaIsX1dWv9HZN%2BgAa%2B6vcobNDpBCmB6%2F1Qe1q9iwuiwfGXCcXlvHObBMXHWc046Os3QMKvfOOE6qe3isncaThZMLLheoLPjkuqZqqTFXaF2swKwXn2q8%2F4TH63fKOlvoxLq235kZ9Dv9JF7DyqdUjXpW93zqxvarz9ST5nVn%2FaZXgnE1YjyhbLyW6U59Ge%2BGxlmvlukMsl5XQJo15Li91usClBpKX7YxhkGZ5C4ggfTfEpGbEbPXlRXjNcSVWa%2Fs%2Fe0KeqdtQe8MOwABu3MAUjjUd8RpU9Bf2eF513d4ek2%2FRDGr14XD%2BxllO%2BqeXimpcELH9L4hDsbs%2FDxZSaDB%2Bfm9Or8WxXzfTC6ZK0Ca6b9H9MzkK5UeVcuj6nI81Y8Zb3k4bVsewpUPNLT4XUOLo5KvZcvDWGiZa1T7DH8wZwlzlLY4HXN2CJSOk9%2FSQV5sU4CYeDi9e%2F9GbgiDhobwfK5DZKsmYQ4jvf5bYLZAvGPLgrl9ESZZhTBZ52ROjiSMkvXIW%2FdytG8ic6%2BFuquXoO%2BPYx3b8CL%2BiYjXpuXfPY4Jsz1fIvmDjmPTrpto1Djmz3veRKNX1WPulnvKT6pgfuU9NG6LEvUSv9L9usmOzhJ9NTUF%2FVqiXoaPuj3uTIdmigOsscvNmYOpsV3959UvfNOHSBqLplFQdMkjRrYUrqiJR4Q9GYrRhgKSjbg6soFaHbm61hp3w4FLaW1gnZEyQzXeGRFW%2FLtllKqld45jQCWfuh3P1GYQqzlzPbku783zL7MZxNXbNIZ4b73J%2B%2B78ddry1xtWHqbxt%2BtmJpUnoOfXCsTth5QGqK12T1SJV0sDvKZe0j6Rfif%2F33VBgaVnZ712QT0TjaMO7q7%2FMC%2Bs9LybBCN1k%2BpbeS3DvDE3qTcu7pNgxLau4t2wGb%2FXctXT%2BwW6rZt60%2FQh%2FxhCUtn23LSzqAlJNSE2h2SbnfLG39k1giRQkNTjj6FXc%2BmwerG68CHV6%2Bnu%2FX8%3D%3C%2Fdiagram%3E%3Cdiagram%20id%3D%2295y0Z2IPUdWaNOxZmApc%22%20name%3D%22Page-2%22%3E7VrbcpswEP0aP7bD1diPjp2mnUmm6WSapH3pKKAYJQIxQr7l6yuBMCDhxG6DXex6%2FICW1YLOORLahZ49jpYXFCThFQkg7llGsOzZk55lmY5l9cTfCFa5xRs6uWFKUSCdSsMNeoHSaEjrDAUwrTkyQjBDSd3okziGPqvZAKVkUXd7JLh%2B1QRMoWa48QHWrXcoYGFuHVheaf8M0TQsrmz2h%2FmZCBTOciRpCAKyqJjs8549poSw%2FChajiEW4BW4PNH5r6%2FGpecOv90ZFxEzwf3PD3mwT7t0WQ%2BBwpi9b2hJ7hzgmcRr5DNC5YDZqkCRjz0Rh7MI5w722RxShjjOl%2BAB4muSIoZIzF0eCGMk4g5YnDgD%2FvOUklkcjAkW%2FXg0%2BzH7VWKMMJqKvowk3BqyCPOGyQ%2FJjGEUw%2FFaHAY3PiKMK9GM7Mftciw8Jlwq5L%2BBnLmmk88DSCLI6Ir3K6LYUgFyClh92V6UgipcwoqWCjcgJTxdRy5p4geSqR1YszXWNMIyyGEgEVuEiMGbBPji7IJP9DrKbQFnOXXgHB03x2gEri3knI4gZw%2FqyJmeDp1p7VNzrobc9wQTEIj1PITiAQEY0MDksLA6Yimj5BkW0zcmMVRmtDQBuST4HEZIG9aKCAWBuEwjRXUS22LJMdw6SwNXY8lrIMlui6R%2BR%2BU9OLS6PQ24MYWACV1zURvXlDyJ589py3t4YHUPOqrupv3CfuU91JAbxQCvUpRy6xVkIQnSUxO3pZDUsAY5DRxZbXFUJEydk7fdsK3br7xNs6PQrUV4OOj0DLAb0LnGwaHT07BblM744vcCslw4r3Sc%2BsJqNzz99ruw6knfFwEfBT5Dc7HFy5qPAqvTpsppTND3SZWeZU7IIq7lmRQmhJ7cVlxhym14cOyXqS1STRgHI1HBLaGusMPRoKt7CVvW%2BCEaH92iOVlWT05WNYRhoFV9t8GXawjQKXzNr9%2FMQwVntwHnwkYhBtmiUr23JvDlFa4J4nddVhrVzGGg8JeSGfWh7GVVir1qIK8eyFSTshwHLVCmhfWw%2F0IeekK9ozyWiK3VwY8r4uCtUhui8U7SyLF9xc85qDSUIrRn%2Fqk0VI0N9yyNLdL4zknDNI5SG7ZaiG9bG3qh4gi0seHR3nVtqIFa1kaxlTkubVjHqQ1139m2NrYoAG23GzV3240WmjL%2FJU1J7N%2Fc6g6OUnt9teCzQXtcDGBVcUuEQ7r5hl3lZbbtGa%2Fel%2Bpf7LNK6ed38L4TwdImQqXSHxWVfiOdJSKLhllaTUSH%2F5Ury3U3rGJvvPBqLcm29Arj3Wgyuj0xXtTPSNqrffBm%2BT1XPifLr%2BLs898%3D%3C%2Fdiagram%3E%3C%2Fmxfile%3E)

The welcome page will Show you instructions. According to these guidelines, you must first create a Project. After you name the Project, you have to upload the dataset that you want to examine. The system then prepares the data set for analysis and you will only have to select the visualization method you want to see. If you want to make changes in visualization methods, you can change the values you want with the interactive interface and see the results of the changes from the graphs and diagrams. After the process is completed, you can download the report and graphics for your project.

### 2.3 Software Interface
The loaded dataset is prepared for visualization. At this stage, the system applies certain analysis methods to data. Classification, Regression, Analyze and Clustering methods are prepared for data visualization.

### 2.4 Hardware Interface
 It can be accessed from all devices with CPU and operating system with Internet access.

## 3. REQUIREMENTS SPECIFICATION
### 3.1. Use Case
[Use Case Diagram Link](https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&page-id=95y0Z2IPUdWaNOxZmApc&title=Copy%20of%20uml.drawio#R%3Cmxfile%20pages%3D%222%22%3E%3Cdiagram%20id%3D%22WDk_cCPfT1Rbg4VeP-Tr%22%20name%3D%22Page-1%22%3E5Vtbc5s4FP41ftwMN2H7sYmT7st2s%2BN22uybYhRDi5EH5NrOr18JJEASjgmVMWU9mYl1ACG%2B852rxcS92xw%2BpnAb%2FoUDFE8cKzhM3MXEcWzPcSbszwqOhWTqgUKwTqOAn1QJltEr4kKLS3dRgDLpRIJxTKKtLFzhJEErIslgmuK9fNoLjuW7buEaaYLlCsa69GsUkLCQzpxpJf8TRetQ3Nn258WRDRQn8yfJQhjgfU3k3k%2FcuxRjUnzbHO5QzMATuBTXPZw4Wi4sRQlpc8Hj7b%2BHfz57B99avAafXpzl39b3P%2FgsP2G84w%2FMF0uOAgE6CwWbDm73YUTQcgtX7Mie6pvKQrKJ6cimX2G2LTTwEh0QventSxTHdzjGaT6Ra%2BUfKs9Iin%2Bg2pGZ8%2Bz6Pj2iP5NYIEoJOtRE%2FBk%2FIrxBJD3SU%2FhR1%2Bd4c8J5fLivtOdyUVhTnJBBzpd1OXEFKf3CUX0Hwk4LhJPgA6MqHa1imGXRSgYWHSLyjX63bgAfPdWOLNiDW2Jw5IOTSGZ4l67QeUqgQDIMHe8aoKABUCFLUQxJ9FM2pyaU%2BR0ecURXfFKdtqcoqngeflWd%2FupEUyBP5CgTEZiuEdEmypVePnZ3HrgaD5b0jkQjA6U5kdUvm0uCE6TYFhfBOFonjENU5YjKb5nRRNSVfeAHNlEQxKcMOcW7JGBm%2BzZ93mGIc1c2RKAZotfAG1UtxgzRbuHrZBDO%2BDsTGNkKKe25BlJJ1DpK%2FsVQ0v3VVxSv6OxU%2BMiC5XnCtidiirLoFT7nUzHEt8z68kcCtxOwYCDT6XYEZ0ViYAp2R4HdbYDd6pWcunsYepgQ2VjuNt860RtWQHHkgFLO%2B6sBxVEj04UDisD1TX8W4s3zLuvHlylGVabwklE5umK1SGzOqoAG0QLTaoKyNmT%2BbJdR90RrhxRBwsYJ2jMUUvw9T2QfRhycgaIsX1dWv9HZN%2BgAa%2B6vcobNDpBCmB6%2F1Qe1q9iwuiwfGXCcXlvHObBMXHWc046Os3QMKvfOOE6qe3isncaThZMLLheoLPjkuqZqqTFXaF2swKwXn2q8%2F4TH63fKOlvoxLq235kZ9Dv9JF7DyqdUjXpW93zqxvarz9ST5nVn%2FaZXgnE1YjyhbLyW6U59Ge%2BGxlmvlukMsl5XQJo15Li91usClBpKX7YxhkGZ5C4ggfTfEpGbEbPXlRXjNcSVWa%2Fs%2Fe0KeqdtQe8MOwABu3MAUjjUd8RpU9Bf2eF513d4ek2%2FRDGr14XD%2BxllO%2BqeXimpcELH9L4hDsbs%2FDxZSaDB%2Bfm9Or8WxXzfTC6ZK0Ca6b9H9MzkK5UeVcuj6nI81Y8Zb3k4bVsewpUPNLT4XUOLo5KvZcvDWGiZa1T7DH8wZwlzlLY4HXN2CJSOk9%2FSQV5sU4CYeDi9e%2F9GbgiDhobwfK5DZKsmYQ4jvf5bYLZAvGPLgrl9ESZZhTBZ52ROjiSMkvXIW%2FdytG8ic6%2BFuquXoO%2BPYx3b8CL%2BiYjXpuXfPY4Jsz1fIvmDjmPTrpto1Djmz3veRKNX1WPulnvKT6pgfuU9NG6LEvUSv9L9usmOzhJ9NTUF%2FVqiXoaPuj3uTIdmigOsscvNmYOpsV3959UvfNOHSBqLplFQdMkjRrYUrqiJR4Q9GYrRhgKSjbg6soFaHbm61hp3w4FLaW1gnZEyQzXeGRFW%2FLtllKqld45jQCWfuh3P1GYQqzlzPbku783zL7MZxNXbNIZ4b73J%2B%2B78ddry1xtWHqbxt%2BtmJpUnoOfXCsTth5QGqK12T1SJV0sDvKZe0j6Rfif%2F33VBgaVnZ712QT0TjaMO7q7%2FMC%2Bs9LybBCN1k%2BpbeS3DvDE3qTcu7pNgxLau4t2wGb%2FXctXT%2BwW6rZt60%2FQh%2FxhCUtn23LSzqAlJNSE2h2SbnfLG39k1giRQkNTjj6FXc%2BmwerG68CHV6%2Bnu%2FX8%3D%3C%2Fdiagram%3E%3Cdiagram%20id%3D%2295y0Z2IPUdWaNOxZmApc%22%20name%3D%22Page-2%22%3E7VrbcpswEP0aP7bD1diPrp2mnUmm6WSapH3pKCAbJQIxQo7tfH0lkMxFJLHTYIdSjx%2FQslrQOUdCuzCwp9H6lIIkPCcBxAPLCNYDezawLNOxrIH4G8Emt3iOmxsWFAXSqTBcokcojYa0LlEA04ojIwQzlFSNPolj6LOKDVBKVlW3OcHVqyZgATXDpQ%2Bwbr1GAQtz68jyCvsXiBahurI5HOdnIqCc5UjSEARkVTLZJwN7Sglh%2BVG0nkIswFO43NGH39%2BMM88df782TiNmgptfH%2FJgn%2Ffpsh0ChTF729CS3AeAlxKvic8IlQNmG4UiH3siDpcRzh3sTw%2BQMsRxPgO3EF%2BQFDFEYu5ySxgjEXfA4sQn4N8vKFnGwZRg0Y9Hs%2BfZrxRjgtFC9GUk4daQRZg3TH5IlgyjGE634jC4cY4wLkUzsh%2B37wiThFNcG65LIpGwnUISQUY33EWdtaUC5BSwhrK9KgSlXMKSlpQbkBJebCMXNPEDydQerNkaaxphGeQwkIitQsTgZQJ8cXbFJ3oV5baAs5wqcI6Om2M0AtcWck5HkLNHVeRMT4fOtA6pOVdD7keCCQjEeh5C8YAADGhg8uGyKmIpo%2BQequkbkxjWZrQ0Abkk%2BBxZSBvWiggFgbhMI0VVEttiyTHcKksjV2PJayDJboukYUflPTq2uj0NuCmFgAldc1EbF5TciedPv%2BU9PrK6Rx1Vd9N%2B4bDyHmvITWKANylKufUcspAEad%2FEbdVIaliDnAaOrLY4UglT5%2BRtN2zrDitv0%2BwodFsRHg86PQPsBnSucXTo9DTsCqVLvvg9giwXzisdfV9Y7Yan32EXVj3p%2Byrgo8Bn6EFs8bLmXGDVb6qcxgT9kFTpWeaMrOJKnklhQmjvtuI1ptyGB8dhmdoh1YRxMBEV3ALqEjscILq5kbBljZ%2Bi8dFVzdm6fHK2eRXCDNAFfM5PDgMGlSqyzkMJZ7cBZ2WjEINsUSliNYMvr3BBEB9GUWmsZw6jGn8pWVIfyl5WqdhbD%2BRVA5n1pCwHRguUaWE77L%2BQh55Q7ymPNWJbdfDjkjh4q9CGaLxOGjmUz%2Fg570satSK0Z75WGnWNjQ8sjR3S%2BPcuDYX9v64Nu16Ib1sbeqGie9owe6KNeqCWtaG2Mp3WhtUTbdT3nW1rY4cC0G67UXO%2F3ajSlHn8Z9GLW91RP7Q3rBd8ntAeFwPYlNwS4ZA%2BfcNu7WW27RnP3lfdX%2B2zCunnd%2FC2E8HSJkKp0h%2BpSr%2BRLhORRcMsrSaiw%2F%2FKleW6T6xiL7zwai3JtvQK4%2FVkNrnqGS%2F1z0jaq33wZvE9Vz4ni6%2Fi7JM%2F%3C%2Fdiagram%3E%3C%2Fmxfile%3E)
* Create Project
* Upload the data
* Analysis method
* Visualization Tools
* Interactive Interface
* Download the Report

### 3.2 Brief Description
The figure shows the interaction between the actor and the system. The users can see the visualized form of data by uploading their data. Interactive Interface provides users to visualize the graphics associated with the chosen attribute. 
The user also can choose the analysis methods supported by visualizations tools that can change the type of graphics. After all the operations are done, they can download the visualization and analysis report.