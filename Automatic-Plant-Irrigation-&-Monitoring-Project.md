# Overview


# Requirements
The system will monitor the following for each plant:

- Soil moisture
- Temperature/humidity
- Water reservoir levels

This data will be regularly read from sensors and collated to understand what the plant needs. This data will be available only internally to the system which will determine the plant's status. This status will be displayed via LED matrix for each plant with color coordination indication the following statuses:

- 🟢 Green = Healthy
- 🟡 Yellow = Environment too hot/humid
- 🔵 Blue = Currently being watered
- 🔴 Red = System down/plant needs immediate care (outside of normal maintenance range)
- 🟣 Purple = Needs watering