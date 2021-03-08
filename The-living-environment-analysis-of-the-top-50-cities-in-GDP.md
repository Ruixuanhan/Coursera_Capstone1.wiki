# 1. Introduction
## 1.1 Description & Disscusion of the Background 

With China's economic development, more and more people choose overseas investment and immigration. In recent years, due to the rapid increase in the number of Chinese immigration applicants, some popular countries have raised immigration thresholds and tightened immigration policies. As more and more countries launch projects to attract immigrants, the destinations of overseas Chinese immigrants will become more diversified, including some South American and African countries, which will gradually enter people's field of vision. The experience of living in many new countries and cities is very scarce, and the cost may also very high. Therefore, it is particularly important to obtain some suggestions based on data science.


Cities with larger GDPs will generally have greater economic opportunities and higher standards of living, which is the first important factor for immigration that should be considered. In this project, the living environment analysis of the top 50 cities in GDP was chosen to compare and cluster. Through the collection of living environment data in the entertainment, nature, sports, historical attractions, and culture, the world's most suitable cities for a living are selected to provide references for those planning to emigrate. 

The main audience of this project should be the individuals planning to immigrate or relocate abroad and immigration agencies. The results may also interest the individuals and companies planning to invest, cooperate or travel internationally.  
 
## 1.2 Data Description
For this project the following data were used:

* World Cities Database (Basic update in 2020).  Data source: [World-Cities](https://simplemaps.com/data/world-cities)
![](https://github.com/Ruixuanhan/Coursera_Capstone1/raw/main/World%20Cities%20Database%20(Basic).png)
  Description: The World Cities Database contains cities' population, latitude, and longitude 
* 150 richest cities in the world by GDP in 2020. Data source: [150 Richest Cities](http://www.citymayors.com/statistics/richest-cities-2020.html)
 ![](https://github.com/Ruixuanhan/Coursera_Capstone1/raw/main/150%20richest%20cities.png)
  Description: The GDP top 50 city list with GDP was obtained from this source. The coordinator of each city was obtained from the world cities database which was used to explore the city. 
* Data source : Fousquare API

  Description: By using this API we will get 100 venues in each city.
# 2.Methodology
As a database, I used the GitHub repository in my study. My master data has the main components city, country, latitude, and longitude, population, GDP, Latitude, and Longitude information of the city.