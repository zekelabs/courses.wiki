**1. Understanding Spark**
* What is Apache Spark?
* Spark Jobs and APIs
* Execution process
* Resilient Distributed Dataset
* DataFrames
* Datasets
* Catalyst Optimizer
* Project Tungsten
* Spark 2.0 architecture
* Unifying Datasets and DataFrames
* Introducing SparkSession
* Tungsten phase 2
* Structured Streaming
* Continuous applications

**2. Resilient Distributed Datasets**
* Internal workings of an RDD
* Creating RDDs
* Schema
* Reading from files
* Lambda expressions
* Global versus local scope
* Transformations
* Actions and Transformations
* Transformations
* General transformations
* Math/Statistical transformations
* Set theory/relational transformations
* Data structure-based transformations
* map function
* flatMap function
* filter function
* coalesce
* repartition
* Actions -reduce,count,collect,Caching
* Loading and saving data
* Loading data
* textFile
* wholeTextFiles
* Load from a JDBC Datasource
* Saving RDD
* Aggregations - groupByKey, reduceByKey, combineByKey, and aggregateByKey

**3. DataFrames**
* Python to RDD communications
* Catalyst Optimizer refresh
* Speeding up PySpark with DataFrames
* Creating DataFrames
* Generating our own JSON data
* Creating a DataFrame
* Creating a temporary table
* Simple DataFrame queries
* DataFrame API query
* SQL query
* Interoperating with RDDs
* Inferring the schema using reflection
* Programmatically specifying the schema
* Querying with the DataFrame API
* Number of rows
* Running filter statements
* Querying with SQL
* Number of rows
* Running filter statements using the where Clauses
* DataFrame scenario – on-time flight performance
* Preparing the source datasets
* Joining flight performance and airports
* Visualizing our flight-performance data
* Spark Dataset API

**4. Prepare Data for Modeling**
* Checking for duplicates, missing observations, and outliers
* Duplicates
* Missing observations
* Outliers
* Getting familiar with your data
* Descriptive statistics
* Correlations
* Visualization
* Histograms
* Interactions between features

**5. Introducing MLlib**
* Overview of the package
* Loading and transforming the data
* Getting to know your data
* Descriptive statistics
* Correlations
* Statistical testing
* Creating the final dataset
* Creating an RDD of LabeledPoints
* Splitting into training and testing
* Predicting infant survival
* Logistic regression in MLlib
* Selecting only the most predictable features
* Random forest in MLlib

**6. Introducing the ML Package**
* Overview of the package
* Transformer
* Estimators
* Classification
* Regression
* Clustering
* Pipeline
* Predicting the chances of infant survival with ML
* Loading the data
* Creating transformers
* Creating an estimator
* Creating a pipeline
* Fitting the model
* Evaluating the performance of the model
* Saving the model
* Parameter hyper-tuning
* Grid search
* Train-validation splitting
* Other features of PySpark ML in action
* Feature extraction
* Discretizing continuous variables
* Standardizing continuous variables
* Classification
* Clustering
* Finding clusters in the births dataset
* Regression

**7. GraphFrames ( Optional )**
* Introducing GraphFrames
* Installing GraphFrames
* Creating a library
* Preparing your flights dataset
* Building the graph
* Executing simple queries
* Determining the number of airports and trips
* Determining the longest delay in this dataset
* Determining the number of delayed versus on-time/early flights
* What flights departing Seattle are most likely to have significant delays?
* What states tend to have significant delays departing from Seattle?
* Understanding vertex degrees
* Determining the top transfer airports

**8. TensorFrames ( Optional )**
* What is Deep Learning?
* The need for neural networks and Deep Learning
* What is feature engineering?
* Bridging the data and algorithm
* What is TensorFlow?
* Installing Pip
* Installing TensorFlow
* Matrix multiplication using constants
* Matrix multiplication using placeholders
* Running the model
* Running another model
* Discussion
* Introducing TensorFrames
* TensorFrames – quick start
* Configuration and setup
* Launching a Spark cluster
* Creating a TensorFrames library
* Installing TensorFlow on your cluster
* Using TensorFlow to add a constant to an existing column
* Executing the Tensor graph
* Blockwise reducing operations example
* Building a DataFrame of vectors
* Analysing the DataFrame
* Computing elementwise sum and min of all vectors

**10. Structured Streaming**
* What is Spark Streaming?
* Why do we need Spark Streaming?
* What is the Spark Streaming application data flow?
* Simple streaming application using DStreams
* A quick primer on global aggregations
* Introducing Structured Streaming

**11. Packaging Spark Applications**
* The spark-submit command
* Command line parameters
* Deploying the app programmatically
* Configuring your SparkSession
* Creating SparkSession
* Modularizing code
* Structure of the module
* Building an egg
* User defined functions in Spark
* Submitting a job
* Monitoring execution


