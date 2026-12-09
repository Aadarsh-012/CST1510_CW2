# CST1510_CW2
# Python Github Repositories Explorer
A streamlit web application for exploring, visualing, managing, and chatting with data about about the official python organization's GitHub repositories stored in SQLite. Built for developers and learners who want an interactive dashboard and AI-assisted data analysis with secure login.

*Data:* GitHub REST API — Python organisation repositories (https://api.github.com/orgs/python/repos)

## Run it

```bash
python -m pip install -r requirements.txt
python fetch_data.py        # get the data from the API
python load_data.py         # put it in the database
streamlit run main.py       # start the app