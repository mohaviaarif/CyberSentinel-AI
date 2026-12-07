# CyberSentinel AI

**A free, web-based tool that helps non-technical internet users in Pakistan check emails, links, and files for online threats.**

Final Year Project, BS Computer Science, COMSATS University Islamabad, Abbottabad Campus
Supervisor: Dr. Mazhar Ali | FYP grade: 4.0

- Live website: https://cybersentinell-frontend.vercel.app
- Backend API: https://cybersentinel-ai-backend.onrender.com

## 1. What It Is

CyberSentinel AI is a cybersecurity platform that works in the browser, so nothing needs to be installed. It uses machine learning and threat-intelligence APIs to check emails, links, and files, and it includes a Gmail Chrome extension. Its email model is trained to recognise scams that imitate Pakistani brands such as JazzCash, Easypaisa, HBL, and NADRA.

## 2. My Contribution

I designed, built, deployed, and tested the system end to end, using AI coding assistants for parts of the code. I understand each module and can explain how it works. A teammate prepared the documentation.

- **Backend:** Flask API, PostgreSQL schema (Supabase), and deployment on Render and Vercel.
- **Detection:** trained and validated the phishing email model, and integrated VirusTotal and AbuseIPDB.
- **Features:** Gmail Chrome extension, embedded link scanning, live file upload to VirusTotal, Admin Control Panel, email notifications, and PDF/Word scanning.
- **Testing after the FYP presentation (done independently):** ran an automated endpoint test script (`test_all_endpoints.py`), documented URL test cases, and performed 9 end-to-end user journeys. This found and fixed three problems:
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

The accuracy figures are for the **phishing email model only**, tested on 1,024 emails (80/20 train-test split).

| Metric | Result |
|---|---|
| Accuracy | 98.73% |
| Precision / Recall / F1 (phishing class) | 95% each |
| Errors | 6 false negatives, 7 false positives |
| Prediction speed | 8 ms per email |

Also delivered: 9 of 9 SRS modules, and 7 security layers (input sanitization, rate limiting, CORS, payload-size limits, hashing, `.env` configuration, logging).

## 5. Testing

I tested the live system independently as a QA exercise. The documents are in this repository:

- **31 test cases** covering the URL, email, file, login, and signup modules (positive, negative, boundary, and security cases)
- **3 exploratory testing sessions** (happy path, malformed input, and error recovery)
- **Bug reports** with steps, expected and actual results, severity, and a likely cause for each

Latest test status: 26 passed, 3 failed, 2 blocked by a live-server problem.

### Known issues

These are open and documented, not hidden:

- The URL analyzer can score a trusted domain (for example `accounts.google.com`) as "Suspicious", because the scoring has no reputation allowance for well-known domains.
- Some legitimate transactional and security-alert emails are flagged as phishing.
- On the live site, some scans fail with "Unable to reach server" while the same scans work locally.
- One generic error message is shown for several different failures.
- An oversized email shows a generic "Scan Failed" message instead of a size-limit message.
- Pasting plain text into the URL scanner is treated as a URL instead of being rejected.
- A scan of a brand-new file can need a manual retry if VirusTotal is slow.
- Signup can show a false error even though the account was created.

## 6. What I Learned

- QA is not a final step. The URL false positive and the VirusTotal 404 gap only appeared under real test conditions, not in the design.
- Deployment was harder than writing the detection modules: moving from SQLite to PostgreSQL, configuring Render and Vercel, and fixing CORS for the production domain.
- A system that works on localhost is not finished. Testing the live deployment found problems that local testing missed, and keeping the system running and recoverable is where much of the real work is.

## 7. Running It Locally

*Update the commands below so they match your project.*

```bash
# 1. Clone the repository
git clone https://github.com/mohaviaarif/CyberSentinel-AI.git
cd CyberSentinel-AI

# 2. Backend (Python / Flask)
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
# Create a .env file with your own API keys and database settings (see .env.example)
python app.py

# 3. Frontend (React), in a second terminal
cd frontend
npm install
npm start
```

You will need your own API keys for VirusTotal and AbuseIPDB. Never commit your `.env` file.

## 8. Links

- Live website: https://cybersentinell-frontend.vercel.app
- GitHub: https://github.com/mohaviaarif/CyberSentinel-AI
- Backend API: https://cybersentinel-ai-backend.onrender.com
