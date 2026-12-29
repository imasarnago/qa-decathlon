# qa-decathlon
# Selenium QA Web Automation

End-to-end web test automation framework built with **Java** and **Selenium WebDriver**, using the **Page Object Model (POM)** and a **DriverFactory** to manage browser sessions.

The framework is demonstrated on [Decathlon](https://decathlon.com.ar/?srsltid=AY6E960fw8wzoldSzHJe2jRCrvKlD95U3T7b2XpBBi8R3km0DVlT8X_9), a public practice e-commerce site designed for automation testing.

## Tech stack

- Java 17
- Selenium WebDriver
- JUnit 5
- Maven
- Git & GitHub

## Project structure

```
src
├── main/java/.../core
│   └── DriverFactory.java        # Creates and configures the WebDriver (browser selectable)
├── main/java/.../pages
│   ├── LoginPage.java
│   ├── InventoryPage.java
│   ├── CartPage.java
│   └── CheckoutPage.java
└── test/java/.../tests
    ├── LoginTests.java
    ├── CartTests.java
    └── CheckoutTests.java
```

## How it works

- **Page Object Model:** each page of the application is a class that holds its locators and the actions a user can perform on it. Tests only call these actions, so a UI change is fixed in one place instead of in every test.
- **DriverFactory:** a single place that creates the WebDriver for the chosen browser, so tests never instantiate drivers directly.
- **Explicit waits:** the pages wait for elements to be ready instead of using fixed sleeps, which keeps tests stable.

## Test cases

| ID | Scenario | Steps | Expected result |
|----|----------|-------|-----------------|
| TC-01 | Valid login | Log in with `standard_user` / `secret_sauce` | The Products page is displayed |
| TC-02 | Locked-out user | Log in with `locked_out_user` / `secret_sauce` | Error message: *Epic sadface: Sorry, this user has been locked out.* |
| TC-03 | Invalid password | Log in with `standard_user` and a wrong password | Error message: *Epic sadface: Username and password do not match any user in this service* |
| TC-04 | Add product to cart | Log in, add one product | Cart badge shows `1` and the product appears in the cart |
| TC-05 | Complete checkout | Log in, add a product, go to checkout, fill in first name, last name and postal code, finish | Confirmation message: *Thank you for your order!* |

## Running the tests

Requirements: JDK 17+, Maven and Google Chrome.

```bash
git clone https://github.com/imasarnago/selenium-qa-web-automation.git
cd selenium-qa-web-automation
mvn test
```

Test results are generated in `target/surefire-reports/`.

## Author

Imanol Carrozzo Sarnago – Computer Science student at FaMAF, UNC.
[GitHub](https://github.com/imasarnago)



Comando util para inicializar proyecto selenium:

mvn archetype:generate \
  -DgroupId=com.empresa.qa \
  -DartifactId=selenium-qa \
  -Dversion=1.0-SNAPSHOT \
  -DarchetypeArtifactId=maven-archetype-quickstart \
  -DinteractiveMode=false

mv selenium-qa/pom.xml selenium-qa/src .
rmdir selenium-qa