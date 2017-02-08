Welcome to the Engineering-Data-Analysis wiki!

# Problem Statement
The updated research question we will be trying to answer as a part of this project is –   
**“Identify the best classification method for occupancy in a room based on various experimental factors viz. Temperature, Humidity, CO2 and Light?”**   
# Approach   
Following will be the probable approach for this project –    
###1. Analyze the dataset    
1.1. Summarize and learn more about the dataset    
1.2. Find correlations between various variables    
1.3. Plot and visualize the dataset    
   
###2. Apply one or more of the Classification methods viz. GLM, LDA, QDA, CART, KNN    
2.1. Decide upon significant predictors    
2.2. Use various Classification methods to find the best model and method    
   
###3. Apply advanced algorithms for better prediction    
3.1. Gain more understanding about Artificial Neural Networks, Multilayer Perceptron and Support Vector Machines algorithm 3.2. Find the application and suitability of these classification methods for the current dataset    
3.3. If these methods are unsuitable, find another neural network algorithm suitable for the current dataset
Dataset details (not the actual dataset)   

##Data Set Link We will be using dataset from UCI Machine Learning data repository -     **http://archive.ics.uci.edu/ml/datasets/Occupancy+Detection+**   

##Details about the data    
The dataset contains experimental data used for binary classification (room occupancy) from Temperature, Humidity, Light and CO2. The columns included in this dataset are:    
* date time --> Format {year-month-day} {hour: minute: second}
* Temperature --> Units - Celsius
* Relative Humidity --> Units - Percentage
* Light --> Units - Lux
* CO2 --> Units – Pats per million (ppm)
* Humidity Ratio --> Derived quantity from temperature and relative humidity, Units - kg water-vapor/kg-air
* Occupancy --> 0 or 1, 0 for not occupied, 1 for occupied status