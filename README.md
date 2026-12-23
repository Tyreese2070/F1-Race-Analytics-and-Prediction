# F1 Race Analytics and Prediction

A Streamlit app for exploring and comparing Formula 1 drivers and teams from 2018 to 2024, with a Random Forest model that predicts the 2025 Drivers' Champion.

![Max Verstappen and Lewis Hamilton 2021 points graph](images/driver_comparison.png)

## Features

- **Driver analysis:** points over time, qualifying positions and finishing positions
- **Team analysis:** points over time and pit stop times
- **Comparison:** put two drivers or two teams on the same charts, in colours you choose
- **Time range:** pick one season or any dates between 2018 and 2024
- **Prediction:** the most likely 2025 champion, with the top five probabilities

## Run it

You need Python 3. This was last tested with Python 3.12.

```bash
git clone https://github.com/Tyreese2070/F1-Race-Analytics-and-Prediction.git
cd F1-Race-Analytics-and-Prediction
pip install -r requirements.txt plotly
cd pages
streamlit run app.py
```

Plotly is listed separately because it is missing from `requirements.txt`. Start the app from inside `pages`, because the driver page looks for its data relative to that folder.

Choose a page in the sidebar, pick a driver or team, choose a timeframe and press **Load Data**. The prediction page trains the model each time it opens, so it takes a while to appear.

## Examples

### Driver points over a season
![Lando Norris 2024 points graph](images/norris_points.png)

### Team points and pit stops
![McLaren 2024 points and pit stop charts](images/team_analysis.png)

### 2025 champion prediction
![Oscar Piastri predicted as 2025 Drivers World Champion](images/wdc_prediction.png)

## How the prediction works

1. Each driver's season is summarised as total points, wins, podiums, average finishing position, races entered and average points per race.
2. A scikit-learn `RandomForestClassifier` with 100 trees learns which of those seasons belonged to the champion, using every season in the archive before 2025.
3. The same summary for 2025 is passed to the model, and the driver with the highest probability is the prediction.

The 2025 data stops at round 15, the Dutch GP. With data up to the Hungarian GP the model picked Lando Norris. That changed to Oscar Piastri after Norris's engine failure in the next race.

**Limits:** the model compares a part-finished 2025 season with full past seasons, and it has not been scored on seasons held back from training. Treat the result as a fun estimate.

## Data

| Folder | Contents | Source |
|---|---|---|
| `archive/` | Results, qualifying, pit stops and more, up to 2024 | [Formula 1 World Championship on Kaggle](https://www.kaggle.com/datasets/rohanrao/formula-1-world-championship-1950-2020/data) |
| `F1_2025_Dataset/` | 2025 race, sprint and qualifying results | [toUpperCase78/formula1-datasets](https://github.com/toUpperCase78/formula1-datasets) |

Pit stop times cover the whole visit, from pit lane entry to exit, not only the time the car is stationary.

## Structure

| File | Purpose |
|---|---|
| `pages/app.py` | Main app and page selection |
| `pages/driver.py` | Driver charts and comparison |
| `pages/team.py` | Team charts and comparison |
| `pages/predict.py` | Champion prediction model |

This project is not connected with Formula 1.

## Licence

All rights reserved. The code is public to view, not open source. See [LICENSE](LICENSE).
