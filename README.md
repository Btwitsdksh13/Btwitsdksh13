# Daksh Arora

**Java backend development · Spring Boot · SQL · REST APIs**

I’m Daksh, based in Bengaluru. I use small software projects to explore how services handle retries, concurrency and partial failures.

## [PayFlow](https://github.com/Btwitsdksh13/payflow) · Banking simulator

A transfer goes through, but the response never reaches the client. Should a retry move the money again? This AI-assisted learning project explores idempotency, ledger entries and Kafka notifications with simulated accounts.

**Java 21 · Spring Boot · Angular · MySQL · Kafka · Docker**

[Watch the 67-second UI demo](https://github.com/Btwitsdksh13/payflow/blob/main/payflow-demo.mp4) · [Source, tests and local setup](https://github.com/Btwitsdksh13/payflow#readme)

[![PayFlow account dashboard with simulated balances](https://raw.githubusercontent.com/Btwitsdksh13/payflow/main/dashboard.png)](https://github.com/Btwitsdksh13/payflow)

## How a transfer moves through PayFlow

1. The Angular client submits a transfer with an idempotency key.
2. The transaction service coordinates the request with the account service, which records the balance changes and ledger entries in MySQL.
3. The notification service consumes Kafka events to generate account alerts.

The video uses simulated data in the browser. To run the services locally, follow the Docker Compose instructions in the repository.

## More projects

| Repository | Focus |
| --- | --- |
| [Spring Boot CRUD API](https://github.com/Btwitsdksh13/SpringBootCrudApiProject) | REST endpoints and product data from Fake Store API |
| [PixWipe](https://github.com/Btwitsdksh13/PixWipe) | Image background removal with Spring Boot and React |
| [API Test Automation](https://github.com/Btwitsdksh13/Api-Test-Automation) | Java, REST Assured, TestNG and GitHub Actions |

## Engineering experience

As an SDET at PharmEasy, I’ve validated 60+ APIs and service integrations and automated 17 scenarios with REST Assured and Playwright. My internship at LG Electronics introduced me to Java and Spring Boot.

[LinkedIn](https://www.linkedin.com/in/btwitsdksh/) · [LeetCode](https://leetcode.com/u/Btwitsdksh/)
