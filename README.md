# Awesome-Code-Quality-Platform

## Top Code Quality Platform Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**

*Focused on Static Analysis, Code Smells, Technical Debt, Security Vulnerabilities, Maintainability & Continuous Code Inspection*

**Last updated: August 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Code Quality**. These tools analyze source code for bugs, vulnerabilities, code smells, duplication, complexity, and maintainability issues, often integrating directly into CI/CD pipelines and pull-request workflows.



**Examples** include SonarQube, DeepSource, Codacy, CodeScene, Semgrep, CodeClimate, Qodana, LGTM / GitHub Code Scanning, Kiuwan, and CAST Highlight (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active static analysis engine, linter ecosystem, and self-hosted platform. The open-source landscape in code quality is exceptionally strong and forms the foundation of many commercial offerings.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Overview / Focus | Starting Pricing | Free Tier / Free Trial Limits |
| :--- | :--- | :--- | :--- |
| **[SonarQube Cloud / SonarCloud](https://www.sonarsource.com/)** | Industry-standard continuous code quality and security platform with deep analysis across 30+ languages, quality gates, and PR analysis. | **$32/month** (Team tier, based on lines of code) | **Free forever** for all public/open-source repositories (unlimited LOC); free for private repositories up to **50,000 LOC** and up to **5 users**. 14-day free trial on paid plans. |
| **[DeepSource](https://deepsource.com/)** | Modern automated code review platform focused on low false positives, Autofix suggestions, and comprehensive static analysis for quality and security. | **$30/contributor/month** (Team tier, billed annually) | **Free forever** for individuals (unlimited public & private repos); free for teams up to **3 members**, **1 private repo**, and up to **3 SCA targets** (unlimited public repos). 14-day free trial for Team plan. |
| **[Codacy](https://www.codacy.com/)** | Automated code quality and security platform that unifies static analysis, test coverage, and duplication detection with strong Git provider integrations. | **$18/developer/month** (billed annually) or **$21/developer/month** (billed monthly) (Team plan) | **Free forever** for open-source projects and individual developers (Developer plan with IDE plugins & basic scans); **14-day free trial** for Team plan (up to 30 devs and 100 private repos, no credit card required). |
| **[CodeScene](https://codescene.com/)** | Behavioral code analysis platform combining technical metrics with developer activity, hotspot detection, and technical debt prioritization. | **€18/active author/month** (Standard Cloud tier) | **Free forever** Community Edition for public open-source repositories; **14-day free trial** for cloud/on-premise versions with full features (no credit card required). |
| **[Semgrep](https://semgrep.dev/)** | Fast, customizable static analysis platform (with open-source engine) for custom rule writing, SAST, SCA, and secrets detection. | **$30–$40/contributor/month** (Team tier, billed annually) | **Free forever** for teams up to **10 active contributors**, **10 private repositories**, and **60 AI credits/month** (unlimited open-source scans via CLI/Community Edition). |
| **[CodeClimate (Qlty)](https://codeclimate.com/)** | Code quality, maintainability, and test coverage platform providing automated PR reviews and technical debt analysis. | **$20/contributor/month** (Pro tier) | **Free forever** for open-source projects and includes **1,000 analysis minutes/month** on the free tier; **14-day free trial** for paid plans. |
| **[Qodana (JetBrains)](https://www.jetbrains.com/qodana/)** | Static analysis platform that brings JetBrains IDE-grade inspections into CI/CD pipelines with support for a wide range of languages. | **$5/contributor/month** (Ultimate tier, min. 3 contributors = $15/month) | **Free forever** Community tier with unlimited lines of code & tests (limited language support: JVM, Python, PHP; excludes JS/TS & Go); **60-day free trial** for Ultimate / Ultimate Plus. |
| **[GitHub Code Scanning (CodeQL)](https://github.com/features/security)** | Native GitHub static analysis powered by CodeQL, offering deep semantic queries and tight integration with pull requests and security alerts. | **$30/active committer/month** (GitHub Code Security add-on for GitHub Team/Enterprise) | **Free forever** for all public/open-source repositories on GitHub.com (includes CodeQL scanning, Dependabot alerts & pull request integration); no free tier for private repos. |
| **[Kiuwan](https://www.kiuwan.com/)** | Enterprise code analysis platform covering security (SAST), quality (QA), and lifecycle management with strong governance features. | **$124/user/month** (billed annually at $1,488/year, Starter plan for up to 2 users and 1 app) | **14-day free trial** (allows scanning up to 1 application to assess code security, vulnerability baseline, and QA metrics; no free-forever plan). |
| **[CAST Highlight](https://www.castsoftware.com/)** | Application portfolio analysis platform focused on software intelligence, technical debt, and cloud readiness at scale. | **$6,800 (€6,300)/year** per single named application (Complete Insights subscription) | **14-day free trial** (provides full platform access with pre-loaded sample application portfolio scan; no free-forever plan). |



## Open-Source GitHub Projects



- **[SonarQube Community Edition](https://github.com/SonarSource/sonarqube)**  

  Fully open-source continuous inspection engine that detects bugs, vulnerabilities, and code smells across 15–30+ languages with quality gates and dashboards.



- **[Semgrep](https://github.com/semgrep/semgrep)**  

  Lightweight, high-performance open-source static analysis engine that uses pattern-based rules resembling source code. Supports 30+ languages and extensive community rule packs.



- **[CodeQL](https://github.com/github/codeql)**  

  Semantic code analysis engine from GitHub that treats code as a queryable database. Free for public repositories and powers GitHub Code Scanning.



- **[ESLint](https://github.com/eslint/eslint)**  

  The dominant open-source pluggable linter for JavaScript and TypeScript, with a massive ecosystem of rules and plugins for quality and style.



- **[PMD](https://github.com/pmd/pmd)**  

  Mature open-source static analyzer primarily for Java (and other languages) that detects common programming flaws, unused code, and best-practice violations.



- **[SpotBugs](https://github.com/spotbugs/spotbugs)**  

  Open-source successor to FindBugs for Java bytecode analysis, identifying bug patterns and potential defects.



- **[Bandit](https://github.com/PyCQA/bandit)**  

  Open-source security-focused static analyzer designed specifically for Python code.



- **[gosec](https://github.com/securego/gosec)**  

  Open-source security checker for Go that inspects source code for common security problems.



- **[Brakeman](https://github.com/presidentbeef/brakeman)**  

  Open-source static analysis security vulnerability scanner designed specifically for Ruby on Rails applications.



### Additional Strong Open-Source Options



- **Language-specific linters**: Ruff (Python), Clippy (Rust), SwiftLint, Checkstyle (Java), StyleCop, and many more.

- **Multi-language engines**: Infer (Facebook), Facebook’s older tools, and various AST-based analyzers.

- **Secrets & misconfiguration**: detect-secrets, Gitleaks, TruffleHog, and Checkov for IaC.

- **Technical debt & metrics**: CodeClimate engines (open components), cloc, lizard, and complexity analyzers.

- **Rule ecosystems**: Semgrep Rules registry, SonarSource community rules, and language-specific rule packs.

- Many specialized tools for **taint analysis**, **data-flow**, and **architecture validation**.



**Frameworks for building custom systems**: Combine **SonarQube Community** or **Semgrep** as the core engine, add language-specific linters (ESLint, Ruff, Clippy, etc.), use **CodeQL** for deep semantic queries on GitHub, and enforce quality gates in CI. Most teams layer multiple open-source tools rather than relying on a single scanner.



## How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Static analysis tools produce findings that require human triage; false positives and false negatives are inherent. Security-critical decisions should not rely solely on automated scanners.

- Self-hosted open-source solutions require regular rule updates, performance tuning for large codebases, and proper integration into the development workflow to deliver lasting value.



---



**Made for developers, engineering leaders, AppSec teams, and platform engineers who care about code health.**  

Let's make high-quality, secure code the default through open tools and transparent analysis.
