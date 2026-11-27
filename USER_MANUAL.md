# RecallScope user manual

INF2003 Group 19 | Vehicle Safety Recall and Defect Investigation System

RecallScope brings together official recalls, consumer complaints and defect
investigations. Visitors can research a vehicle and view complaint analytics.
Signed-in users can save vehicles and track recall work orders. Analysts can
organize evidence in cases, and administrators manage accounts and imports.

- [First-time setup](#1-first-time-setup)
- [Start, check and stop the application](#2-start-check-and-stop-the-application)
- [Search, browse records and view analytics](#3-search-browse-records-and-view-analytics)
- [Create accounts and assign roles](#4-create-accounts-and-assign-roles)
- [Save vehicles and track fleet recalls](#5-save-vehicles-and-track-fleet-recalls)
- [Work with analyst cases](#6-work-with-analyst-cases)
- [Administer accounts and reference data](#7-administer-accounts-and-reference-data)
- [Troubleshoot setup and workflows](#8-troubleshoot-setup-and-workflows)
- [Optional checks and database inspection](#9-optional-checks-and-database-inspection)

## 1. First-time setup

The setup below uses **64-bit Windows 11**, **Python 3.13**, **PostgreSQL 18**
and **MongoDB Community Server 9.0**. Use a browser with JavaScript enabled.
Initial software and Python package installation needs internet access. The
application then uses local data, services and browser assets. The supplied data
archives occupy about 132 MiB before extraction or import. Allow several GB of
free space for the two databases, the Python environment and import staging.

### 1.1 Install the prerequisites

1. Install 64-bit Python 3.13 with the Windows launcher. Open a new PowerShell
   window and run **py -3.13 --version**. The output should begin with
   **Python 3.13**. [Official Python downloads](https://www.python.org/downloads/windows/)
2. Use the Windows installer for PostgreSQL 18. Select **PostgreSQL Server**,
   keep port **5432** if available, and record the password you set for the
   **postgres** account. The installer creates a Windows service. pgAdmin and
   the command-line tools are useful for inspection. [PostgreSQL Windows installer](https://www.postgresql.org/download/windows/)
3. Install MongoDB **Community Server** using the Windows MSI. Select
   **Install MongoD as a Service**, keep local access and use port **27017**
   for the default setup. Compass is optional for inspecting data.
   [MongoDB Windows installation guide](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-windows/)
4. Open Windows **Services** by running **services.msc**. Check that the
   PostgreSQL and MongoDB Server services say **Running**. Start them there
   if needed. The service names can vary by installation.

Python and the two database servers are sufficient for setup and normal use.
The browser interface is included in the ZIP.

### 1.2 Extract the project and install Python dependencies

Extract **INF2003_Group19_Source_Data.zip**. Open PowerShell in the extracted
**INF2003_Group19** folder, where this manual, **requirements.txt** and
**project_config.py** are located. Run all commands from that folder. Enter
each line separately and wait for it to finish before continuing.

Keep the four source ZIPs compressed under **data/raw/**. The import reads them
directly. A GitHub checkout needs these files from the supplied package to use
the same data snapshot.

| Location | Supplied files |
| --- | --- |
| **data/raw/** | **FLAT_RCL_POST_2010.zip**, **FLAT_INV.zip**, **COMPLAINTS_RECEIVED_2020-2024.zip**, **COMPLAINTS_RECEIVED_2025-2026.zip** |
| **data/dictionaries/** | **RCL.txt**, **INV.txt**, **CMPL.txt** |
| **data/source_profile.json** | File layouts and fingerprints for the supplied snapshot |

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**.venv** keeps this project's Python packages separate. The commands in this
manual use its interpreter directly.

### 1.3 Configure the database connections

```powershell
if (-not (Test-Path -LiteralPath .env)) { Copy-Item .env.example .env }
notepad .env
```

In **.env**, fill in **POSTGRES_PASSWORD** with the password for the PostgreSQL
setup account selected in **POSTGRES_USER**. For a password containing spaces
or a comment character, surround it with single quotes. Save the file as **.env**
and use your own installation details if the defaults differ.

| Settings | Default or action |
| --- | --- |
| **POSTGRES_HOST**, **POSTGRES_PORT** | **127.0.0.1**, **5432** |
| **POSTGRES_USER**, **POSTGRES_PASSWORD** | **postgres**, with the password you set during installation |
| **POSTGRES_DB**, **MONGODB_DB** | **vehicle_safety** on both servers |
| **MONGODB_URI** | **mongodb://127.0.0.1:27017/** for a local server with default settings. If your local server requires authentication, use its authenticated URI. |
| **APP_POSTGRES_USER**, **AUTH_POSTGRES_USER**, **WORKFLOW_POSTGRES_USER**, **CASE_POSTGRES_USER** | Separate PostgreSQL accounts for reading, sign-in, personal work and cases. The template supplies their names. |
| The four application database password fields and **FLASK_SECRET_KEY** | Leave blank for first setup. The setup scripts fill them in. |
| **SESSION_COOKIE_SECURE** | **false** for the local HTTP address in this manual |

Keep **.env** private. Save it for later use with the same database installation.
If you are setting up a second copy on the same servers, choose unused names
for both databases and all four application PostgreSQL accounts. PostgreSQL
role names are shared across databases on one server. Leave an existing
application folder and its configuration in place.

### 1.4 Create and populate the databases

```powershell
.\.venv\Scripts\python.exe scripts/check_environment.py
.\.venv\Scripts\python.exe scripts/setup_databases.py
.\.venv\Scripts\python.exe scripts/import_all.py
```

1. **check_environment.py** should show all four archives as **present** and
   confirm authenticated connections to PostgreSQL and MongoDB. The database
   drivers can connect even if **psql** or **mongosh** is absent from PATH.
2. **setup_databases.py** creates the database objects, validation rules and
   indexes. The PostgreSQL schema version is **4**.
3. **import_all.py** loads the reference snapshot. Allow several minutes and
   wait for it to finish. You can review the recorded stages later in
   **Admin → Import history**. Run this load once for a new installation.

### 1.5 Prepare application access and create an administrator

```powershell
.\.venv\Scripts\python.exe scripts/setup_readonly_user.py
.\.venv\Scripts\python.exe scripts/setup_auth.py
.\.venv\Scripts\python.exe scripts/setup_workflow.py
.\.venv\Scripts\python.exe scripts/setup_cases.py
.\.venv\Scripts\python.exe scripts/create_admin.py
```

The first four commands create the restricted database accounts and write their
credentials to **.env**. The last command prompts for an email, a **12–128
character** password and confirmation. For a disposable setup you can use
**review-admin@example.test** and choose your own password. This is the
application **Admin** sign-in. Save it separately from the PostgreSQL login.
Use the command once per installation. It refuses to create a second first
administrator.

## 2. Start, check and stop the application

Start the two database services and run the Flask command from the project folder.

```powershell
.\.venv\Scripts\python.exe -m flask --app backend:create_app run --host 127.0.0.1 --port 5000
```

Leave this terminal open and visit [RecallScope](http://127.0.0.1:5000/).
Open the [health page](http://127.0.0.1:5000/api/health). Expect status **ok**
with both **postgresql** and **mongodb** marked **ok**. Then choose
**Try 2022 Honda Civic** and open **View safety profile** on the search result.
The supplied snapshot gives **4 recall campaigns, 2 official investigations and
885 consumer complaints**. These checks confirm the app can reach both servers
and read imported data.

Press **Ctrl+C** in the Flask terminal to stop it. Both databases retain records.
For subsequent sessions, start the services and run the Flask command again.
Repeat setup only when preparing another installation. Use the localhost address
for this submission and review.

## 3. Search, browse records and view analytics

These pages are available before signing in. Use **HONDA**, **CIVIC** and
**2022** throughout the walkthrough.

### Search and open source records

1. Open **Vehicle search**. Enter make **HONDA**, model **CIVIC** and model year
   **2022**, or choose **Try 2022 Honda Civic**. Open **View safety profile**.
   You can leave a field blank to broaden a search and use **Next** or
   **Previous** to move between results.
2. Under **Safety records**, select **Recalls**, **Complaints** or
   **Investigations**. Expand an item and follow its full-record link.
3. A recall shows the campaign, component and remedy where available. Follow
   its applicable model years and source rows. A complaint shows the full
   narrative, receipt date, incident details and source information. An
   investigation shows scope and linked records where available. Follow the
   vehicle links back to their safety profiles.

Recall matches are based on make, model and model year. For a specific physical
vehicle, check the VIN with the manufacturer or the official recall service.
Complaint narratives describe reported experiences. A single complaint can
mention several components.

### Filter complaints

1. Open **Complaints** in the navigation or **Filter complaints** on the profile.
   Set **HONDA / CIVIC / 2022** and choose **Apply filters**.
2. Enter exact component **STEERING** and apply the filters. Open any result to
   see its source details. Try the **Words in the narrative** field, such as
   **steering**, to narrow the list by text.
3. Open **Dates & incident details**. Try **Received date** from **1 January
   2026** to **22 October 2026**, or select a crash, fire, injury or fatality
   filter. The date is when the agency received the report. **No** and
   **Zero reported** exclude unknown values.
4. Use **Next** or **Previous** if available. **Clear all filters** returns to a
   broader list. A combination of filters can legitimately return no results.

### Explore analytics

1. Open **Analytics** and choose **Try 2022 Honda Civic**, or enter **HONDA /
   CIVIC / 2022** and choose **Load analytics**.
2. Select a point on the monthly chart or a **Most mentioned components** bar
   to open the matching complaints. **Monthly counts & report links** gives
   the same monthly results in a table. The **Incident attributes** section
   shows the positive, negative and unknown breakdowns.
3. Clear the **Model year** field and load the same make/model to compare
   multiple years. Use links in the comparison to view a profile or its reports.
   Adjust the received-date window to see how complaint counts change.

The date window applies to complaints. Official counts use all stored dates
and count distinct campaigns or investigations across the selection. Component
counts overlap because a report can mention more than one component. These
counts describe the imported data. Use them to explore patterns in the reports.

## 4. Create accounts and assign roles

| Role | What it can do |
| --- | --- |
| Visitor | Search and browse public records and analytics |
| Normal user | Public research, own saved vehicles, fleets and work orders |
| Analyst | The same personal workflows, plus own analyst cases |
| Admin | Personal workflows, analyst case oversight, user roles, account deletion, dataset and import monitoring, local import initiation |

To register, open **Sign in**, then **Create an account**. Enter a distinct
email and a password of 12–128 characters, then confirm it. Each registration
starts as a **Normal user**. Sign in with the email and password you chose.
Use **Sign out** when switching accounts. Sessions expire after eight hours.

The walkthrough uses three disposable accounts in addition to the Admin from
setup. Create the example accounts in the table through registration.

| Example email | Use in the walkthrough |
| --- | --- |
| **review-user@example.test** | Save vehicles and manage fleets as a Normal user |
| **review-analyst@example.test** | Change to Analyst and work with cases |
| **review-unused@example.test** | Leave unused for the account deletion example |

To promote the analyst account, sign in as Admin, open **Admin → User roles**,
find **review-analyst@example.test**, select **Analyst**, choose **Review
change**, then **Confirm role change**. Sign in as that account when trying the
case steps. Roles apply on the next authenticated request. Use a separate browser
profile for a second simultaneous sign-in, or sign out and switch in one profile.

## 5. Save vehicles and track fleet recalls

Sign in as **review-user@example.test**. The names below are sample data that
you can create and remove during review.

### My vehicles

1. Open the 2022 Civic profile and select **Save vehicle**. Enter an optional
   nickname such as **Review Civic** and confirm.
2. Open **My vehicles**. Open the vehicle's profile using its link. To change the
   nickname, edit the nickname field and choose **Save nickname**. Reload to
   confirm the change.
3. Select **Remove** and confirm to delete this bookmark. Removing the bookmark
   leaves the public vehicle and source records available. Keep a bookmark
   until section 7 if you want to try the account deletion guard.

### My fleets and work orders

1. Open **My fleets**, enter **Review Fleet**, choose **Create fleet** and
   open it from the list.
   Change the fleet name with **Rename** to try an update.
2. Expand **Add a vehicle to this fleet**. Enter **HONDA / CIVIC / 2022**,
   choose **Find vehicle** and select the result. Enter label **Review Car 1**
   and choose **Add vehicle**. Use **Rename vehicle** to change its label.
3. In **Recall matches**, open a recall or use the filter to show matches
   **Without a work order**. Choose **Create work order** on a match, add a
   note such as **Check applicability with the dealer**, and confirm. The
   order starts **Open**.
4. Open the order. Change **Status** to **In progress**, then **Completed**,
   and choose **Save work order** after each change. You can edit the notes or
   choose **Cancelled** to end follow-up. Use the status filter under
   **Work orders** and the order's links back to the fleet and recall.
5. Choose **Delete work order** on the order page, or **Remove vehicle** in
   the fleet. Removing a vehicle removes its orders. **Delete fleet** removes
   the sample fleet, its vehicles and its orders after confirmation.

Fleet labels are for tracking separate entries. The linked catalogue make,
model and year remain fixed for each entry. An order records the owner's
follow-up status. Verify repair completion separately. Each account, including
Admin, has its own saved vehicles and fleets. To check this, open **My vehicles**
and **My fleets** under a second account while your sample records still exist.

## 6. Work with analyst cases

Sign in as **review-analyst@example.test** after assigning it the Analyst role.

1. Open **Analyst cases → New case**. Find and select **HONDA / CIVIC / 2022**,
   title it **Review steering complaints**, choose a priority, then create the
   case. The case stays linked to that model year.
2. Under **Linked complaints**, expand **Find complaints for this vehicle**.
   Filter by **STEERING** and choose **Find reports**. Link a complaint and open
   it to read the original. Use **Unlink** to remove a link from the case.
3. Under **Tags & suspected components**, enter one value per line, such as
   **review** and **STEERING**, then choose **Save labels**. Change a value or
   clear the list and save again.
4. Under **Notes**, add a note, such as **Read the report and compare it with
   the recall summary**. Under **Findings**, add an observation based on the
   linked report. Use the controls beside an entry to edit or remove it.
5. Change the title, priority or **Status** and choose **Save case details**.
   Try **Open → Reviewing → Closed** and check **Status history** after each
   change. Reload the case to see what was saved.
6. Go back to **Analyst cases** and open **Saved update receipts**. Select
   **Completed updates** to see saved changes. To test cleanup, return to
   the sample case, choose **Delete case**, then confirm removal.

PostgreSQL stores the case details and status history. MongoDB stores notes,
findings, labels and linked complaint identifiers. The linked complaints remain
available in research after unlinking or deleting a case. Analysts see their own
cases. An Admin can open them for oversight. Case access requires one of these
two roles.

### Recover a saved update

If a case shows **Saved update awaiting completion**, open the receipt and
choose **Retry saved update** after both services are reachable. Check the
result under **Completed updates**. A pending deletion can appear in
**Saved update receipts** even after the case itself disappears. If the app
shows an uncertain response, follow its refresh or retry prompt before entering
the same case or note again. On a healthy installation the pending list is
usually empty. The optional browser verifier demonstrates retry behavior using
temporary records.

## 7. Administer accounts and reference data

Sign in as the administrator created in setup.

### Review data and import history

- Open **Admin → Datasets** to see **schema version 4**, source archive
  availability and reference counts. The supplied snapshot has **53,555
  vehicle identities**, **13,600 recall campaigns**, **3,626 official
  investigations** and **428,837 complaints**.
- Open **Admin → Import history**. After the initial load, look for completed
  entries for the vehicle catalogue, recalls, investigations and complaints.
  Filter by dataset or outcome and select **Apply filters**. Browse pages if
  there are multiple results. **Clear filters** restores the list.

### Change a role or delete an unused account

Use **Admin → User roles** to review accounts or change roles as in section 4.
Keep at least one administrator. The site blocks removal of the last Admin role.

1. Find **review-unused@example.test** and choose **Delete unused account**.
   Type the exact displayed email to enable confirmation. You can cancel to
   leave the account in place.
2. Confirm **Delete account**. The account disappears from the list and any
   of its active sessions lose access. Its sign-in now fails.
3. To see the guard, try the same action on **review-user@example.test** while
   it has a sample bookmark or fleet. Expect the application to refuse.
   Accounts with saved work or case update history are protected. Your own
   Admin account is also protected from self-deletion. If a response is
   uncertain, refresh the account list and check the outcome before trying again.

### Run or cancel an administrator import

With Flask still running, run the import helper in a second PowerShell terminal
in the project folder.

```powershell
.\.venv\Scripts\python.exe scripts/admin_import.py
```

Enter your application Admin credentials at the prompts. The command displays
the approved source archives. For a walkthrough, type **CANCEL** to exercise
the sign-in and confirmation without starting a refresh. To run an intentional
refresh, type **IMPORT** and wait for completion. Refresh **Admin → Import
history** to inspect the new stage entries.

Only Admin can start this workflow. It refreshes reference data from the same
snapshot and retains accounts, saves, fleets and cases. A completed stage can
remain written if another stage fails. Review the reported stages and remedy
the error before retrying with the supplied snapshot. If Flask uses a different
local port, pass **--base-url http://127.0.0.1:PORT** with your actual port.

## 8. Troubleshoot setup and workflows

| Symptom | What to check |
| --- | --- |
| **py -3.13** fails | Install Python 3.13 with its Windows launcher, then open a new PowerShell window. |
| **.venv** or **requirements.txt** is missing | Open the folder containing **USER_MANUAL.md**. Run the virtual-environment command from section 1.2. |
| A database is unreachable | Check the services in **services.msc**. Match the ports and accounts to **.env** and rerun **check_environment.py**. |
| PostgreSQL rejects the setup password | Use the installation password for **POSTGRES_USER** in **.env**. The browser login has its own password. |
| The environment check passes but **/api/health** reports PostgreSQL unavailable | The environment check uses the setup account. Flask health uses the separate reader account. Complete section 1.5 and restart Flask. If an application role already exists with different credentials, use its matching configuration or choose unique role names for a separate setup. |
| An archive is missing or has a different fingerprint | Check **data/raw/** and extract the application ZIP again if needed. Use the supplied four compressed archives with the supplied profile. |
| Import fails partway | Read the terminal error and **Admin → Import history** if available. Restore any missing source or service and rerun the approved load. An abrupt interruption can leave a recorded attempt marked running. |
| Port 5000 is occupied | Stop your own older Flask session, or start this copy on a free port, for example by changing **--port 5000** to **--port 5001**. Use that port in browser URLs and the admin import command. |
| The page looks old after an update | Restart Flask from the current project folder, then refresh with **Ctrl+F5**. |
| Analyst or Admin controls are unavailable | Confirm the signed-in account and its role in **Admin → User roles**. Refresh after a role change or sign in again if the session expired. |
| A saved update is pending | Check both databases, then retry the existing update through its receipt as in section 6. |

## 9. Optional checks and database inspection

### Command-line and browser checks

```powershell
.\.venv\Scripts\python.exe scripts/safety_profile.py --make HONDA --model CIVIC --year 2022
.\.venv\Scripts\python.exe -m unittest discover -s tests -v
```

The profile command reads both local databases and should give the same
**4 / 2 / 885** counts as the Civic profile. The unit tests use synthetic
inputs and can run separately from the browser walkthrough.

For repeatable browser and database workflow checks, install **Node.js 22 or
newer** on PATH and Chrome or Edge in a standard Windows install location.
Start both database services and run the combined check.

```powershell
.\.venv\Scripts\python.exe scripts/rehearse_project.py
```

This starts its own temporary local servers and browser, creates disposable
records and removes them afterward. It checks workflow behavior, permissions,
case recovery and administrator imports with isolated inputs. It prints its
result and the path to its report. Use **scripts/verify_frontend.py --accounts**
with the same Python interpreter if you only want the browser suite.

### Optional index measurements

With the complete snapshot imported and both services running, you can repeat
the SQL and MongoDB index experiment described in the report.

```powershell
.\.venv\Scripts\python.exe scripts/benchmark_databases.py
```

The script uses temporary copies of the measured tables and collection. Allow
extra time and disk space. It prints a report location with timings, row and
document counts, and the query plans. Compare the phases of each workload.
Absolute timings depend on the hardware and other activity on the server.

### Read records directly

In pgAdmin, connect to your PostgreSQL server and open the database named in
**POSTGRES_DB**. Run the following lookup in the Query Tool.

```sql
SELECT * FROM vehicle_safety_summary
WHERE make = 'HONDA' AND model = 'CIVIC' AND year = 2022;
```

In MongoDB Compass, connect using the local URI from **.env**. Open the
database named in **MONGODB_DB**, choose **complaints**, and apply this filter.

```json
{"vehicle.make": "HONDA", "vehicle.model": "CIVIC", "vehicle.year": 2022}
```

To inspect the source archive itself, run the following from the extracted
project folder and substitute the path to the original ZIP. The verifier
checks the archive against **PACKAGE_MANIFEST.json** and should report
**successful: true** with **4** verified raw archives.

```powershell
py -3.13 scripts/package_project.py --verify "C:\path\to\INF2003_Group19_Source_Data.zip"
```
