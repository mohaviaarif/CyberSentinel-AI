# CyberSentinel AI

**A free, web-based tool that helps non-technical internet users in Pakistan check emails, links, and files for online threats.**

Final Year Project, BS Computer Science, COMSATS University Islamabad, Abbottabad Campus
Supervisor: Dr. Mazhar Ali | FYP grade: 4.0

- Live website: https://cybersentinell-frontend.vercel.app
- Backend API: https://cybersentinel-ai-backend.onrender.com

> The backend runs on a free hosting tier, so the first request after a quiet period can take 30 to 60 seconds while the server wakes up.

## 1. What It Is

CyberSentinel AI is a cybersecurity platform that works in the browser, so nothing needs to be installed. It uses machine learning and threat-intelligence APIs to check emails, links, and files, and it includes a Gmail Chrome extension. Its email model is trained to recognise scams that imitate Pakistani brands such as JazzCash, Easypaisa, HBL, and NADRA.

## 2. My Contribution

I led the development, integration, deployment, and testing of the system. A teammate prepared the documentation.

- **Backend:** Flask API, database layer (SQLite locally, PostgreSQL on Supabase in production), and deployment on Render and Vercel.
- **Detection:** trained and validated the phishing email model, and integrated VirusTotal and AbuseIPDB.
- **Features:** Gmail Chrome extension, embedded link scanning, live file upload to VirusTotal, Admin Control Panel, email notifications, and PDF/Word scanning.
- **Testing after the FYP presentation (done independently):** tested the live system end to end. This found and fixed three problems:
  - a false positive in the URL analyzer, where the automatically added `http://` triggered the "no HTTPS" penalty;
  - the VirusTotal 404 gap for new files;
  - a Google Terms of Service email wrongly flagged as phishing, fixed with a trusted-sender whitelist in the extension.

## 3. The Three Detection Modules

| Module | How it works |
|---|---|
| **Phishing email** | Logistic Regression with hybrid TF-IDF: word-level (1-3 n-grams, 30,000 features) plus character-level (3-6 n-grams, catches tricks like `payp4l`). Trained on a Kaggle dataset plus 200 synthetic Pakistani phishing samples. |
| **Malicious URL** | Rule-based, not machine learning. Scores 10 structural features (IP as domain, `@` symbol, suspicious keywords, no HTTPS, and others); a score of 4 or more is flagged malicious. AbuseIPDB adds a live IP reputation check. |
| **Malware scan** | Computes a SHA-256 hash of the file and checks it against VirusTotal (70+ antivirus engines). The file is deleted right after hashing. Files that VirusTotal has never seen are uploaded to it for live analysis. |

## 4. Results

The accuracy figures are for the **phishing email model only**, tested on 1,024 emails (80/20 train-test split, 131 phishing and 893 legitimate).

| Metric | Result |
|---|---|
| Accuracy | 98.73% |
| Precision / Recall / F1 (phishing class) | 95% each |
| Errors | 6 false negatives, 7 false positives |
| Prediction speed | 8 ms per email |

Also delivered: 9 of 9 SRS modules, and 7 security layers (input sanitization, rate limiting, CORS, payload-size limits, hashing, `.env` configuration, logging).

## 5. Run It Locally

You need Python 3.11, Node 18 or newer, and your own API keys for VirusTotal and AbuseIPDB.

**Backend (Flask), runs on port 5000**

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # Mac/Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env           # then fill in your own values
python app.py
```

**Frontend (React), runs on port 3000**

```bash
cd cybersentinell-frontend
npm install
npm start
```

The frontend reads `REACT_APP_API_URL` and falls back to `http://localhost:5000`, so nothing needs configuring locally.

**Chrome extension (Gmail):** open `chrome://extensions`, turn on Developer mode, click "Load unpacked", and select the `chrome-extension/` folder.

**Environment variables** (see `backend/.env.example`; never commit your real `.env`):

| Variable | Purpose |
|---|---|
| `VIRUSTOTAL_API_KEY` | File scanning |
| `ABUSEIPDB_API_KEY` | URL reputation check |
| `DATABASE_URL` | Empty means local SQLite; a `postgresql://` URL means production |
| `ALLOWED_ORIGIN` | Allowed frontend origins, comma-separated |
| `ADMIN_EMAILS` | Admin accounts, comma-separated |
| `SMTP_EMAIL`, `SMTP_PASSWORD`, `SMTP_HOST`, `SMTP_PORT` | Optional email alerts |

## 6. Deployment

- **Backend on Render:** root directory `backend`, build command `pip install -r requirements.txt`, start command `gunicorn app:app`, plus the environment variables above. Set `PYTHON_VERSION` to 3.11.9.
- **Frontend on Vercel:** root directory `cybersentinell-frontend`, set `REACT_APP_API_URL` to the Render URL, and set `CI=false`.
- **Database on Supabase:** use the session-pooler connection string as `DATABASE_URL`.

## 7. Repository Layout

```
backend/                  Flask API: routes, detection services, database layer, trained model
cybersentinell-frontend/  React app
chrome-extension/         Gmail scanner (Manifest V3)
datasets/                 Training and validation data
docs/                     Architecture, test results, and QA documents
render.yaml               Render deployment settings
```

## 8. Testing

I tested the live system independently as a QA exercise. The documents are in `docs/qa/`:

- **36 test cases** covering the URL, email, file, login, signup, history, and extension features (positive, negative, boundary, and security cases)
- **3 exploratory testing sessions** (happy path, malformed input, and error recovery)
- **11 bug reports** with steps, expected and actual results, severity, and a likely cause for each

The repository also includes a simple endpoint test script, `backend/test_all_endpoints.py`, which needs the server running locally.

### Known issues

These are open and documented, not hidden:

- The URL analyzer can score a trusted domain (for example `accounts.google.com`) as "Suspicious", because the scoring has no reputation allowance for well-known domains.
- Some legitimate transactional and security-alert emails are flagged as phishing.
- On the live site, some scans fail with "Unable to reach server" while the same scans work locally. A slow wake-up of the free-tier server is the most likely cause.
- One generic error message is shown for several different failures.
- An oversized email shows a generic "Scan Failed" message instead of a size-limit message.
- Pasting plain text into the URL scanner is treated as a URL instead of being rejected.
- A scan of a brand-new file can need a manual retry if VirusTotal is slow.
- Signup can show a false error even though the account was created.

### Known limitations

- Authentication and access control are at demo level and are being improved. Please do not use real or sensitive data in the live demo.
- File type is checked by extension, not by content.

## 9. What I Learned

- QA is not a final step. The URL false positive and the VirusTotal 404 gap only appeared under real test conditions, not in the design.
- A fix can create a new bug. A trusted-sender whitelist added to stop one false alarm later turned out to trust far too many senders, and my own testing caught it.
- Deployment was harder than writing the detection modules: moving from SQLite to PostgreSQL, configuring Render and Vercel, and fixing CORS for the production domain.
- A system that works on localhost is not finished. Testing the live deployment found problems that local testing missed.

## 10. License

MIT License (add a `LICENSE` file). The datasets keep their original licenses.

## 11. Links

- Live website: https://cybersentinell-frontend.vercel.app
- GitHub: https://github.com/mohaviaarif/CyberSentinel-AI
- Backend API: https://cybersentinel-ai-backend.onrender.com
