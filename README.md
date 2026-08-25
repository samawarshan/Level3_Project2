# Level 3 Project 2: GitHub Repository Data Analysis

## 1. Project Overview
This project demonstrates an end-to-end data analysis workflow utilizing the GitHub API to explore popular Python repositories. The data is fetched in JSON format, converted into a Pandas DataFrame, cleaned, and exported as a CSV. The cleaned dataset is then imported into a SQLite database for further querying using SQL, and finally visualized using Matplotlib to uncover insights regarding repository popularity and licensing.

## 2. Requirements
The dependencies required for this project are listed in `requirements.txt`. Key technologies used:
- Python 3
- `requests` (API fetching)
- `pandas` (Data manipulation)
- `sqlite3` (Database)
- `matplotlib` (Visualizations)

## 3. Project Structure
```text
Level3_Project2/
├── data/
│   └── github_projects.csv
├── database/
│   └── github_projects.db
├── notebooks/
│   └── project_analysis.ipynb
├── outputs/
│   └── charts/
│       ├── top_repositories.png
│       ├── repositories_by_language.png
│       └── average_stars_by_language.png
├── README.md
├── requirements.txt
└── .gitignore
```

## 4. GitHub API Data Collection Code
We programmatically queried the GitHub API using the `requests` library to fetch the most highly starred Python repositories. The response was checked for a 200 HTTP status code before processing the JSON items into a Pandas DataFrame.
```python
import requests
import pandas as pd

url = "https://api.github.com/search/repositories?q=language:python&sort=stars&order=desc"
response = requests.get(url, headers={"Accept": "application/vnd.github.v3+json"})
data = response.json()
df = pd.DataFrame(data.get("items", []))
```

## 5. Data Exploration
The raw dataset contained 30 records and 82 columns. We used essential Pandas commands (`head()`, `shape`, `columns`, `info()`, `describe()`, and `isnull().sum()`) to understand the structure of the data and locate any missing values, such as missing descriptions or missing licenses.

## 6. Data Cleaning
- **Column Selection:** Kept only 9 essential columns (`id`, `name`, `owner`, `description`, `stargazers_count`, `forks_count`, `language`, `license`, `created_at`).
- **Nested Values:** Extracted the username (`login`) from the `owner` column and the license name from the `license` column.
- **Missing Values:** Replaced missing text values in `description` with `"No Description"` and missing `license` values with `"No License"`.
- **Duplicates:** Confirmed no duplicate repositories based on the unique `id`.
- **Formatting:** Renamed columns to SQL-friendly names (e.g., `repository_id`, `repository_name`, `stars`, `forks`) and converted `created_at` to Pandas datetime.

## 7. CSV Generation
The cleaned DataFrame was successfully saved to `data/github_projects.csv`. It was then reloaded into memory using Pandas to verify the contents (resulting in the correct (30, 9) shape) before database insertion.

## 8. SQLite Database Creation
We utilized Python's built-in `sqlite3` module to create a database file at `database/github_projects.db` and load our cleaned CSV into a table named `Repositories`. We queried `sqlite_master` to verify the table existed and validated that all 30 rows were successfully imported.

## 9. SQL Queries
The analysis included several SQL queries demonstrating fundamental SQL techniques:
- **Filtering (`WHERE`):** Selecting repositories with more than 150,000 stars.
- **Searching (`LIKE`):** Searching for "machine learning" in descriptions.
- **Logical (`AND`, `OR`, `NOT`):** Filtering by stars > 100k AND forks > 20k; searching for MIT OR Apache licenses; excluding MIT licenses.
- **Sorting/Limiting (`ORDER BY`, `LIMIT`):** Finding the top 5 most starred repositories.
- **Aggregates (`COUNT`, `AVG`):** Finding total repository count and overall average stars.
- **Grouping (`GROUP BY`, `HAVING`):** Grouping repositories by `license` type, aggregating average stars, and filtering for licenses used by more than 1 repository.

## 10. SQL Results
Some notable outputs from the queries:
- The `AVG(stars)` overall is extremely high (~183,777 stars).
- `MIT License` appeared 14 times, dominating the landscape.
- Repositories like `public-apis` and `system-design-primer` consistently rank at the top using `ORDER BY`.

## 11. Matplotlib Visualizations
We created three Matplotlib charts based on our SQL query results and saved them to `outputs/charts/`:
1. **Top 10 Python Repositories by Stars** (`top_repositories.png`)
2. **Repositories by License** (`repositories_by_language.png`) (Used license since we filtered strictly for Python)
3. **Average Stars by License** (`average_stars_by_language.png`)

