# Rahul Sharma

**Automation Engineer** — Playwright · Python · Pytest · CI/CD

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rahul-sharma-65093b1b9)
[![Email](https://img.shields.io/badge/Email-fastasf48%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white)](mailto:fastasf48@gmail.com)

Automation Engineer with 4+ years in Software Quality Assurance — 1 year in
manual testing, then 3+ years designing and building test automation
frameworks. Currently a Software Engineer II at Alert Enterprise, leading
the migration of a legacy Selenium suite to Playwright + Python + Pytest
for enterprise Physical Identity & Access Management (PIAM) workflows.

## What I work with

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat&logo=openjdk&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=flat&logo=selenium&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat&logo=pydantic&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat&logo=microsoftsqlserver&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

Test automation framework design, Page Object Model architecture, pytest
fixtures/markers/parameterization, REST API testing (`APIRequestContext`,
`Requests`, `jsonschema`, `Faker`), database validation with SQLAlchemy,
CI/CD integration (Jenkins, GitHub Actions), and AI quality engineering:
evaluating LLM and RAG apps with LLM-as-a-judge, DeepEval and drift tracking.

## Featured projects

**[LLM & RAG Evaluation ("AI-as-a-Judge") Framework](https://github.com/fastasf48-hash/llm-rag-eval-framework)**
A Pytest harness that tests a RAG customer-support bot for hallucinations,
context and answer relevance, prompt injection (8 direct and 2 indirect
attacks via poisoned documents) and latency regressions. Deterministic
assertions run alongside a rubric-based Claude judge exposed as DeepEval
metrics; every run is stored with SQLAlchemy so score, p95-latency and
cost drift are flagged against a rolling baseline. Adds token/cost
tracking, case-level run diffs, a human review queue that measures judge
agreement, and a Streamlit dashboard. Runs fully offline with no API key,
and gates GitHub Actions CI with a sticky PR report.

**[RAG-Powered Test Case & Edge-Case Generator](https://github.com/fastasf48-hash/RAG-Powered-Test-Case-Edge-Case-Generator)**
Turns an OpenAPI spec, Jira tickets and an existing Pytest/Playwright
codebase into ready-to-run tests written in that repo's own style. Code is
chunked by function and class into a Chroma vector index and retrieved per
endpoint; boundary and negative payloads (max length + 1, minimum − 1,
missing fields, injection strings) are computed from the schema rather
than guessed by the LLM; Claude returns Pydantic-validated output with
each test traced to its Jira ticket. Ships as a CLI, a local web UI and a
GitHub Action that generates tests for endpoints changed in a PR. On the
demo API it caught all 3 planted bugs with no false alarms.

**[AI Test Failure Analyzer for Playwright](https://github.com/fastasf48-hash/AI-Test-Failure-Analyzer-For-Playwright)**
A Playwright + pytest tool that automatically captures screenshots, video,
traces, console/network logs, and stack traces on every test failure, with
a free rule-based classifier for instant triage. Adds an opt-in AI analysis
layer (pluggable OpenAI/Claude) that returns a schema-validated root-cause
report — confidence, severity, suggested fix, improved locator. Streamlit
dashboard, pytest-html/Allure reporting, and a GitHub Actions CI pipeline
that never spends an API call without explicit action.

**[Playwright + Python Test Automation Framework](https://github.com/fastasf48-hash/playwright-pytest-automation-framework)**
A personal end-to-end automation framework built around the Page Object
Model, pytest fixtures, and parameterized test data, with API testing
utilities, configurable environment handling, and structured logging.

**[Playwright Accessibility Toolkit](https://github.com/fastasf48-hash/playwright-accessibility-toolkit)**
Automated WCAG accessibility scanning for Playwright, built directly on a
vendored axe-core engine rather than a third-party wrapper. Groups
violations by severity, gates CI on a configurable threshold, and ships
with real fixture-page tests proving both violation detection and a
clean pass on accessible markup — relevant to compliance-driven QA work
like the PIAM systems I test at Alert Enterprise.

## Experience

**Software Engineer II**, Alert Enterprise — Jul 2024–Present
Leading the migration of a legacy Selenium suite to Playwright + Python +
Pytest; built a modular POM framework with reusable API and database
validation layers, integrated into Jenkins CI/CD.

**Software Engineer I**, Alert Enterprise — Jan 2022–Jun 2024
Validated enterprise PIAM workflows (Apache NiFi, ZooKeeper, Tomcat, MS SQL
Server); built Selenium regression suites; achieved a 98% defect detection
rate.

---

Reach me at [fastasf48@gmail.com](mailto:fastasf48@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/rahul-sharma-65093b1b9).
