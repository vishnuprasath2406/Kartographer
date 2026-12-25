# E-commerce checkout tests (Playwright + Python)

End-to-end tests for the demo store in `docs/`. Before running `pytest`, start it in a second terminal:
`python -m http.server 8000 -d docs`

## Run
    python -m venv .venv
    source .venv/bin/activate        # Windows: .venv\Scripts\activate
    pip install -r requirements.txt
    playwright install chromium
    pytest                           # all tests
    pytest -m smoke --headed         # watch the main purchase

On failure, open the trace: `playwright show-trace test-results/<folder>/trace.zip`

## Coverage (9 test runs)
- Login: locked user, wrong password, missing username, missing password
- Purchase: cart contents, item total, total = item total + tax, confirmation
- Cart: removing an item
- Checkout form: each required field

Not covered: sorting, other browsers, mobile sizes, visual checks, payment (the store has none).

## Interview notes
- **Locators:** `data-test` IDs and roles survive layout changes better than long CSS or XPath.
- **Waits:** no `sleep()`. Actions auto-wait and `expect()` retries until a timeout.
  `locator.all()` does not wait, so the test first asserts the item count.
- **Page objects:** selectors and actions live in `pages/`; assertions stay in tests.
- **Flaky tests:** each test gets a fresh browser context, so no shared cart or login.
  Diagnose with traces before considering retries.
- **Money:** `Decimal` avoids floating-point rounding errors.

## Exploratory idea
Try checking out with an empty cart. If the store allows it, write it up as a bug report
with steps, expected result, actual result and severity.
