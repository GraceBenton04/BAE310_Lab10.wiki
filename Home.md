# BAE305 Lab 10 Python and AI: Surrender your Data to our future AI Helpers

By: Grace Benton and Daniel Day

Submitted March ?, 2026

## Introduction

The objective of this laboratory exercise was to develop Python-based tools, supported by large language model AI, to analyze and visualize water quality data obtained from USGS databases. The work performed included three primary components: (1) accessing and mapping station location data using the pandas library, (2) analyzing trends in water quality parameters over time, and (3) developing a Streamlit web application that integrates both datasets for user interaction. AI tools were used throughout the process to assist in generating, refining, and debugging code. The final outcome was a functional Python workflow capable of processing USGS datasets and a deployed Streamlit application that allows users to visualize station locations and analyze water quality trends based on selected parameters and ranges.

## Methods

### Part 1 – Map it

The station.csv dataset was imported into Python using the pandas library. Relevant columns, including latitude, longitude, and station name, were identified and extracted. Google Colab was used as the development environment, where AI-assisted prompts helped generate code to visualize station locations. The folium library was implemented to create an interactive map displaying all monitoring stations based on geographic coordinates.

### Part 2 – What’s trending

The narrowresult.csv dataset was imported and processed using pandas. Data cleaning was performed by converting measurement values to numeric format and removing invalid entries. A plotting function was developed to generate time-series visualizations for selected water quality characteristics. Each monitoring station was plotted as a unique line to allow comparison across locations. The dataset was also structured to allow filtering by characteristic and site.<br>
### Part 3 – Streamlit

A Streamlit web application was developed and deployed using Streamlit Community Cloud. A GitHub repository was created to host the application files and datasets. The app integrates both datasets and allows user interaction through file uploads, parameter selection, and filtering tools. Features include:<br>

1.Interactive map visualization of monitoring stations<br>
2.Selection of water quality characteristics<br>
3.Filtering by date and measurement range<br>
4.Time-series plotting of selected data<br>

## Results

### Part 1 – Map it


Prompts asked to AI for part 1:
| Goal | Model | Prompt |
|------|------|--------|
| Set up Python environment | Google Colab AI | Please set up the environment by importing necessary libraries like io, pandas, and files from google.colab. |
| Upload and verify station dataset | Google Colab AI | Please upload a CSV file and load its content into a DataFrame, then display its head to confirm. |
| Install mapping library | Google Colab AI | Please install the folium library. |
| Visualize station locations on a map | Google Colab AI | Please visualize the monitoring station locations on a map using folium, using the latitude and longitude from the loaded DataFrame. |

***Code Part 1***
```
import io  # io has tools for input/output operations.
import pandas as pd # pandas is used for data manipulation with DataFrames.
from google.colab import files # files allows us to upload files into Google Colab.

uploaded = files.upload() # This command opens a dialog to upload your file.

# Assuming you upload a single CSV file, we'll read it into a DataFrame.
# If you upload multiple files, you might need to specify which one to use.
if uploaded:
    for filename in uploaded.keys():
        print(f'Uploaded file: {filename}')
        dataframe = pd.read_csv(io.BytesIO(uploaded[filename]))
        break # Assuming only one file is uploaded for now

    print("First 5 rows of the dataframe:")
    print(dataframe.head()) # Display the first few rows to confirm loading

import folium

# Ensure latitude and longitude columns are numeric and handle any NaNs
dataframe['LatitudeMeasure'] = pd.to_numeric(dataframe['LatitudeMeasure'], errors='coerce')
dataframe['LongitudeMeasure'] = pd.to_numeric(dataframe['LongitudeMeasure'], errors='coerce')

# Drop rows where latitude or longitude are NaN after conversion
df_map = dataframe.dropna(subset=['LatitudeMeasure', 'LongitudeMeasure']).copy()

# Create a map centered around the average latitude and longitude
# Handle the case where df_map might be empty after dropping NaNs
if not df_map.empty:
    center_lat = df_map['LatitudeMeasure'].mean()
    center_lon = df_map['LongitudeMeasure'].mean()
    m = folium.Map(location=[center_lat, center_lon], zoom_start=6)

    # Add a marker for each station
    for idx, row in df_map.iterrows():
        folium.Marker(
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
            tooltip=row.get('MonitoringLocationName', 'Station') # Display station name if available
        ).add_to(m)

    # Display the map
    display(m)
else:
    print("No valid latitude/longitude data found to create the map.")

```

