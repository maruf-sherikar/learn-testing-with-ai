# 🤖 Learn Testing with AI

Welcome to the **Learn Testing with AI** monorepo! This repository serves as a centralized hub for a suite of specialized, AI-driven projects focused on modernizing software testing, test automation generation, script migration, and dynamic documentation. 

By unifying these tools, this repository demonstrates how Large Language Models (LLMs)—both local and cloud-based—can be effectively harnessed to accelerate Quality Assurance workflows and reduce manual boilerplate in testing.

---

## 📂 Included Projects (Submodules)

This repository contains the following linked projects:

### 1. [Local Test Case Generator](./LocalTestCaseGenerator)
Generates comprehensive and edge-case-focused test suites using completely localized Large Language Models. 
- **Focus:** Complete privacy, localized NLP execution, and structured test output for QA teams who cannot send data to cloud APIs.

### 2. [Selenium to Playwright Converter](./Selenium2PlaywrightConverterWithLocalLLM)
An intelligent script migration tool that automatically translates legacy Selenium test scripts into modern, stable Playwright code using local AI.
- **Focus:** Test framework modernization, maintaining logical equivalence while transitioning to a faster automation engine.

### 3. [Test Case Generator Using Groq](./TestCasegeneratorUsingGROQ)
A blazing-fast utility that utilizes the lightning-speed Groq API to instantly construct extensive test suites directly from user requirements or user stories.
- **Focus:** High-speed cloud AI processing, precise structural formatting, and exporting test artifacts effortlessly.

### 4. [RICE POT PROMPT Selenium Framework](./AI_Project3-RICE_POT_PROMPT_SeleniumFramework)
An enterprise-grade, Java-based Selenium automation framework (Maven, TestNG) built using standard architectural practices (Page Object Model), uniquely blended with the intelligent "RICE POT PROMPT" testing methodologies.
- **Focus:** Robust XPath locator strategies, comprehensive exception handling, and deep automated validations.

### 5. [AI API Documentation Generator](./AI_Project4-API-Documentation)
A deterministic AI-driven agent pipeline (B.L.A.S.T. compliant) that inputs raw endpoint schemas and transforms them into professional-grade Markdown documentation, standard `.json` OpenAPI schemas, and full Postman collections.
- **Focus:** Zero hallucinations, data-first validation, and Stripe-like aesthetic outputs.

---

## 🚀 Getting Started

Since this repository tracks these projects using **Git Submodules**, a standard `git clone` will download empty directories for the projects. You must clone recursively to pull down all the actual code:

```bash
git clone --recursive https://github.com/maruf-sherikar/learn-testing-with-ai.git
```

If you have already cloned the repository without the `--recursive` flag, you can initialize and fetch the project contents at any time by running:

```bash
git submodule update --init --recursive
```

---

## 🛠️ Maintenance & Updates

When the individual repositories are updated by their respective maintainers, you can pull the latest versions into this monorepo by running:

```bash
git submodule update --remote --merge
```

## 📜 License

Each individual submodule retains its own respective licensing and contribution guidelines. Please observe the individual project roots for specific details regarding usage and modification.

---
*Built to push the boundaries of AI & QA Engineering.*
