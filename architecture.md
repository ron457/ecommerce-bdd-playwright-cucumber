# E-commerce BDD test framework

This framework tests shopping journeys on the Practice Software Testing ToolShop demo. Gherkin describes each journey in everyday language. Cucumber runs the scenarios, and Playwright drives the browser through a TypeScript page object.

## How a scenario runs

flowchart TD
    CMD["npm test or a tagged npm command"] --> RUN["Cucumber loads features and step definitions"]
    RUN --> BEFORE["Before hook opens a fresh Chromium session"]
    BEFORE --> STEP["Cucumber executes a Gherkin step"]
    STEP --> PAGE["ShopPage performs browser actions and checks the result"]
    DATA["Assets/test-data/shop-data.json"] --> PAGE
    PAGE --> SHOT["AfterStep saves a screenshot and attaches it to the result"]
    SHOT --> NEXT{"Another step to execute?"}
    NEXT -->|Yes| STEP
    NEXT -->|No| AFTER["After hook closes the browser"]
1. `npm test` starts Cucumber. `cucumber.cjs` loads feature files from `tests/features/` and TypeScript step definitions from `tests/step-definitions/`.
2. Before each scenario, the `Before` hook in `shop.steps.ts` launches Chromium in a visible browser window with a 250 ms action delay. It creates a fresh browser context, page, and `ShopPage` instance.
3. Each Gherkin step calls a method in `tests/pages/shop.page.ts`. This page object defines browser actions, selectors, and assertions. It reads test inputs from `Assets/test-data/shop-data.json`.
4. After each executed step, the `AfterStep` hook saves a full-page screenshot under `reports/screenshots/` and attaches it to the Cucumber result. The page object also saves screenshots at selected checkpoints.
5. The `After` hook closes the browser at the end of the scenario.

## Scenarios and checks

| Tags | What the implementation checks |
| --- | --- |
| `@smoke @cart` | Browses the homepage navigation, opens the first product card, adds the product to the cart, checks the success alert, and opens the cart. |
| `@login @auth` | Submits the configured credentials, navigates to the homepage, and checks that the Home navigation element is visible. |
| `@register @auth` | Submits the configured registration details, navigates to the homepage, and checks that the Home navigation element is visible. |
| `@checkout @regression` | Submits credentials and expects the signed-in checkout control to appear within 30 seconds. Continues through billing, payment, and order confirmation. |
| `@checkout-guest @regression` | Submits credentials and expects a login rejection within 10 seconds. Continues as a guest and checks the final order confirmation. |

The cart scenario ends after opening the cart. Item identity, quantity, and price are outside its current assertions. The standalone login and registration scenarios check a public homepage element, so that final check alone cannot establish that the user signed in successfully.

## Checkout behaviour

    flowchart TD
        START["Add a product to the cart and proceed to checkout"] --> PATH{"Which scenario is running?"}
    
        PATH -->|Authenticated checkout| AUTH["Submit the configured credentials"]
        AUTH --> CONTROL{"Signed-in checkout control appears within 30 seconds?"}
        CONTROL -->|Yes| BILL["Enter billing details"]
        CONTROL -->|No| FAIL["Step fails"]
    
        PATH -->|Guest checkout| GUEST["Submit the configured credentials"]
        GUEST --> ERROR{"Invalid email or password appears within 10 seconds?"}
        ERROR -->|No| FAIL
        ERROR -->|Yes| CAPTURE["Capture the rejection and select Continue as Guest"]
        CAPTURE --> DETAILS["Enter guest details and verify the displayed guest name"]
        DETAILS --> BILL
    
        BILL --> PAY["Select cash on delivery and click Finish"]
        PAY --> VERIFY["Check the payment success message"]
        VERIFY --> FINISH["Click Finish again and verify the order confirmation"]
Authenticated and guest checkout run as separate scenarios. Each starts in a fresh browser session, selects a product, adds it to the cart, and proceeds to checkout.

**Authenticated checkout.** After submitting the login form, the test waits for the signed-in checkout control (`proceed-2`). If the control does not appear within 30 seconds, the step fails.

**Guest checkout.** After submitting the login form, the test waits for the message `Invalid email or password`. Seeing that message is an expected part of this scenario. The test captures the screen, selects **Continue as Guest**, and submits the guest details. It then verifies the displayed guest name and the **Billing Address** heading. If the expected login rejection does not appear within 10 seconds, the step fails.

Both scenarios read the same login credentials while expecting different sign-in outcomes. For a single run, use the tag that matches the configured account state. Reliable execution of both scenarios in one regression run requires independently controlled sign-in outcomes.

**Order confirmation.** Both paths fill in the billing address and select cash on delivery. The test clicks **Finish**, checks that the payment success message appears, then clicks **Finish** again and checks for confirmation text beginning with `Thanks for your order! Your`.

## Running tests and generating reports

| Command | What it does |
| --- | --- |
| `npm test` | Runs all five Cucumber scenarios. |
| `npm run test:checkout` | Runs authenticated checkout. |
| `npm run test:checkout-guest` | Runs guest checkout. |
| `npm run test:regression` | Runs the two checkout scenarios tagged `@regression`. |
| `npm run report` | Generates an HTML report under `reports/html-report/` from the Cucumber JSON output. |

Cucumber writes its results to `reports/cucumber-report.json`. The `test:regression:report` script uses Windows cleanup commands and starts HTML report generation only after cleanup and the regression run both exit successfully.

The browser and operating-system labels in `report.ts` are fixed values. The report generation timestamp is recorded when the report is built.

## GitHub Actions

flowchart TD
    subgraph CUC["Cucumber scenarios"]
        LOCAL["npm test or npm run test:regression"] --> RUN["Cucumber runs the selected Gherkin scenarios"]
        RUN --> JSON["reports/cucumber-report.json"]
        RUN --> PNG["reports/screenshots/"]
        JSON --> GEN["npm run report"]
        GEN --> HTML["reports/html-report/"]
    end

    subgraph CI["GitHub Actions"]
        EVENT["Push to main or master, or pull request targeting either"] --> INSTALL["Install dependencies and browsers on Ubuntu"]
        INSTALL --> TEST["npx playwright test"]
        TEST --> UPLOAD["Attempt to upload playwright-report/ unless cancelled"]
    end
The workflow in `.github/workflows/playwright.yml` runs on pushes to `main` or `master` and on pull requests targeting either branch. On Ubuntu, it installs dependencies with `npm ci`, installs Playwright browsers and system dependencies, and runs `npx playwright test`.

The root `playwright.config.ts` defines Chromium, Firefox, and WebKit projects for Playwright Test. After a non-cancelled run, the workflow attempts to upload `playwright-report/` with a 30-day retention period.

The five Gherkin scenarios use the separate Cucumber entry point described above. The current workflow contains no Cucumber execution or Cucumber report upload step.
