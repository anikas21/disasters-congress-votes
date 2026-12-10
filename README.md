# Do Natural Disasters Change How Congress Votes on the Environment?

CS 210 Final Project · Anika Sharma & Arshika Sammidi

## What this project is about

When a disaster - such as a hurricane, flood or wildfire - hits a state, do that state's Congress members start voting differently on environmental bills? We looked at every vote on environmental bills from 2015 to 2024 and checked whether members were more likely to vote against their own party after a major disaster happened in their home state.

In order to do this, we combined three public datasets (recorded disasters, congressional votes, and the topics of bills) into one database. We made charts, and trained a simple decision tree model to see what factor predicts a member breaking from their party. We also used k-means clustering and grouped states by their disaster history .

**A brief answer to our question:** Not really! Based on our model members break from their party on only about 4% of these votes, and recent disasters made almost no difference to their voting habits. Other things seem to impact how a congressperson votes much more, such as maybe which state they're from and their political alignment.

## Where the data comes from

- **FEMA:** every federal disaster declaration
- **Voteview:** every member of Congress and how they voted
- **GovInfo:** each bill's topic and the votes taken on it

The notebooks download everything automatically, with no accounts or API keys.

## How to run our code/project: 

1. Make sure to install [Python](https://www.python.org/downloads/), [Git](https://git-scm.com/downloads) and [VS Code](https://code.visualstudio.com/).
2. Open a terminal and download the project:
   ```
   git clone https://github.com/anikas21/disasters-congress-votes.git
   cd disasters-congress-votes
   ```
3. Set up Python and install the libraries:
   ```
   python3 -m venv .venv
   source .venv/bin/activate       
   venv\Scripts\activate
   pip install -r requirements.txt
   ```
4. Open the folder in VS Code. Open each notebook in the `notebooks` folder, choose the `.venv` kernel (an option of 'Select Kernel' should show up at the top right), and click **Run All**. 

Go in this order:
   1. `fema.ipynb` 
   2. `voteview.ipynb` 
   3. `govinfo.ipynb` 
   4. `database.ipynb` 
   5. `disaster_charts.ipynb`
   6. `clustering.ipynb`
   7. `model.ipynb`

All data is saved in the `data` folder as the notebooks run!

## Data and Video Links

The processed data files are too big for GitHub, so they're shared here: [https://drive.google.com/file/d/1OugHS-zv8e3vs0ly0Q2q_e8H7Qc7yBlV/view?usp=sharing]

Unzip this file and put everything inside it into data/processed/. With these files in place, you can skip fema, voteview, govinfo and database and run disaster_charts.ipynb, clustering.ipynb and model.ipynb directly. To rebuild everything from scratch instead, run all 7 notebooks in order (this needs internet access).

Video presentation: [https://drive.google.com/file/d/1OugHS-zv8e3vs0ly0Q2q_e8H7Qc7yBlV/view?usp=sharing]

## Running on CodeBench

The notebooks are uploaded to CodeBench in the same folder layout as this repo (notebooks/ and data/processed/). The smaller data files are included in data/processed/. For the larger files (model_data.csv, votes_clean.csv and project.db), download the data link above and put them in data/processed/.

## The database

`database.ipynb` builds a SQLite database at `data/processed/project.db`. You can open it from Python with `sqlite3.connect("data/processed/project.db")`.

It has five tables:

- **disasters**: one row per disaster (disaster_number, state, incident_type, title, declaration_date, counties_hit)
- **members**: one row per member per Congress (congress, chamber, icpsr, state, district_code, party_code, name, party)
- **rollcalls**: one row per vote (congress, chamber, rollnumber, session, clerk_rollnumber, date, bill_number, vote_question, vote_desc, vote_result)
- **votes**: how each member voted (congress, chamber, rollnumber, icpsr, vote)
- **env_rollcalls**: the 602 votes on environmental bills (congress, chamber, rollnumber, date, bill, policy_area, vote_question)

The tables connect on `congress + chamber + rollnumber` (votes to roll calls) and `congress + icpsr` (votes to members). 
```

## Data sources

- FEMA, OpenFEMA Disaster Declarations Summaries: https://www.fema.gov/openfema-data-page/disaster-declarations-summaries-v2
- Lewis, Jeffrey B., et al. Voteview: Congressional Roll-Call Votes Database: https://voteview.com
- U.S. Government Publishing Office, Bill Status bulk data: https://www.govinfo.gov/bulkdata/BILLSTATUS
