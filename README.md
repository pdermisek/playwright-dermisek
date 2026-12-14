# Formula 1 E2E Tests with Playwright

Automated end-to-end tests for the official [Formula 1](https://www.formula1.com/) website. The tests are written in TypeScript with [Playwright](https://playwright.dev/) and use the **Page Object Model (POM)**.

---

## 📝 Test Cases

| ID | Spec file | Test case | Expected result |
| :--- | :--- | :--- | :--- |
| TC-01 | `home.spec.ts` | Load homepage and accept cookie consent banner | Cookie banner closes, page title contains `"F1"`, and main navigation bar is visible |
| TC-02 | `navigation.spec.ts` | Navigate through main menu links (`Schedule`, `Results`, `Drivers`, `Teams`) | User is redirected to the corresponding URL and the matching page heading (`h1`) is displayed |
| TC-03 | `schedule.spec.ts` | View race schedule and filter by season | Race cards for the selected season are displayed with Grand Prix location and event dates |
| TC-04 | `results.spec.ts` | Open Driver Standings table on Results page | Standings table is visible with columns for position, driver name, team, and points |
| TC-05 | `drivers.spec.ts` | Open a selected driver profile (parameterized) | Driver detail page loads showing their racing number, nationality, and current team |
| TC-06 | `teams.spec.ts` | Open a selected constructor page (parameterized) | Constructor page loads displaying the team name, car details, and both active drivers |
| TC-07 | `news.spec.ts` | Open the first featured article in Latest News | User is redirected to the article page (`/en/latest/article/...`) with the article title and body text |
| TC-08 | `login.spec.ts` | Log in with valid email and password | User is successfully authenticated, redirected back to the homepage, and user profile icon is visible |
| TC-09 | `login.spec.ts` | Log in with invalid email or wrong password | Authentication fails, an error message is displayed, and the user remains on the Sign In form |
| TC-10 | `login.spec.ts` | Submit login form with empty email or password fields | Validation error message is shown for the required field(s) and form submission is blocked |
