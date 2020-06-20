### COVID-19 Tracker
Presented by: <br>
Chong Wei Hong WQD180010<br>
Chua Cheok Shan WQD180096<br>

## Introduction
Coronavirus disease 2019, commonly known as COVID-19 is an infectious disease caused by severe acute respiratory syndrome coronavirus 2 (SARS-CoV-2). It was first identified in December 2019 in Wuhan, China. As of 20 June 2020, more than 8.66 million cases have been reported across 188 countries and territories, resulting in more than 460,000 deaths. Among of that, more than 4.24 million people have recovered.

There are neither vaccines nor specific antiviral treatments for COVID-19 as per World Health Organization (WHO). Current management for this disease involves the treatment of symptoms, supportive care, isolation, and experimental measures. The World Health Organization (WHO) declared the COVID-19 outbreak a public health emergency of international concern (PHEIC) on 30 January 2020 and a pandemic on 11 March 2020. Local transmission of the disease has occurred in most countries. The virus is primarily spread between people during close contact,most often via small droplets produced by coughing,sneezing, and talking. The time from exposure to onset of symptoms is typically around five days, but may range from two to fourteen days.

## Methodology 
This project have been divided into 5 milestone with different objectives which are data acquisition, data management, data processing, data interpretation and deployment. <br><br>
### **Data Acquisition (Milestone 1)**<br>
Python script is created to crawl the data from <br>
<pre>* https://google.com/covid19-map/
* Twitter API</pre>
Package used to crawl the data included <br>
* **selenium (webdriver)**
<br>Beautiful Soup is a Python library for pulling data out of HTML and XML files. It works with your favorite parser to provide idiomatic ways of navigating, searching, and modifying the parse tree.
* **bs4 (BeautifulSoup)**
<br>Selenium is an umbrella project for a range of tools and libraries that enable and support the automation of web browsers. Selenium WebDriver refers to both the language bindings and the implementations of the individual browser controlling code. <br>
<br>
This script will be triggered by window task scheduler at 8.30pm MY time at daily basis to download the latest data about COVID-19 and latest post on twitter (about COVID-19)
<br><br>

### **Data Management (Milestone 2)**<br>
In this step, the downloaded data from previous step is being stored into a data warehouse, in our case, we have chosen Hive as our data warehouse. We have setup the Apache Hadoop environment in our local PC as Hive is required to run on top of Hadoop environment. After setting up the Hadoop and Hive, we are then loading the downloaded dataset into Hive with python script. 
<pre>
1. Startup Hadoop 
2. Startup Hive server 2
3. Run python code - connect to hive and load dataset from local to HDFS as Hive table
</pre>

The package used in this milestone included 
* **pyhive (hive)**<br>
PyHive is a collection of Python DB-API and SQLAlchemy interfaces for Presto and Hive.

### **Data Processing (Milestone 3)** <br>
In this step, we will first retrieve the data stored in Hive and read it as the pandas dataframe. Then, following with some data cleaning job. The data cleaning including replacing '-' into 0 in COVID-19 google data  cleaning the emoji and punctuation in twitter post and transforming the twitter data from json format into csv with selected columns only. <br>
<pre>
COVID-19 Google
* Convert - to 0 
* Parsing columns from string to int

Twitter data
* Cleaning HTML Tags
* Cleaning URL link
* Cleaning punctuation
* Convert to lower Case
* Remove Emoji
</pre>

Package used included
* **pyhive (hive)**<br>
PyHive is a collection of Python DB-API and SQLAlchemy interfaces for Presto and Hive.
* **re**<br>
This module provides regular expression matching operations similar to those found in Perl.
* **string**<br>
Package for common string operation
* **json**<br>
Package used to parse (encode/decode) json string

### Data Presentation (Milestone4)
In this section, we visualize the cleaned data from previous step into the graphs. Also, machine learning algorithm is being used in this stage to predict the COVID-19 trends using the existing data. Moreover, sentiment analysis is being done based on the twitter data where the polarity score is being predicted and the top words related with COVID-19 post is being visualized into word cloud. 
<pre>
COVID-19
* visualise the trend of COVID-19 in each country
* Prediction on COVID-19 cases using ML 
Twitter
* Sentiment analysis
* word cloud 
</pre>

Packages used in this milestone
* **plotly**<br>
* **matplotlib**<br>
* **sklearn.model_selection(train_test_split)**<br>
* **sklearn.linear_model (LinearRegression)**<br>
* **sklearn.preprocessing (PolynomialFeatures)**<br>
* **sklearn.svm (SVR)**<br>
* **sklearn.neural_network (MLPRegressor)**<br>
* **textblob(TextBlob)**
* **wordcloud(WordCloud)**
* **nltk.corpus(stopwords)**
* **spacy.lang.en.stop_words(STOP_WORDS)**
* **gensim.parsing.preprocessing(remove_stopwords)**

### Web Deployment (Milestone 5)
The last steps of this project is to deploy the insight getting from milestone 4 in both web and mobile version. For web version, there will be two files created with flask library which included the python code and the web page (index.html). This web page will be hosted in localhost with debug mode where we need to run the python code in local when browsing for this web page. For mobile version, the visualization is presented in a dashboard using streamlit packages and host it a cloud server (Heroku-Paas). Configurations files has been inputted in the git repository.

Package used
* flask(Flask, render_template,request,jsonify)
* streamlit 

### Conclusion
In this submission, we have incorporated a few more enhancement in the project. we have leveraged the time series prediction model (ARIMA) to predict the 10 days rate of change (Case count) of the confirmed covid 19 case. Besides the model has been used for projecting the next 10 days of polarity scores of the tweets. The model was trained using China dataset as it is more initial outbreak country. The parameters of ARIMA model was optimized by minimizing the AIC value. <br>

The project will be further improved in terms of generating a better prediction by accounting more factors in such as split the data into west or east prediction model and taking into account news factors that may/may not affect the progression of the case counts.


