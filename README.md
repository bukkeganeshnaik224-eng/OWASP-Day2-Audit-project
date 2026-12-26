# TEN Day 2 – OWASP Top-10 Audit Checks

## Objective
Inspect sample insecure templates for common web security weaknesses, including SQL injection, cross-site scripting (XSS), and insecure direct object references (IDOR). This starter project demonstrates safer coding patterns and clear validation messages.

> Important: This project is a learning/demo implementation. It does not claim that TEN's supplied sample templates have been audited. Compare those templates with the checklist below and document the actual evidence you find.

## Requirements
- Python 3.10 or newer
- pip
- VS Code or another editor

## Setup

### Windows
```powershell
py -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
py init_db.py
py app.py
```

### Linux / macOS
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 init_db.py
python3 app.py
```

Open http://127.0.0.1:5000 in your browser.

## Try the validation
- Submit an empty username: the page should show `Username cannot be empty.`
- Submit `ganesh`: the sample user should be returned.
- Submit a username that does not exist: the page should show `User not found.`
- Submit more than 50 characters: the API should reject it.

You can also test the API:
```bash
curl "http://127.0.0.1:5000/user?username=ganesh"
curl "http://127.0.0.1:5000/user?username="
```

## Security review notes

### 1. SQL Injection
**Risk:** Building SQL statements by concatenating untrusted input can let input alter the query.

**Safer pattern used:** SQLite parameterized query (`WHERE username = ?`) with the value supplied separately.

**Audit evidence to record:** Identify the exact unsafe query in the supplied sample template, if present. Do not claim a finding without inspecting it.

### 2. Cross-Site Scripting (XSS)
**Risk:** Rendering untrusted input as HTML or script can cause browser-side script execution.

**Safer patterns used:** The browser demo displays returned text using `textContent`, not `innerHTML`. If rendering user content in a server-side template, use the template engine's escaping and avoid marking untrusted content as safe.

**Audit evidence to record:** Find where untrusted input is inserted into HTML, then determine whether context-appropriate output encoding is applied.

### 3. Insecure Direct Object Reference (IDOR)
**Risk:** A user may change an object ID and access another user's record if the server checks only that the record exists.

**Safer pattern demonstrated:** `/profile/<user_id>` compares the requested ID with a demo authenticated ID and returns 403 on mismatch.

**Important limitation:** `X-Demo-User-ID` is only a local teaching demonstration, not real authentication. In production, derive the identity from a verified session/token and enforce authorization on every object request.

## Input validation and error messages
The API checks for:
- Empty usernames (400)
- Usernames longer than 50 characters (400)
- Unknown usernames (404)
- Missing demo identity (401)
- Unauthorized profile access (403)

## IDOR demo
After starting the app, try:
```bash
curl -H "X-Demo-User-ID: 1" http://127.0.0.1:5000/profile/1
curl -H "X-Demo-User-ID: 1" http://127.0.0.1:5000/profile/2
```
The first request should succeed; the second should return 403. This header is deliberately a demo shortcut and must not be used as an authentication mechanism in a real deployment.

## Files
- `app.py` – Flask routes, input validation, parameterized query, demo authorization check.
- `init_db.py` – creates a local SQLite database with sample users.
- `templates/index.html` – simple browser form with safe text display.
- `requirements.txt` – Python dependency list.
- `screenshots/` – place your own screenshots of successful local tests here.

## Before submitting to TEN
1. Inspect the actual insecure templates supplied for the task.
2. Record each real finding with file name, relevant line/function, impact, and recommended fix.
3. Run the app and test the validation cases.
4. Capture your own screenshots and place them in `screenshots/`.
5. Update this README with your actual observations. Do not submit sample/demo observations as if they came from TEN's templates.

## Scope and safety
Use only the provided training files or systems you are authorized to test. This demo is intended for local learning.
