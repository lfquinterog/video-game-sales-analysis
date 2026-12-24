# Video Game Sales Analysis

## Description
Comprehensive analysis of video games sales on real-world dataset that contains information about the best-selling video games of all time.

## Data Source
Some of the best-selling video games of all time. Adapted from VGChartz (public domain estimates).

## Dataset
The dataset contains information about some of the best-selling video games of all time. The data is provided as a Python list of lists in the precode of each task.

Each inner list represents one game and contains the following fields:
```[rank, name, platform, year, genre, publisher, na_sales, eu_sales, jp_sales, global_sales]```

- rank (int): Sales ranking
- name (str): Game title
- platform (str): Gaming platform (e.g., 'Wii', 'NES', 'PS4')
- year (int): Year of release
- genre (str): Game genre (e.g., 'Sports', 'Platform', 'Racing')
- publisher (str): Publishing company
- na_sales (float): North America sales in millions of USD
- eu_sales (float): Europe sales in millions of USD
- jp_sales (float): Japan sales in millions of USD
- global_sales (float): Worldwide sales in millions of USD
 
Column index constants (```RANK```, ```NAME```, ```PLATFORM```, ```YEAR```, ```GENRE```, ```PUBLISHER```, ```NA_SALES```, ```EU_SALES```, ```JP_SALES```, ```GLOBAL_SALES```) are provided in the precode so you can access columns by name instead of number.