<img width="267" height="313" alt="image" src="https://github.com/GraceBenton04/BAE310_Lab10/blob/main/BAE310_Part1_Map.png" /> <br>
<caption> Figure 1: Map Locations </caption><br><br><br>

The generated folium map successfully displayed monitoring station locations using latitude and longitude data. Each station was represented by a marker, and hovering over markers displayed station names. The visualization confirmed that the dataset was correctly imported and processed.


### Part 2 – What’s trending

***Code Part 2***

Prompts asked to AI for part 2:
| Goal | Model | Prompt |
|------|------|--------|
| Import plotting library | Google Colab AI | Please import matplotlib.pyplot for plotting. |
| Upload and inspect results dataset | Google Colab AI | Please upload a second CSV file named narrowresult.csv, load it into a DataFrame called results_df, display its head and info(). |
| Define plotting function | Google Colab AI | Please define a Python function plot_water_quality_characteristics that can plot water quality data over time for specified characteristics and optional site IDs. |
| Identify available characteristics | Google Colab AI | Please show me the unique characteristic names available in the results_df DataFrame. |
| Clean dataset values | Google Colab AI | Please clean the ResultMeasureValue column in results_df by converting it to numeric and handling any non-numeric values, then display the updated DataFrame info and head. |
| Plot selected characteristic | Google Colab AI | Please plot the 'Barium' characteristic for the 'USGS Kentucky Water Science Center' using the plot_water_quality_characteristics function. |
| Prepare data for further analysis | Google Colab AI | Please prepare the data for further analysis, including converting date and numeric columns, and creating a list of unique characteristics. (This was followed by an attempt to integrate Streamlit components, which were later commented out due to environment incompatibility). |