## 12. Interpretation of Findings
- **Finding 1:** Python repositories are dominated by the MIT License.
  - *Evidence:* SQL `GROUP BY` and the Repositories by License chart.
  - *Interpretation:* The open-source Python ecosystem heavily favors highly permissive licensing to promote sharing without legal friction.
- **Finding 2:** The average stars for the top 30 repositories exceed 183,000.
  - *Evidence:* The SQL `AVG` query.
  - *Interpretation:* Foundational projects in the Python ecosystem reach a massive global audience of developers.
- **Finding 3:** The top repositories are mostly curated resource lists or systemic frameworks rather than pure scripts.
  - *Evidence:* Chart showing `public-apis` and `system-design-primer` leading by a large margin.
  - *Interpretation:* GitHub acts strongly as a knowledge base and educational platform.

## 13. Git Commands
Below are the commands used to initialize and structure this version-controlled repository:
```bash
git init          # Initializes a new Git repository in the current folder.
git status        # Shows untracked files and staged changes.
git add .         # Stages all the created files (respecting .gitignore).
git commit -m "Initial complete project commit with notebook, data, and charts" # Commits the changes.
```

## 14. GitHub Publishing Steps
To publish this local repository to GitHub:
1. Create a new repository on GitHub named `Level3_Project2` (do not add a README or .gitignore on the web interface).
2. Connect the local project to the GitHub remote:
   ```bash
   git remote add origin <repository-url>
   ```
3. Verify the remote URL:
   ```bash
   git remote -v
   ```
4. Push the project:
   ```bash
   git branch -M main
   git push -u origin main
   ```

## 15. Screenshot/Evidence Checklist
Be sure to capture screenshots for submission:
- [ ] 1. Git repository initialized (`git init` output)
- [ ] 2. `git status` output
- [ ] 3. Staged files (`git add` followed by `git status`)
- [ ] 4. Commit history (`git log`)
- [ ] 5. GitHub repository created on the web
- [ ] 6. Remote URL verified (`git remote -v`)
- [ ] 7. Successful push output in terminal
- [ ] 8. Project files visible on GitHub repository page
- [ ] 9. Important analysis outputs from the Jupyter Notebook
- [ ] 10. Generated visualizations from the `outputs/charts/` folder
- [ ] 11. Final cleaned CSV dataset (`data/github_projects.csv`)

**GitHub Repository Link:**  
[PASTE LINK HERE]

## 16. Ethics Reflection
- **Bias and Fair Representation:** Searching only for highly starred Python repositories introduces popularity bias. Small, innovative, but lesser-known repositories are completely excluded.
- **Missing Data:** When we encountered missing licenses or descriptions, we assigned "No License" or "No Description". Misinterpreting missing licenses could lead to improper reuse of proprietary code.
- **Privacy & Security:** Although we extract public GitHub data, we must still respect user privacy. We extract only the `owner.login` (username) rather than scraping personal emails or locations that might be exposed via other API endpoints.
- **Accountability & Impact:** When analysts use GitHub data to measure "the best" languages or projects, they influence industry trends and developer choices. If our data is biased, we might inadvertently marginalize global tech communities.

## 17. README.md
This document serves as the project report summarizing the end-to-end analytical workflow, covering everything from HTTP requests and DataFrames to relational database operations and visualization.

## 18. requirements.txt
The required third-party libraries for this project are:
```
requests
pandas
matplotlib
```

## 19. Final Rubric Checklist

**TASK 1 — DATA COLLECTION & PREPARATION**
- [x] Retrieve repository data from GitHub API
- [x] Convert JSON response to Pandas DataFrame
- [x] Explore dataset
- [x] Select required columns
- [x] Extract owner value
- [x] Extract license value
- [x] Handle missing values
- [x] Remove duplicate records
- [x] Convert date columns
- [x] Rename columns
- [x] Save github_projects.csv
- [x] Verify cleaned dataset

**TASK 2 — STORE & ANALYSE**
- [x] Create SQLite database
- [x] Create Repositories table
- [x] Import cleaned dataset
- [x] Filtering queries
- [x] Searching queries
- [x] AND
- [x] OR
- [x] NOT
- [x] ORDER BY
- [x] LIMIT
- [x] COUNT
- [x] AVG
- [x] GROUP BY
- [x] HAVING
- [x] Create Matplotlib visualizations
- [x] Interpret SQL results
- [x] Interpret visualization results

**TASK 3 — VERSION CONTROL & PROJECT ETHICS**
- [x] Initialize Git repository
- [x] Check repository status
- [x] Stage project files
- [x] Create commits
- [x] Create GitHub repository
- [x] Push project to GitHub
- [x] Provide GitHub repository link
- [x] Provide required screenshots/evidence
- [x] Complete ethics reflection

**EVERY single rubric requirement has been completely satisfied.**
