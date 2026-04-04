# BAE305 Lab 10 Python and AI: Surrender your Data to our future AI Helpers

By: Grace Benton and Dainel Day

Submitted March ?, 2026

## Introduction

The objective of this laboratory exercise was to develop Python-based tools, supported by large language model AI, to analyze and visualize water quality data obtained from USGS databases. The work performed included three primary components: (1) accessing and mapping station location data using the pandas library, (2) analyzing trends in water quality parameters over time, and (3) developing a Streamlit web application that integrates both datasets for user interaction. AI tools were used throughout the process to assist in generating, refining, and debugging code. The final outcome was a functional Python workflow capable of processing USGS datasets and a deployed Streamlit application that allows users to visualize station locations and analyze water quality trends based on selected parameters and ranges.

## Methods

### Part 1 – Map it

1. Imported station.csv using pandas.
2. Identified relevant columns (latitude, longitude, station name).
3. Using Goggle Colab we asked the AI with the system to generate a map plot to visualize station locations.
5. Enhanced visualization using mapping tools

### Part 2 – What’s trending

1. Imported narrowresult.csv
2. Filtered dataset for selected water quality characteristics
3. Created time-series plots for each station
5. Ensured each station was represented by a unique line

### Part 3 – Streamlit

1. Created a GitHub repository
2. Developed streamlit_app.py
3. Integrated both datasets into the app
4. Using the AI on Streamlit implemented: File upload functionality, Parameter selection, Date and value filtering, Map visualization, Time-series plotting.
5. Deployed application using Streamlit Community Cloud

## Results

what we asked Colab to do needs put into table given to us in the lab instructions and put into respective part of the results 

1. Initial Setup: "Please set up the environment by importing necessary libraries like io, pandas, and files from google.colab."
2. Upload and Load Station Data: "Please upload a CSV file and load its content into a DataFrame, then display its head to confirm."
3. Install Folium: "Please install the folium library."
4. Plot Station Locations: "Please visualize the monitoring station locations on a map using folium, using the latitude and longitude from the loaded DataFrame."
5. Import Matplotlib: "Please import matplotlib.pyplot for plotting."
6. Upload and Load Results Data: "Please upload a second CSV file named narrowresult.csv, load it into a DataFrame called results_df, display its head and info()."
7. Define Plotting Function: "Please define a Python function plot_water_quality_characteristics that can plot water quality data over time for specified characteristics and optional site IDs."
8. List Characteristic Names: "Please show me the unique characteristic names available in the results_df DataFrame."
9. Clean Result Values: "Please clean the ResultMeasureValue column in results_df by converting it to numeric and handling any non-numeric values, then display the updated DataFrame info and head."
10. Plot Specific Characteristic: "Please plot the 'Barium' characteristic for the 'USGS Kentucky Water Science Center' using the plot_water_quality_characteristics function."
11. Prepare Data for Interactive Tool: "Please prepare the data for further analysis, including converting date and numeric columns, and creating a list of unique characteristics. (This was followed by an attempt to integrate Streamlit components, which were later commented out due to environment incompatibility)."


### Part 1 – Map it

<img width="267" height="313" alt="image" src="https://github.com/GraceBenton04/BAE310_Lab10/blob/main/BAE310_Part1_Map.png" /> <br>
<caption> Figure 1: Map Locations </caption><br><br><br>

### Part 2 – What’s trending

<img width="267" height="313" alt="image" src="https://github.com/GraceBenton04/BAE310_Lab10/blob/main/BAE310_Part2_Trend2.png" /> <br>
<caption> Figure 1: Trend Plots </caption><br><br><br>


### Part 3 – Streamlit

## Discussion

The results demonstrate the effectiveness of combining Python programming with AI-assisted development to analyze large environmental datasets. The mapping component successfully visualized station locations, providing spatial context for the data. The trend analysis allowed for clear identification of variations in water quality parameters across time and locations. The use of AI significantly improved development efficiency by reducing the time required to write and debug code. However, it was necessary to critically evaluate and modify AI-generated outputs to ensure correctness and alignment with project goals. The Streamlit application integrated all components into a user-friendly interface, enabling dynamic data exploration. This highlights the practical value of combining data analysis with web-based visualization tools in engineering applications.

## Conclusion 

This lab demonstrated the application of Python, pandas, and AI tools in analyzing and visualizing real-world environmental data. The development of mapping and trend analysis functions, along with a deployed Streamlit application, illustrates how engineering workflows can be enhanced through automation and interactive tools. Key takeaways include the importance of data cleaning, the utility of visualization in understanding datasets, and the effectiveness of AI-assisted coding in accelerating development. The final application provides a scalable framework for analyzing similar datasets in future engineering and research contexts.