Welcome to the Bike-Rentals-Prediction wiki!

[The Public Bike Sharing System](https://smartnet.niua.org/sites/default/files/webform/PBS%20Bhopal%20DPR_23%20JUNE%20(2%20files%20merged)_0.pdf)
gives a thorough understanding on the implementation of a self sustained transport system in response to the growing need to reduce traffic and pollution in a particular city of **Bhopal in India**, undergoing transition to a smart city. The project however, is regarding the data captured after such a system is implemented in a particular city and to make prediction on the number of bike riders on a particular day in a particular area, in order to optimize revenue and ridership.

## Preparing the data ##
The data comes from the [UCI Machine Learning Database](https://archive.ics.uci.edu/ml/datasets/Bike+Sharing+Dataset).This dataset has the number of riders for each hour of each day from January 1 2011 to December 31 2012. The number of riders is split between casual and registered, summed up in the cnt column. The model also tries to capture information about the factors affecting the number of riders like temperature, humidity, and windspeed.

NOTE: *Ensure you have numpy, matplotlib, pandas, and jupyter notebook installed in the python 3 environment of Anaconda.*


