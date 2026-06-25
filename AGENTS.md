# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is
This is a **Selenium + Cucumber (BDD) + TestNG/JUnit UI & API test-automation framework** (Java 21, Maven). It is *not* a deployable product — it drives a remote third-party SaaS, the Vodafone Albania **"dnext"** platform, in a UAT environment. Test/source layout: production helpers in `src/main/java/com/utilities`, page objects + step definitions + feature files + runners in `src/test`. Config lives in `configuration.properties` at the repo root.

### System under test is remote and NOT reachable from the cloud VM
All target endpoints (`*.uat.dnext.al.vodafone.com`) and the MongoDB Atlas instance (`mongo-dnext-uat...`) are private UAT hosts that require Vodafone corporate VPN. From the cloud VM they are unreachable (TCP connection reset). Therefore the **live GUI/API scenarios cannot pass here** — they fail at the network layer, not because of the framework. Do not treat that as an environment/setup bug.

### What CAN be run/verified locally (no VPN needed)
- Compile everything: `mvn -q clean test-compile`
- Validate all BDD step wiring without hitting the SUT: `mvn test -Dtest=CukesRunner -Dcucumber.execution.dry-run=true -Dsurefire.failIfNoSpecifiedTests=false` (dry-run resolves features→step definitions in-process).
- The Selenium browser stack itself works: Chrome is pre-installed and `WebDriverManager` auto-resolves the matching chromedriver at runtime (needs internet). The project's own `com.utilities.Driver` factory launches Chrome successfully.

### Running the real test suite
- Full run (Surefire runs `CukesRunner` + `FailedTestRunner`): `mvn clean test`
- With HTML/cucumber report: `mvn clean verify` (report under `target/`).
- These only succeed when the dnext UAT endpoints + MongoDB are reachable (VPN).

### Headless / browser notes
- Default `is_headless=false` in `configuration.properties`. `Driver.chromeOptions()` *removes* `--headless=new` when `is_headless=false`, so for any headless/CI run set `is_headless=true`. Existing `chrome_options` already include `--no-sandbox` and `--headless=new`.
- Browser is selected by the `browser` property (`chrome` default; `firefox`/`safari` also supported).

### Misc
- No linter is configured. No local servers/databases to start (everything is remote).
- Pre-existing repo defect (not env-related): 3 "VTV Activation" scenarios reference an undefined step (`User clicks the Collected radio button ... on Shopping Cart Page`); it surfaces as 3 errors even in dry-run.
- `mvn` is the build/dependency tool; deps resolve from Maven Central (no lockfile).
