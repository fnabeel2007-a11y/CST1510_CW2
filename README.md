# <COVID-19 DATA APPLICATION>

<My application allows users to register then log in to explore COVID-19 statistics through data tables and dashboards as well as manage records and ask questions using an AI assistant. It is helpful for users who want to understand COVID-19 statistics in an interactive application>

**Data:** <The data comes from disease.sh COVID-19 API, https://disease.sh/v3/covid-19/countries>

## Run it

```
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app
```

To use the Ask AI page, copy `.streamlit/secrets.toml.example` to `.streamlit/secrets.toml` and put your key in it (never upload that file).

## What is in it

| File | Job |
|---|---|
| `fetch_data.py` | gets the data from the API |
| `load_data.py` | copies it into the database |
| `main.py`, `pages/` | the Streamlit app |
| `app_model/` | the code: database, users, data, login state, AI |