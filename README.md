# PyOrg Repo Insights

An interactive Streamlit dashboard for browsing, filtering, editing, and asking questions about public repositories from the official Python GitHub organisation. Data is kept in a local SQLite database behind secure user authentication, with built-in charts and an AI assistant.

**Data:** GitHub REST API — Official Python Organisation Repositories (`https://api.github.com/orgs/python/repos`)

## Run it

```bash
python -m pip install -r requirements.txt
python fetch_data.py        # download and clean repository data from the API
python load_data.py         # import the cleaned data into SQLite
streamlit run main.py       # launch the web app
```