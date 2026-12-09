# AI Foundations

Course projects on pulling data from documents, reconciling financial records, and building AI-assisted sales workflows.

![The lease dashboard showing monthly income, annual rent, leased area, and a portfolio map.](docs/media/lease-dashboard.webp)

## Get started

[![Download sample reports](docs/media/get-started.svg)](https://github.com/rhussar/AI-Foundations/archive/refs/heads/main.zip)

Unzip the download and open `HW 1/output/income_statement.html` for the financial report or `HW 2/dashboard.html` for the sales dashboard. Both open directly in a browser.

## What’s inside

- **Financial reconciliation.** Combine bank, card, and receipt data into an income statement.
- **Sales research.** Explore the dashboard and sample outreach in the sales workflow.
- **Lease portfolio.** Map properties and review contracted rent with the [Lease dashboard](Lecture%202/README.md) shown above.

## Run locally

Start with the **Lease portfolio dashboard**. You’ll need **Python 3**. The repo includes extracted lease data, so this run needs no API key.

```bash
git clone https://github.com/rhussar/AI-Foundations.git
cd "AI-Foundations/Lecture 2"
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python app.py
```

Open [localhost:8050](http://127.0.0.1:8050). To regenerate the lease data from the source PDFs, see the [Lecture 2 guide](Lecture%202/README.md). That step uses Portkey.

## Use a coding agent

<details>
<summary><strong>Show the setup prompt</strong></summary>

```text
Clone https://github.com/rhussar/AI-Foundations and start the Lecture 2 lease dashboard with the bundled lease_data.json.
Use a local virtual environment, give me the dashboard URL, and show me where the income and lease ledger are.
Keep the bundled data for this first run.
```

</details>
