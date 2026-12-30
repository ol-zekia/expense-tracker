# Household expense tracker

Open it at **https://ol-zekia.github.io/**

- Import CSV exports from NAB, CommBank, ANZ, Westpac (and most other banks) for everyday, savings and credit card accounts.
- Your data is encrypted on your device with your household passphrase. Sync between devices goes through your own Dropbox, still encrypted.
- This repository holds only the app. It never contains anyone's data.

Each household uses its own passphrase and its own Dropbox account, so no household can see another's data.

```mermaid
flowchart TD

subgraph group_household_expenses["Household expenses"]
  node_expense_tracker_app["Expense tracker app<br/>[index.html]"]
end

subgraph group_offline_access["Offline access"]
  node_app_cache["App cache<br/>[sw.js]"]
end

node_household_user(("Household user"))
node_bank_csv_export["Bank CSV export"]
node_dropbox{{"Dropbox"}}
node_browser_cache[("Browser cache")]
node_app_host{{"App host"}}

node_household_user -->|"opens app"| node_expense_tracker_app
node_household_user -->|"supplies transactions"| node_bank_csv_export
node_household_user -->|"syncs encrypted data"| node_dropbox
node_expense_tracker_app -->|"imports transactions"| node_bank_csv_export
node_expense_tracker_app -->|"syncs encrypted data"| node_dropbox
node_expense_tracker_app -->|"registers service worker"| node_app_cache
node_app_cache -->|"fetches app files"| node_app_host
node_app_cache -->|"stores cached files"| node_browser_cache
node_app_host -->|"serves app files"| node_app_cache

click node_expense_tracker_app "https://github.com/ol-zekia/expense-tracker/blob/main/index.html"
click node_app_cache "https://github.com/ol-zekia/expense-tracker/blob/main/sw.js"

classDef toneNeutral fill:#f8fafc,stroke:#334155,stroke-width:1.5px,color:#0f172a
classDef toneBlue fill:#dbeafe,stroke:#2563eb,stroke-width:1.5px,color:#172554
classDef toneAmber fill:#fef3c7,stroke:#d97706,stroke-width:1.5px,color:#78350f
classDef toneMint fill:#dcfce7,stroke:#16a34a,stroke-width:1.5px,color:#14532d
classDef toneRose fill:#ffe4e6,stroke:#e11d48,stroke-width:1.5px,color:#881337
classDef toneIndigo fill:#e0e7ff,stroke:#4f46e5,stroke-width:1.5px,color:#312e81
classDef toneTeal fill:#ccfbf1,stroke:#0f766e,stroke-width:1.5px,color:#134e4a
class node_expense_tracker_app,node_household_user toneBlue
class node_app_cache,node_browser_cache toneAmber
class node_bank_csv_export,node_dropbox,node_app_host toneIndigo
```
