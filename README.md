
## Team
Name - Jupyter\
Group Number - 4\
Members - Booker Brown, Samuel Ruano, Judah Scott\
Team members emails - SJR169@pitt.edu, BBB59@pitt.edu,

## Overview:
Our project was based on which neighborhood in Pittsburgh is the best for those who enjoy history and exploring the city on foot by measuring historical public art, bridges, and stairways.

# Description and links of data sets:
Source for all: WRPDC

# Stairways:
Link: https://data.wprdc.org/dataset/city-steps/resource/43f40ca4-2211-4a12-8b4f-4d052662bb64 \
Description: This dataset has information about public stairways throughout Pittsburgh. It includes their locations, installation dates, and neighborhoods

# Bridges:
Link: https://data.wprdc.org/dataset/city-of-pittsburgh-bridges/resource/23f675e5-f745-49c1-8fa0-c5bc35c25184 \
Description: This dataset contains information about bridges throughout Pittsburgh. It includes their construction dates, locations, and nieghborhoods.

# Public Art:
Link: https://data.wprdc.org/dataset/city-of-pittsburgh-public-art/resource/00d74e83-8a23-486e-841b-286e1332a151 \
Description: This section of the WPRDC Assets has data on the names and locations of various historic public art. There are also coordinates for all sorts of institutions throughout Pittsburgh. 

## Scoring System
Each neighborhood gets points based on the three categories we selected

Historical Bridges: Gets a point for each bridge built before 1970.
Public Art: Gets a point for each historical artwork monument, or memorial.
Stairways: Gets a point for each stairway.

We use the added up score and then calculate the average score across all 90 neighborhoods
```
Bridge score + Art score + stairs score 
--------------------------------------- = Average
                90
```
After calculating the average, we place each neighborhood into different recommendations based on how close it is to the average.

**Highly Recommended** - Above the average\
**Recommended** - Meets the Average\
**Worth Considering** - Below but close to the average\
**Not Recommended** - Way below the average
