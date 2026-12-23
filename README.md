# CivicPulse for Supabase

Flask application using PostgreSQL through Psycopg. The citizen and officer pages are included. The app creates its tables on first launch.

## Windows CMD

Extract this ZIP and open CMD in the extracted civicpulse_supabase folder.

```cmd
py -3.11 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

In your Supabase dashboard, open Connect and copy the Session pooler connection URI. Replace the password placeholder with the current database password, percent-encoding special characters in the password. Use your own URI. Keep it private.

To enter the URI in CMD without putting it into a command, run

```cmd
set /p "DATABASE_URL=Paste your connection URI and press Enter: "
```

Paste the complete URI at the prompt. Set a unique Flask secret for the session as well, using the same approach

```cmd
set /p "SECRET_KEY=Enter your private Flask secret: "
.venv\Scripts\python.exe app.py
```

Open http://127.0.0.1:5000. Stop with Ctrl+C. Variables entered this way last for the current CMD window.

## Database

The connection uses DATABASE_URL. On first launch the app creates users and complaints tables, inserts the sample CSV if complaints is empty, and creates the configured officer account if absent. The original SQLite database and its existing accounts and complaints are not transferred. This package did not include an existing database file. Use a fresh Supabase project for this prototype.

Officer provisioning uses OFFICER_EMAIL and OFFICER_PASSWORD environment variables. Demo defaults are present for local testing. Set your own values before first launch. Changing them later does not update an existing account. This remains a prototype and needs review before public deployment.

## Text matching

The default installation uses the app's TF-IDF fallback. Optional sentence embeddings can be installed with

```cmd
.venv\Scripts\python.exe -m pip install -r requirements-embeddings.txt
```

The optional model requires a download and PyTorch. If PyTorch previously failed on your computer, use the default installation.

## Hosting

Supabase hosts the database. Deploy the Flask application separately to a Python hosting provider and set DATABASE_URL, SECRET_KEY, OFFICER_EMAIL and OFFICER_PASSWORD in its environment settings. Localhost is only available on your own computer. Use a production WSGI server for public hosting. Review the prototype before handling real citizen data.

## Verification

The Python source was syntax-checked. A live Supabase connection and end-to-end website operation have not been tested because no private database credentials were supplied to the application environment.

