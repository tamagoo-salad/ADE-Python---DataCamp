# Cleaning Bank Marketing Campaign Data
![Piggy bank](piggy_bank.jpg)
## Overview
A Python data cleaning and normalization project that prepares raw bank marketing campaign data (`bank_marketing.csv`, 41,188 rows) for ingestion into a relational **PostgreSQL** database.
The raw dataset is cleaned, type-cast, and split into three normalized CSV tables (`client.csv`, `campaign.csv`, and `economics.csv`) linked by `client_id` so future marketing campaigns can be stored and queried consistently.
---
## Project Structure
```text
.
├── bank_marketing.csv   # Raw input dataset (41,188 records, 16 columns)
├── notebook.ipynb       # Data inspection, cleaning, splitting, and export
├── piggy_bank.jpg       # Project banner image
├── client.csv           # Cleaned client demographics & credit profile
├── campaign.csv         # Cleaned campaign contact & outcome records
├── economics.csv        # Macroeconomic indicators per client contact
└── README.md
```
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
