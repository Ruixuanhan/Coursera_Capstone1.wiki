# 1. Introduction
## 1.1 Background 

With China's economic development, more and more people choose overseas investment and immigration. In recent years, due to the rapid increase in the number of Chinese immigration applicants, some popular countries have raised immigration thresholds and tightened immigration policies. As more and more countries launch projects to attract immigrants, the destinations of overseas Chinese immigrants will become more diversified, including some South American and African countries, which will gradually enter people's field of vision. The experience of living in many new countries and cities is very scarce, and the cost may also very high. Therefore, it is particularly important to obtain some suggestions based on data science.

## 1.2 Problem 
Cities with larger GDPs will generally have greater economic opportunities and higher standards of living, which is the first important factor for immigration that should be considered. In this project, the living environment analysis of the top 50 cities in GDP was chosen to compare and cluster. Through the collection of living environment data in the entertainment, nature, sports, historical attractions, and culture, the world's most suitable cities for a living are selected to provide references for those planning to emigrate. 

## 1.3 Interest
The main audience of this project should be the individuals planning to immigrate or relocate abroad and immigration agencies. The results may also interest the individuals and companies planning to invest, cooperate or travel internationally.  
 
# 2. Data acquisition and cleaning
## 2.1 Data sources
For this project the following data were used:

* World Cities Database (Basic update in 2020).  Data source: [World-Cities](https://simplemaps.com/data/world-cities)
![](https://github.com/Ruixuanhan/Coursera_Capstone1/raw/main/World%20Cities%20Database%20(Basic).png)
  Description: The World Cities Database contains cities' population, latitude, and longitude 
* 150 richest cities in the world by GDP in 2020. Data source: [150 Richest Cities](http://www.citymayors.com/statistics/richest-cities-2020.html)
 ![](https://github.com/Ruixuanhan/Coursera_Capstone1/raw/main/150%20richest%20cities.png)
  Description: The GDP top 50 city list with GDP was obtained from this source. The coordinator of each city was obtained from the world cities database which was used to explore the city. 
* Data source : Fousquare API

  Description: By using this API we will get 100 venues in each city.
## 2.2 Data cleaning
The data of the World Cities Database was downloaded from the website and then upload to the GitHub repository. The data of the 150 richest cities in the world by GDP in 2020 was scraped from the website. I decided to only use the data of the top 50 cities in GDP, which have more attraction for the main audience.

The latitude and longitude of those 50 cities were obtained by combining the data with the World Cities Database. There are several problems with the dataset.
First, some city names in the data of the richest 50 cities do not match with those in the World Cities Database.  The city names in the richest city dataframe were modified manually to match.
 Second, the cities were identified by their names. However, there were different cities with the same names, which cause get several different coordinators for one city. Since the World cities database was sorted by the population, and top GDP always comes from the big cities. The first coordinator of the city was considered the correct one. Therefore, cities with duplicate names just keep the first data and remove the rest duplicated.
After cleaning, my master data which has the main components City, Country, Latitude, Longitude, GDP, Population and the Est annual growth rate 2005-2020 of the top 50 cities.


# 2.Methodology
As a database, I used the GitHub repository in my study. My master data has the main components city, country, latitude, and longitude, population, GDP, Latitude, and Longitude information of the city.