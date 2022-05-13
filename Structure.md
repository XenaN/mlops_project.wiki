
So what do we do? We use api from discomap.eea.europa.eu to get some historical data, and also to get up-to-date data to forecast AQI. 
In metadata are saved configurations, where there are country, station, pollutant, and period for getting requests from api. 

DVC run pipeline with 
- loading historical data
- filtering by station
- merging with new data if needed
- cleaning data
- calculation AQI