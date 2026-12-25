# 🧭 Kartographer

**Mapping the shopper's journey, from login to order confirmation.**

End-to-end checkout testing with Playwright and Python, run against a demo home-goods store included in this repository.

## ✨ Highlights
- **Full user journey:** login, cart, checkout and confirmation
- **Page Object Model:** page actions kept separate from test assertions
- **Stable tests:** `data-test` locators, auto-waiting assertions and no fixed sleeps
- **Continuous integration:** GitHub Actions runs the suite on pushes to `main` and on pull requests
- **Published results:** an HTML test report is deployed to GitHub Pages under `/report/`

## ✅ Test coverage
| Area | What is checked | Runs |
|---|---|---|
| Login | Locked user, wrong password, missing username or password | 4 |
| Purchase | Cart contents, item total, tax plus total, confirmation | 1 |
| Cart | Removing an item | 1 |
| Checkout form | Each required field | 3 |

**Not yet covered:** other browsers, mobile screen sizes and visual checks.

## 🛠️ Tech stack
Python · Playwright · pytest · pytest-html · GitHub Actions · HTML, CSS and JavaScript

## 📁 Structure
    docs/      demo store (published with GitHub Pages)
    pages/     page objects
    tests/     test cases
    .github/   CI workflow

## 🚀 Run locally
    python -m venv .venv
    source .venv/bin/activate        # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    playwright install chromium

Start the store in one terminal:

    python -m http.server 8000 -d docs

Run the tests in a second terminal (with the same environment activated):

    pytest                           # all tests
    pytest -m smoke --headed         # watch the main purchase

To inspect a failure: `playwright show-trace test-results/<folder>/trace.zip`

## ℹ️ About the store
The store is a front-end demo built for testing. No payments are taken and no data is stored.
Demo login: `standard_user` / `secret_sauce`
