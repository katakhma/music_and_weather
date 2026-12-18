# Data Literacy Project WS26/27 Team 35 - Music and Weather

## 1. Research question
Does the local weather on a given day change which songs are popular? More precisely: is daily weather in a region associated with the audio characteristics of the songs streamed there, and with how songs move up or down the charts?

## 2. Hypotheses

Our general expectation is that weather conditions are associated with chart movement. Under certain weather, tracks with particular audio characteristics should rise in the charts and others should fall. Identifying which weather variables and which audio features matter is part of the project.

- **Weather variables:** dew point, precipitation, wind, temperature
- **Audio features:** tempo, energy, danceability, valence

## 3. Data sources

- **Spotify charts with audio features:** [Kaggle: sunnykakar/spotify-charts-all-audio-data](https://www.kaggle.com/datasets/sunnykakar/spotify-charts-all-audio-data). Contains daily chart positions per region (country) together with the audio features of each track, data available from 2019.
- **Weather:** [Copernicus ERA5 hourly reanalysis on single levels](https://cds.climate.copernicus.eu/datasets/reanalysis-era5-single-levels). Historical weather data, available from 1940.

The two datasets will be linked by region (country) and date. We use data starting from January 1, 2019.

## 4. Planned analysis

1. **Data preparation:** merge the chart and weather data at the level of country and day, and compute chart movement for each track (e.g. the daily change in rank or in streams).
2. **Chart composition:** for each country and day, compute the average audio features of the charting tracks. Examine how these averages relate to weather.
3. **Regression model:** model chart movement as a function of weather, the track's audio features and their interactions. 
4. **More complex model:** if the regression model does not capture the relationship well, try a neural network to compare. Both models will be evaluated on held-out data (the most recent part of the time period).

## 5. What would prove us wrong
We would conclude that we find no evidence that weather influences chart movement in either of these cases:
- The weather variables and their interactions with audio features show no meaningful association with chart movement once controls are accounted for.
- Adding weather to a model that already contains these controls does not improve how well it predicts chart movement on held-out data.
