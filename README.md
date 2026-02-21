# SauceDemo BDD Automation Framework

A clean, maintainable automation foundation built with real-world
stability in mind

------------------------------------------------------------------------

## Why I Built It This Way

This project implements an end-to-end BDD automation framework for the
SauceDemo application using Python, Behave, and Selenium WebDriver.

While the assignment required only two scenarios, I approached it as if
I were laying the groundwork for a long-term regression suite.

In my experience, automation doesn't fail because selectors are wrong.\
It fails because:

Structure isn't scalable\
Synchronization isn't reliable\
Responsibilities are mixed\
Tests become hard to maintain

So instead of just "making it work", I focused on making it sustainable.

This framework reflects how I would start automation in a real team.

------------------------------------------------------------------------

## Framework Structure

/features → Business-readable Gherkin scenarios\
/steps → Step definitions (no UI locators here)\
/pages → Page Objects (UI logic centralized)\
/ support → Driver setup, hooks, waits, logging, DB utility\
/ config → Environment configuration\
/ testdata → Externalized JSON test data

### Why this separation matters

When automation grows, clarity becomes more important than speed.

Feature files describe behavior --- not technical detail.\
Step definitions coordinate actions --- but never touch locators.\
Page Objects own UI interaction logic.\
Utilities prevent duplication.\
Configuration prevents hardcoding.\
Test data remains external for flexibility.

If the UI changes tomorrow, I update the Page Object layer --- not the
scenarios.

That's how automation stays healthy over time.

------------------------------------------------------------------------

## Scenarios Implemented

### 1️⃣ Happy Path -- End-to-End Purchase Flow

Flow automated:\
Login → Add product → Cart → Checkout → Order confirmation

What is validated:\
Successful login (Products page genuinely loads)\
Cart badge reflects correct item count\
Order confirmation page is visible

This test doesn't just click through steps --- it verifies meaningful
state changes.

------------------------------------------------------------------------

### 2️⃣ Negative Scenario -- Invalid Login

Validated:\
Proper error message is displayed\
User remains on the login page

This ensures authentication boundaries behave correctly.

------------------------------------------------------------------------

## Locator Strategy for Adding "Sauce Labs Backpack"

Implemented Locator:

(By.XPATH, "//div\[text()='Sauce Labs Backpack'\]/ancestor::div[@class
='inventory_item']//button")

Why I chose this strategy:

Anchored to visible product name\
Scoped within the product container\
Avoids index-based assumptions\
Independent of product order\
Avoids brittle absolute paths

Fallback Option:

(By.ID, "add-to-cart-sauce-labs-backpack")

------------------------------------------------------------------------

## Wait Strategy & Stability

I implemented a centralized WaitUtils class.\
Used explicit waits for visibility and clickability.\
Avoided hard-coded sleeps entirely.

This ensures synchronization is based on application state --- not
timing guesses.

------------------------------------------------------------------------

## Database Validation Design

Although SauceDemo does not provide database access, I included a DB
utility abstraction to demonstrate how UI validation would integrate
with backend verification in a real system.

Conceptual Example:

order_id = checkout_page.get_order_id()\
db = DBUtility()\
db.connect()\
query = f"SELECT status FROM orders WHERE order_id = '{order_id}'"\
result = db.execute_query(query)\
assert result\[0\]\["status"\] == "COMPLETED"\
db.close()

------------------------------------------------------------------------

## Engineering Decisions

Why Page Object Model?\
It isolates UI changes from test logic.

Why External Test Data?\
Keeps steps readable\
Avoids hardcoding credentials\
Supports data-driven expansion

------------------------------------------------------------------------

## CI/CD Readiness

Headless execution supported\
Environment-driven configuration\
Automatic log and screenshot capture

Example:\
HEADLESS=true behave

------------------------------------------------------------------------

## Improvements With More Time

Integrate structured reporting (e.g., Allure).\
Implement parallel execution.

------------------------------------------------------------------------

## AI Usage Disclosure

AI assistance was used for architectural brainstorming, documentation
refinement, and structuring the database validation explanation.

All automation code was manually implemented, executed, debugged, and
validated.

------------------------------------------------------------------------

## Final Perspective

This framework was built not just to automate two scenarios, but to
demonstrate clean architecture, stability-focused automation, thoughtful
locator strategy, scalability awareness, and practical QA engineering
maturity.

My goal was to reflect how automation should be built in a real-world
team --- maintainable, predictable, and structured.

------------------------------------------------------------------------

## Prerequisites

-   Python 3.x installed\
-   pip (Python package manager)\
-   Google Chrome browser\
-   Compatible ChromeDriver\
-   Internet connection (for dependency installation)

------------------------------------------------------------------------

## Installation Steps

1.  Clone the repository:

    git clone `<repository_url>`{=html}

2.  Navigate to the project directory:

    cd `<project_folder>`{=html}

3.  Create a virtual environment:

    python -m venv venv

4.  Activate the virtual environment:

    Windows: venv`\Scripts`{=tex}`\activate`{=tex}

    Mac/Linux: source venv/bin/activate

5.  Install dependencies:

    pip install -r requirements.txt

------------------------------------------------------------------------

## How to Execute Tests

Run all scenarios:

behave

Run in headless mode:

HEADLESS=true behave

Run specific tag:

behave -t @smoke

Run a specific feature file:

behave features/`<feature_name>`{=html}.feature

------------------------------------------------------------------------

## Assumptions

-   SauceDemo standard test credentials are used for execution\
-   Chrome browser is the default execution browser\
-   Database validation is conceptual (no direct DB access provided)\
-   Tests are executed in a clean test environment\
-   ChromeDriver version matches installed Chrome browser

------------------------------------------------------------------------

## Where logs/screenshots are stored

-   Logs are generated under the project logs directory (if logging is
    enabled in configuration).\
-   Screenshots are automatically captured on test failure.\
-   Failure screenshots are stored inside the screenshots directory
    within the project root.
