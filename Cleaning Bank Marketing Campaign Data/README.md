---
## Target Schema & Cleaning Rules
### 1. `client.csv`

| Column | Data Type | Description | Cleaning Applied |
| :--- | :--- | :--- | :--- |
| `client_id` | `integer` | Client ID (Primary Key) | Retained as integer |
| `age` | `integer` | Client's age in years | Retained as integer |
| `job` | `object` | Client's job category | Replaced `"."` with `"_"` |
| `marital` | `object` | Marital status | Retained as string |
| `education` | `object` | Education level | Replaced `"."` with `"_"` and `"unknown"` with `NaN` |
| `credit_default` | `bool` | Whether credit is in default | Mapped `"yes"` to `1`, others to `0`, cast to `bool` |
| `mortgage` | `bool` | Whether client has a housing loan | Mapped `"yes"` to `1`, others to `0`, cast to `bool` |

### 2. `campaign.csv`

| Column | Data Type | Description | Cleaning Applied |
| :--- | :--- | :--- | :--- |
| `client_id` | `integer` | Client ID (Foreign Key) | Retained as integer |
| `number_contacts` | `integer` | Contact attempts in current campaign | Retained as integer |
| `contact_duration` | `integer` | Last contact duration (seconds) | Retained as integer |
| `previous_campaign_contacts` | `integer` | Contact attempts in previous campaign | Retained as integer |
| `previous_outcome` | `bool` | Outcome of previous campaign | Mapped `"success"` to `1`, others to `0`, cast to `bool` |
| `campaign_outcome` | `bool` | Outcome of current campaign | Mapped `"yes"` to `1`, others to `0`, cast to `bool` |
| `last_contact_date` | `datetime` | Last date client was contacted | Combined `2022`, `month`, and `day` into `YYYY-MM-DD` |

### 3. `economics.csv`

| Column | Data Type | Description | Cleaning Applied |
| :--- | :--- | :--- | :--- |
| `client_id` | `integer` | Client ID (Foreign Key) | Retained as integer |
| `cons_price_idx` | `float` | Consumer price index (monthly) | Retained as float |
| `euribor_three_months` | `float` | 3-month Euribor rate (daily) | Retained as float |
---
## Tech Stack
- **Python 3**
- **pandas** — DataFrame manipulation, string cleaning, datetime parsing, CSV export
- **NumPy** — Missing value representation (`np.NaN`)
- **Jupyter Notebook** — Interactive execution and inspection
---
## How to Run
1. Ensure Python 3, `pandas`, and `numpy` are installed:
   ```bash
   pip install pandas numpy jupyter
   ```
2. Open and run all cells in `notebook.ipynb`:
   ```bash
   jupyter notebook notebook.ipynb
   ```
3. Verify that `client.csv`, `campaign.csv`, and `economics.csv` are generated in the project root with the expected row counts (41,188 rows each) and data types.