```

import matplotlib.pyplot as plt # Import matplotlib for plotting.
print("Please upload the 'narrowresult.csv' file.")
uploaded_results = files.upload()

if uploaded_results:
    for filename_results in uploaded_results.keys():
        print(f'Uploaded file: {filename_results}')
        results_df = pd.read_csv(io.BytesIO(uploaded_results[filename_results]))
        break # Assuming only one file is uploaded

    print("\nFirst 5 rows of the results dataframe:")
    display(results_df.head())
    print("\nInformation about the results dataframe:")
    results_df.info()

def plot_water_quality_characteristics(dataframe, CharacteristicName, site_id=None):
    """
    Plots water quality characteristics over time for different monitoring locations.

    Args:
        dataframe (pd.DataFrame): The DataFrame containing water quality results.
                                  Assumes 'ActivityStartDate' is datetime and 'ResultMeasureValue' is numeric.
        CharacteristicName (list): A list of one or two water quality characteristic names (strings) to plot.
        site_id (str, optional): A specific OrganizationFormalName to filter by. Defaults to None (plot all sites).
    """
    if not isinstance(CharacteristicName, list) or not (1 <= len(CharacteristicName) <= 2):
        print("Please provide a list of one or two characteristic names.")
        return

    # Create a copy to avoid modifying the original DataFrame and prevent SettingWithCopyWarning
    df_plot = dataframe.copy()

    # Filter for the desired characteristics
    filtered_df = df_plot[df_plot['CharacteristicName'].isin(CharacteristicName)]

    if site_id:
        filtered_df = filtered_df[filtered_df['OrganizationFormalName'] == site_id]

    if filtered_df.empty:
        print(f"No data found for characteristics {CharacteristicName} (and site_id {site_id if site_id else 'all sites'}).")
        return

    num_plots = len(CharacteristicName)
    fig, axes = plt.subplots(num_plots, 1, figsize=(15, 6 * num_plots), sharex=True)

    if num_plots == 1:
        axes = [axes] # Make it iterable for consistent loop below

    for i, char in enumerate(CharacteristicName):
        ax = axes[i]
        char_df = filtered_df[filtered_df['CharacteristicName'] == char]

        if char_df.empty:
            ax.set_title(f'No data for {char}')
            ax.set_ylabel('Value')
            continue

        sites = char_df['OrganizationFormalName'].unique()
        cmap = plt.get_cmap('tab20', len(sites)) # Use a colormap for distinct colors

        for j, site in enumerate(sites):
            # Ensure site_data is sorted chronologically
            site_data = char_df[char_df['OrganizationFormalName'] == site].sort_values(by='ActivityStartDate')
            ax.plot(site_data['ActivityStartDate'], site_data['ResultMeasureValue'],
                    label=site, color=cmap(j))

        ax.set_title(f'{char} over Time' + (f' for Site: {site_id}' if site_id else ''))
        # Ensure 'ResultMeasure/MeasureUnitCode' is taken from a non-empty series
        unit_code = char_df["ResultMeasure/MeasureUnitCode"].iloc[0] if not char_df["ResultMeasure/MeasureUnitCode"].empty else "Units Unknown"
        ax.set_ylabel(f'Measured Value ({unit_code})')
        ax.grid(True, linestyle='--', alpha=0.7)
        ax.legend(title='Monitoring Locations', bbox_to_anchor=(1.05, 1), loc='upper left')

    fig.suptitle('Water Quality Characteristics Over Time', y=1.02, fontsize=16)
    plt.xlabel('Date')
    plt.tight_layout(rect=[0, 0.03, 0.85, 0.98]) # Adjust layout to prevent legend overlap
    plt.show()

print("Unique Characteristic Names:")
print(results_df['CharacteristicName'].unique())
# Display initial info for 'ResultMeasureValue' column
print("Before cleaning 'ResultMeasureValue':")
print(results_df['ResultMeasureValue'].dtype)
print(f"Number of non-numeric values in 'ResultMeasureValue' (before conversion): {pd.to_numeric(results_df['ResultMeasureValue'], errors='coerce').isna().sum() - results_df['ResultMeasureValue'].isna().sum()}")

# Convert 'ResultMeasureValue' to numeric, coercing errors to NaN
original_rows = results_df.shape[0]
results_df['ResultMeasureValue'] = pd.to_numeric(results_df['ResultMeasureValue'], errors='coerce')

# Display info after conversion
print("\nAfter cleaning 'ResultMeasureValue':")
results_df_cleaned = results_df.dropna(subset=['ResultMeasureValue'])
cleaned_rows = results_df_cleaned.shape[0]
print(f"Number of rows dropped due to NaN in 'ResultMeasureValue': {original_rows - cleaned_rows}")
results_df.info()

print("\nFirst 5 rows of the DataFrame after cleaning 'ResultMeasureValue':")
display(results_df.head())

plot_water_quality_characteristics(results_df, ['Barium'], site_id='USGS Kentucky Water Science Center')

```

<img width="267" height="313" alt="image" src="https://github.com/GraceBenton04/BAE310_Lab10/blob/main/BAE310_Part2_Trend2.png" /> <br>
<caption> Figure 2: Trend Plots </caption><br><br><br>

Time-series plots were generated for selected water quality characteristics. Each station appeared as a separate line, allowing comparison across sites. However, inconsistencies were observed in the plotted data, likely due to incomplete filtering, improper grouping, or remaining data quality issues. Due to time constraints, these issues were not fully resolved before proceeding to Part 3.

### Part 3 – Streamlit

