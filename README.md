# AI Foundations

Course projects on document extraction, financial reconciliation, and AI-assisted sales workflows.

## Get started

### Try it

Download the repository with **Code → Download ZIP** and extract it. Open `HW 1/output/income_statement.html` to view the finished financial report, or `HW 2/dashboard.html` to explore the sales workflow. The HTML reports open directly in a browser.

### Run locally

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

### Use a coding agent

```text
Clone https://github.com/rhussar/AI-Foundations and start the Lecture 2 lease dashboard with the bundled lease_data.json.
Use a local virtual environment, give me the dashboard URL, and show me where the income and lease ledger are.
Keep the bundled data for this first run.
```
