# Deploying FinOz

## Why not Netlify, Vercel or GitHub Pages

Those platforms host **static files** — HTML, CSS and JavaScript that never
change on the server. FinOz is a **Python web server**: it renders pages on
every request, runs four AI agents, and writes accounts and trades to a
database.

| Platform | Can it run FinOz? | Why |
|---|---|---|
| GitHub Pages | No | Static files only, no server at all |
| Netlify | No | Functions support JavaScript, TypeScript and Go — not Python |
| Vercel | Awkward | Python serverless exists, but the filesystem is read-only so the database cannot be written |
| **Render** | **Yes** | Runs Python natively, free tier, deploys straight from GitHub |

---

## Deploying to Render (about 5 minutes)

### 1. Create the service

1. Go to **[render.com](https://render.com)** and sign up **with your GitHub
   account** (this lets Render see your repositories).
2. Click **New +** → **Web Service**.
3. Choose the **`finoz`** repository. If you do not see it, click
   *Configure account* and give Render access.
4. Render reads `render.yaml` from the repository and fills in every setting
   for you. **You should not have to type a build command or a start command.**
5. Click **Deploy**.

If Render ever asks for the settings by hand, these are the values:

| Field | Value |
|---|---|
| Root directory | *(leave blank)* |
| Runtime | Python 3 |
| Build command | `pip install -r requirements.txt` |
| Start command | `gunicorn app:app --bind 0.0.0.0:$PORT --workers 1 --threads 8 --timeout 120` |

### 2. Wait for the first build

Three to five minutes. When the log shows `Your service is live`, click the
URL at the top — it looks like `https://finoz.onrender.com`.

### 3. Optional — switch on real AI

In your service, go to **Environment** → **Add Environment Variable**:

| Key | Value |
|---|---|
| `ANTHROPIC_API_KEY` | your key from console.anthropic.com |

Save, and Render redeploys. The dashboard badge changes from
`AI: OFFLINE MODE` to `AI: LIVE`.

**Never put the key in the code or in `render.yaml`.** It belongs in the
dashboard only.

---

## Two honest limitations of the free tier

**The app sleeps after 15 minutes of no visitors.** The next visit takes
about 50 seconds to wake it up. Before a demo, **open your URL a minute
early** so it is awake when the judges look at it.

**The database resets when the service restarts.** Render's free tier gives
you no permanent disk, so accounts and trades are lost on redeploy or after
a sleep. This is fine for a demo — you sign up live and everything works
during the session. To make data permanent later, add Render's free
PostgreSQL and point `DB_TYPE` at it.

---

## The safest plan for judging day

**Demo from your laptop, and treat the hosted URL as a bonus.**

Running `python app.py` locally has no cold start, keeps your database
between runs, and cannot be broken by conference wifi or a sleeping free
service. Hand judges the Render link so they can browse it themselves
afterwards.