Prompts asked to AI for part 3:
| Goal | Model | Prompt |
|------|------|--------|
| Initialize Streamlit app | Streamlit AI / GitHub Copilot | Create a basic Streamlit app structure that includes a title, description, and layout for displaying data visualizations. |
| Upload CSV files in app | Streamlit AI / GitHub Copilot | Write Streamlit code that allows users to upload two CSV files and store them as pandas DataFrames. |
| Display uploaded data | Streamlit AI / GitHub Copilot | Display the first few rows of each uploaded DataFrame in the Streamlit app to confirm successful upload. |
| Create map visualization | Streamlit AI / GitHub Copilot | Use folium or Streamlit mapping tools to display monitoring station locations based on latitude and longitude from the uploaded dataset. |
| Add parameter selection | Streamlit AI / GitHub Copilot | Add a dropdown menu that allows users to select a water quality characteristic from the dataset. |
| Filter data by parameter | Streamlit AI / GitHub Copilot | Filter the results DataFrame based on the selected water quality characteristic. |
| Add date filtering | Streamlit AI / GitHub Copilot | Add a date range selector in Streamlit and filter the dataset based on user-selected start and end dates. |
| Plot time-series data | Streamlit AI / GitHub Copilot | Create a time-series plot using matplotlib or plotly that shows water quality values over time for selected stations. |
| Handle multiple stations | Streamlit AI / GitHub Copilot | Modify the plotting function to display multiple station time-series lines on the same graph with a legend. |
| Improve app layout | Streamlit AI / GitHub Copilot | Organize the Streamlit app layout using columns and sections to separate map and plot outputs. |
| Deploy app to Streamlit Cloud | Streamlit AI / GitHub Copilot | Provide steps to deploy a Streamlit app using a GitHub repository and Streamlit Community Cloud. |

***Code for part 3***
```
# ============================================================
# Import required libraries
import numpy as np
import matplotlib.pyplot as plt
import plotly.express as px
from datetime import datetime
import streamlit as st
import pandas as pd
import folium
from streamlit_folium import st_folium
    
# Define file paths
station_file = 'station.csv'
result_file = 'narrowresult.csv'

# Load both datasets
station_df = pd.read_csv(station_file)
results_df = pd.read_csv(result_file)

    # Convert the date column into datetime format
results_df['ActivityStartDate'] = pd.to_datetime(
        results_df['ActivityStartDate']
    )

    # Convert measurement values into numeric values
results_df['ResultMeasureValue'] = pd.to_numeric(
        results_df['ResultMeasureValue'], errors='coerce')

    # Remove rows that do not contain a valid value
results_df = results_df.dropna(subset=['ResultMeasureValue'])

    # --------------------------------------------------------
    # Create a dropdown list of available characteristics
    # --------------------------------------------------------
characteristic_list = sorted(
        results_df['CharacteristicName'].dropna().unique()
    )

selected_characteristic = st.selectbox(
        'Choose a water quality characteristic:',
        characteristic_list
    )

    # --------------------------------------------------------
    # Filter data to only the selected characteristic
    # --------------------------------------------------------
filtered_results = results_df[
        results_df['CharacteristicName'] == selected_characteristic
    ]

    # --------------------------------------------------------
    # Create sliders for the value range
    # --------------------------------------------------------
min_value = float(filtered_results['ResultMeasureValue'].min())
max_value = float(filtered_results['ResultMeasureValue'].max())

selected_range = st.slider(
        'Select measurement value range:',
        min_value=min_value,
        max_value=max_value,
        value=(min_value, max_value)
    )

    # --------------------------------------------------------
    # Create date inputs for the date range
    # --------------------------------------------------------
min_date = filtered_results['ActivityStartDate'].min().date()
max_date = filtered_results['ActivityStartDate'].max().date()

start_date = st.date_input('Start Date', min_date)
end_date = st.date_input('End Date', max_date)

    # --------------------------------------------------------
    # Apply all filters to the results
    # --------------------------------------------------------
final_results = filtered_results[
        (filtered_results['ResultMeasureValue'] >= selected_range[0]) &
        (filtered_results['ResultMeasureValue'] <= selected_range[1]) &
        (filtered_results['ActivityStartDate'] >= pd.Timestamp(start_date)) &
        (filtered_results['ActivityStartDate'] <= pd.Timestamp(end_date))
    ]

    # --------------------------------------------------------
    # Merge with station data to get locations
    # --------------------------------------------------------
merged_data = final_results.merge(station_df, on='MonitoringLocationIdentifier', how='left')

    # --------------------------------------------------------
    # Display map with stations
    # --------------------------------------------------------
if len(merged_data) > 0:
    # Create a map centered on the average location
    map_center = [merged_data['LatitudeMeasure'].mean(), merged_data['LongitudeMeasure'].mean()]
    m = folium.Map(location=map_center, zoom_start=10)
    
    # Add markers for each station
    for idx, row in merged_data.iterrows():
        folium.Marker(
            location=[row['LatitudeMeasure'], row['LongitudeMeasure']],
            popup=f"{row['MonitoringLocationName']}<br>Value: {row['ResultMeasureValue']}"
        ).add_to(m)
    
    # Display the map
    st_folium(m, width=700, height=500)
    
    # --------------------------------------------------------
    # Display trend plot over time
    # --------------------------------------------------------
    st.subheader(f'{selected_characteristic} vs Time')
    
    # Create the plot
    fig, ax = plt.subplots(figsize=(12, 6))
    
    # Plot each station's data
    for station_id in final_results['MonitoringLocationIdentifier'].unique():
        station_data = final_results[final_results['MonitoringLocationIdentifier'] == station_id].sort_values('ActivityStartDate')
        station_name = station_data['OrganizationFormalName'].iloc[0] if 'OrganizationFormalName' in station_data.columns else station_id
        ax.plot(station_data['ActivityStartDate'], station_data['ResultMeasureValue'], marker='o', label=station_name, alpha=0.7)
    
    ax.set_xlabel('Date')
    ax.set_ylabel(f'{selected_characteristic} (Value)')
    ax.set_title(f'{selected_characteristic} vs Time')
    ax.legend(bbox_to_anchor=(1.05, 1), loc='upper left')
    ax.grid(True, alpha=0.3)
    plt.xticks(rotation=45)
    plt.tight_layout()
    
    st.pyplot(fig)
else:
    st.warning('No data found for the selected filters.')

```

