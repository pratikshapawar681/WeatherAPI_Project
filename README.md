\# WeatherAPI\_Project



Fetches current weather data from OpenWeather API and stores it in PostgreSQL.



\## Features

\- Stores temperature, humidity, and description for a city.

\- Uses Python, Pandas, SQLAlchemy, and psycopg2.



\## Setup

1\. Install packages: `pip install requests pandas sqlalchemy psycopg2-binary`

2\. Add your PostgreSQL credentials and OpenWeather API key in `weather\_to\_pg.py`.

3\. Run: `python weather\_to\_pg.py`

4\. Check `weather` table in pgAdmin.



\##Notes

* Ensure PostgreSQL is running before executing the script.
* For special characters in passwords, URL encode them using urllib.parse.quote\_plus.