<img width="267" height="526" alt="image" src="https://github.com/GraceBenton04/BAE310_Lab10/blob/main/Screenshot%202026-04-04%20150141.png" /> <br>
<caption> Figure 3: App Screen </caption><br><br><br>

The Streamlit application successfully integrated both datasets into a single interface. It allowed users to, select a water quality parameter, filter data by value range and date, view corresponding station locations on a map, and analyze trends through time-series plots. The application dynamically updated based on user input, demonstrating successful implementation of interactive data visualization.

## Discussion

The results demonstrate the effectiveness of combining Python programming with AI-assisted development to analyze large environmental datasets. The mapping component successfully visualized station locations, providing important spatial context for interpreting the data. The trend analysis allowed for identification of variations in water quality parameters across time and locations, although some inconsistencies remained due to challenges in data cleaning. The use of AI significantly improved development efficiency by reducing the time required to write and debug code; however, it was necessary to critically evaluate and modify AI-generated outputs to ensure correctness and alignment with project goals. In several instances, resolving a single issue required multiple prompts to fully address the root cause of errors. In our case, we were not able to fully resolve data cleaning issues affecting the trend analysis in Part 2, demonstrating that it is sometimes more effective to move forward rather than over-invest time in a single problem. The Streamlit application successfully integrated all components into a user-friendly interface, enabling dynamic data exploration. This highlights the practical value of combining data analysis with interactive visualization tools in engineering applications, particularly for environmental monitoring and decision-making.
## Conclusion 

This lab demonstrated the application of Python, pandas, and AI tools in analyzing and visualizing real-world environmental data. The development of mapping and trend analysis functions, along with a deployed Streamlit application, illustrates how engineering workflows can be enhanced through automation and interactive tools. Key takeaways include the importance of data cleaning, the utility of visualization in understanding datasets, and the effectiveness of AI-assisted coding in accelerating development. The final application provides a scalable framework for analyzing similar datasets in future engineering and research contexts.