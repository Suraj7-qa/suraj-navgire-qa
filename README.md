<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:071952,50:088395,100:37B7C3&height=220&section=header&text=Suraj%20Navgire&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=QA%20Engineer%20%7C%20Manual%20Testing%20%7C%20Playwright%20Automation&descAlignY=60&descSize=17" alt="Suraj Navgire QA Engineer banner" width="100%"/>

<a href="https://suraj7-qa.github.io/suraj-navgire-qa/">
<img src="https://img.shields.io/badge/🌐_VISIT_MY_PORTFOLIO-087E8B?style=for-the-badge" alt="Visit Portfolio"/>
</a>
<a href="https://linkedin.com/in/suraj-navgire">
<img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:surajnavgire092@gmail.com">
<img src="https://img.shields.io/badge/Email-Contact-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>
<a href="QA_Suraj_Navgire_.pdf">
<img src="https://img.shields.io/badge/Resume-Download-2E8B57?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download Resume"/>
</a>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=088395&center=true&vCenter=true&width=720&lines=I+find+bugs+before+users+do.;Manual+%7C+API+%7C+SQL+%7C+Mobile+Testing;AI-Native+Automation+with+Claude+Code+%2B+Copilot;373+Playwright+tests+across+18+modules;Quality+is+a+team+effort." alt="Typing introduction"/>

Location
Experience
Certification
Focus
AI

</div>

🧭 Quick Navigation
About Me · At a Glance · AI Automation · Toolbox · Projects · Bug Reporting · Workflow · Experience · Education · Connect

🤖 AI-Native Automation Framework
<div align="center">

<a href="https://github.com/Suraj7-qa/demo-web-shop">
<img src="https://img.shields.io/badge/★_FEATURED_PROJECT-Demo_Web_Shop-7B26C9?style=for-the-badge&logo=github&logoColor=white" alt="Featured project"/>
</a>
<img src="https://img.shields.io/badge/Status-Personal_Portfolio_Project-088395?style=for-the-badge" alt="Personal project"/>
<br/><br/>

<img src="https://img.shields.io/badge/Tests-373-2E8B57?style=for-the-badge" alt="373 tests"/>
<img src="https://img.shields.io/badge/Modules-18-087E8B?style=for-the-badge" alt="18 modules"/>
<img src="https://img.shields.io/badge/POMs-20-126E82?style=for-the-badge" alt="20 POMs"/>
<img src="https://img.shields.io/badge/Categories-7-6C63FF?style=for-the-badge" alt="7 categories"/>
<img src="https://img.shields.io/badge/Browsers-3-C0392B?style=for-the-badge" alt="3 browsers"/>
<img src="https://img.shields.io/badge/AI_Assisted-100%25-7B26C9?style=for-the-badge" alt="AI-assisted"/>

</div>

A production-ready Playwright + TypeScript automation framework for the Demo Web Shop (Tricentis reference e-commerce site), built using a multi-agent AI workflow with Claude Code (Anthropic) and GitHub Copilot.

⚠️ Personal portfolio project — not tied to any employer. The 373 test count here is independent of the portfolio-level "2500+ Test Cases" figure elsewhere in this README, which represents professional work across employer and freelance engagements.

🏗️ Architecture — 3-Layer Page Object Model
text
┌───────────────────────────────────────────────────────────────┐
│  tests/ui/*.spec.ts          →  Test Cases (373)              │
│  Tags: @smoke @regression @critical @negative @boundary       │
│        @security @accessibility                                │
└──────────────────────────┬────────────────────────────────────┘
                           │ uses
┌──────────────────────────▼────────────────────────────────────┐
│  page-objects/page-steps/*.ts  →  Business Actions (16)       │
│  Encapsulated flows: search, checkout, auth, cart             │
│  AJAX/SPA-aware waits · Multi-state verification              │
└──────────────────────────┬────────────────────────────────────┘
                           │ uses
┌──────────────────────────▼────────────────────────────────────┐
│  page-objects/page-elements/*.json  →  Locators (20)          │
│  Strategy: getByRole → getByLabel → getByPlaceholder →        │
│             getByTestId → CSS fallback                         │
└───────────────────────────────────────────────────────────────┘
📦 Module Coverage — 18 Modules, 373 Tests
Module
Tests
Module
Tests
Navigation (Catalog)	47	Computers	21
Checkout	44	Register	19
Search	40	Wishlist	17
Books	40	Electronics	16
Digital Downloads	40	Login	15
Gift Cards	32	Home Page	12
Apparel & Shoes	25	Jewelry	9
My Account	22	Password Recovery	9
Navigation (Auth)	8
Logout	6

🤖 Multi-Agent AI Workflow
Agent
Responsibility
Claude Code (Anthropic)	Primary agent — architecture, test generation, debugging, refactoring, multi-step orchestration
GitHub Copilot	Inline completions, boilerplate, TypeScript types, selector suggestions
Test Generator Agent	Created 373 tests from risk analysis — positive, negative, boundary, security, accessibility
Page Object Builder	Generated 20 JSON element definitions + 16 TypeScript step classes
Debugger/Fixer Agent	Systematic failure analysis — locator fixes, AJAX wait timing, strict-mode violations
Code Reviewer Agent	Correctness, security, and simplification passes across all layers

🔬 Quality Patterns Implemented
Risk-Based Tagging — @smoke @regression @critical @negative @boundary @security @accessibility
Security Testing — SQL injection (' OR 1=1--), XSS (<script>alert(1)</script>), error page handling
Accessibility — ARIA label verification, input type checks, button role validation
Boundary Analysis — Price ranges, pagination limits, message length (1000 chars), unicode
Cross-Module Flows — Search → Product → Cart → Checkout, Wishlist → Cart, Gift Card → Compare
Data-Driven — External JSON test data, parameterized test cases
<div align="center">

<a href="https://github.com/Suraj7-qa/demo-web-shop">
<img src="https://img.shields.io/badge/📂_VIEW_REPOSITORY-Demo_Web_Shop_Automation-181717?style=for-the-badge&logo=github&logoColor=white" alt="View repository"/>
</a>

</div>

👋 About Me
I'm Suraj Navgire, a QA Engineer with 4 years of professional experience in software testing, primarily across e-commerce web and Android applications. I enjoy investigating how products behave, uncovering edge cases, and turning unclear failures into actionable defect reports.

My experience spans web and mobile testing, SaaS products, API validation, SQL-based data checks, and testing an EV charging application with its web-based CMS. I recently built a production-ready AI-assisted Playwright framework (373 tests across 18 modules) using Claude Code and GitHub Copilot — demonstrating a modern AI-augmented QA workflow.

💡 My QA mindset: Don't just verify the happy path. Challenge assumptions, test boundaries, validate the data, and make defects easy to reproduce.

📊 At a Glance
<table>
<tr>
<td align="center" width="20%">
<img src="https://img.shields.io/badge/2500%2B-Test_Cases-087E8B?style=for-the-badge" alt="2500 plus test cases"/><br/>
<b>Test design</b><br/><sub>Portfolio-level figure</sub>
</td>
<td align="center" width="20%">
<img src="https://img.shields.io/badge/900%2B-Defects_Tracked-C0392B?style=for-the-badge" alt="900 plus defects tracked"/><br/>
<b>Defect lifecycle</b><br/><sub>Portfolio-level figure</sub>
</td>
<td align="center" width="20%">
<img src="https://img.shields.io/badge/4-Years_Experience-126E82?style=for-the-badge" alt="4 years experience"/><br/>
<b>Professional QA</b><br/><sub>Since Oct 2022</sub>
</td>
<td align="center" width="20%">
<img src="https://img.shields.io/badge/Web_%2B_Android-Coverage-5B5BD6?style=for-the-badge" alt="Web and Android testing"/><br/>
<b>Platforms</b><br/><sub>Web and mobile</sub>
</td>
<td align="center" width="20%">
<img src="https://img.shields.io/badge/373-AI_Generated_Tests-7B26C9?style=for-the-badge&logo=anthropic&logoColor=white" alt="AI tests"/><br/>
<b>Personal project</b><br/><sub>Playwright · Claude Code</sub>
</td>
</tr>
</table>

The 2500+ test cases and 900+ defects are portfolio-level figures across professional engagements. The 373 AI-generated tests represent an independent personal portfolio project (demo-web-shop automation).

🧰 Toolbox
Testing
Manual Testing
Functional
Regression
Smoke
Sanity
Exploratory
Cross Browser
Mobile

Automation, API & data
Playwright
TypeScript
JavaScript
Selenium
Java
TestNG
Postman
SQL

AI-assisted development
Claude Code
GitHub Copilot
Multi-Agent Workflow

Tools & practices
Jira
Git
GitHub
GitHub Actions
Agile Scrum

Testing coverage: API validation · SQL data integrity · RBAC · Form validation · Negative testing · WebSocket behavior · E-commerce workflows · Defect triage · RTM · Test execution reporting · Security testing (SQLi/XSS) · Accessibility (ARIA)

🚀 Featured QA Projects
<a href="https://github.com/Suraj7-qa/suraj-navgire-qa">
<img align="right" width="130" src="https://img.shields.io/badge/PROJECT-PORTFOLIO-087E8B?style=for-the-badge" alt="Portfolio project"/>
</a>

⚡ 1. EV Charging Application & CMS
Scope: Mobile application + web-based Content Management System

Tested core application workflows and CMS functionality, with emphasis on permissions, data consistency, integrations, and real-time connector behavior.

777 functional test cases
104 documented defect reports
12 modules covered
Role-based access and permission validation
Form validation, negative scenarios, and regression coverage
API integration and WebSocket-based real-time behavior
Tools: Playwright, TypeScript, Postman, SQL, Git and GitHub.

🛍️ 2. Spiritual E-commerce Platform
Scope: Web + Android application

Testing coverage included e-commerce journeys and spiritual-service workflows across multiple user roles.

1,697+ test cases
641+ documented defects
Product browsing, orders, and booking workflows
Puja booking and astrologer consultation flows
API validation, backend data checks, and regression testing
Web and Android functional testing
Tools: Jira, Postman, SQL, browser and mobile testing tools.

🤖 3. AI-Powered Playwright Automation Framework
Scope: Personal portfolio project — Demo Web Shop (Tricentis)

A complete AI-assisted Playwright + TypeScript automation framework built using Claude Code and GitHub Copilot. Showcases a modern multi-agent QA workflow with risk-based test coverage.

373 automated test cases across 18 business modules
20 Page Object Models (JSON elements) + 16 TypeScript step classes
3-layer POM architecture — Elements → Steps → Specs
7 test categories — smoke, regression, critical, negative, boundary, security, accessibility
Security tests: SQL injection, XSS
Accessibility tests: ARIA, input types, button roles
Cross-module flows: Search → Cart → Checkout, Wishlist → Cart
Tools: Playwright, TypeScript, Claude Code, GitHub Copilot, GitHub Actions.

👉 Repository: Suraj7-qa/demo-web-shop

🛒 4. E-commerce Web & Android Applications
Professional testing work covering functional quality, release validation, cross-browser behavior, and defect lifecycle management.

Created and maintained 400+ test cases across testing activities.
Documented and tracked 200+ defects.
Tested web and Android workflows.
Performed cross-browser checks across Chrome, Firefox, Safari, and Edge.
Validated REST APIs using Postman and data using SQL.
Worked with developers in Agile/Scrum workflows.
🔎 5. Web Application Validation & Defect Analysis
Focused testing assignments covering business rules, form validation, usability, integrations, and edge cases.

Assignment
Coverage
Recorded outcome
PR Form Testing	70 test cases	65 passed, 5 failed; 54 bugs documented
Homestay Booking Application	90 test cases	5 user roles covered
CRM–Accounting Connector	18 test cases	11 passed, 7 failed
AI Website & QMS Analysis	18 test cases	11 passed, 7 failed
E-commerce Admin & Frontend	Defect-focused	10 bugs: 1 critical, 7 high

These are separate assignments, not one combined execution report.

🐞 How I Report Bugs
A useful bug report makes an issue easy to reproduce and gives the team enough information to investigate it.

🔴 Example: Missing validation for whitespace-only input
🔒 Example: Security test from the demo-web-shop framework
📋 What my defect reports include
🔄 My QA Workflow
Failed

Passed

Requirements Analysis

Test Scenarios

Test Case Design

Test Data Preparation

Test Execution

Result

Log Reproducible Defect

Developer Fix

Retesting

Regression Testing

Test Summary and Reporting

AI-Assisted Automation

🤖 Automation approach
I use Playwright and TypeScript for automation-related work, with AI assistance from Claude Code and GitHub Copilot for test generation, refactoring, and documentation.

Browser automation and stable locators (role → label → placeholder → testId → CSS fallback)
Authentication and form validation
Positive, negative, boundary, security, and accessibility scenarios
Reusable page objects with JSON element definitions
Data-driven testing with external JSON test data
Regression execution and failure investigation
Git-based version control with GitHub Actions CI/CD
Risk-based tagging for filterable execution: @smoke @critical @security
Manual exploratory testing remains important for uncovering unexpected behavior that scripted tests may not anticipate.

💻 Example: Running a tagged suite
📂 Portfolio Documents
The repository contains supporting QA documents. Open the files directly from the repository:

Resume — QA_Suraj_Navgire_.pdf
EV Charging CMS — Test Cases
EV Charging CMS — Bug Reports
AI Website QA Report
CRM Connector QA Report
Homestay Booking QA Report
PR Form QA Report
E-commerce Bug Report
Traitify Big 5 Assessment
If a document link does not open, check the exact filename in the repository because GitHub links must match file names and capitalization.

💼 Professional Experience
QA Engineer — E-commerce Web & Android Applications
Sparkviz Technologies Pvt Ltd · Bengaluru · Oct 2022 – Present

Execute functional, regression, smoke, sanity, and retesting cycles.
Test web and Android application workflows.
Perform cross-browser testing on Chrome, Firefox, Safari, and Edge.
Develop Playwright + TypeScript automation scripts with a Page Object Model framework (~1 year of hands-on automation experience).
Validate APIs with Postman and backend data with SQL.
Use AI coding assistants (GitHub Copilot) for test design, automation development, debugging, and edge-case identification.
Create test documentation and track 300+ defects in Jira.
Collaborate with developers and stakeholders in Agile/Scrum teams.
Freelance QA Engagements
Trevia EV · Remote · Aug 2026 – Oct 2026

Led end-to-end testing for multiple modules of an EV platform.
Designed and executed 500+ test cases covering functional, regression, and edge-case scenarios.
Identified and tracked 100+ bugs, collaborating with developers for timely resolution.
Developed and maintained an automation framework using Playwright and TypeScript.
Managed test scripts and code versions using Git and GitHub.
GR Silver Designs International · Remote · Dec 2025 – Sep 2026

Independently handled end-to-end QA lifecycle for a spiritual e-commerce platform (Web + Android).
Designed and executed 1697+ test cases covering functional, regression, exploratory, responsive, and mobile testing.
Identified and tracked 641+ defects across multiple modules, ensuring zero critical defects reached production.
Tested complex e-commerce, payment, order, Puja booking, and astrologer consultation workflows.
Validated backend data integrity using SQL and performed API testing using Postman.
🎓 Education & Certification
<table>
<tr>
<td width="50%" valign="top">

🎓 Bachelor of Technology
Dr. Babasaheb Ambedkar Technological University

Graduated: 2021
CGPA: 8.05 / 10
</td>
<td width="50%" valign="top">

🏅 ISTQB CTFL
Certified Tester — Foundation Level

Certification year: 2026
Focus: Software testing fundamentals and structured QA practices
</td>
</tr>
</table>

🌱 Professional Strengths
Analytical thinking and attention to detail
Structured test design and defect documentation
Edge-case and negative testing
Independent ownership of assigned testing tasks
Clear communication with developers and stakeholders
Business workflow understanding
AI-augmented QA workflows (multi-agent development)
Continuous learning in test automation
🤝 Let's Connect
I'm interested in QA opportunities where I can contribute to product quality through manual testing, API validation, clear documentation, and UI automation.

<div align="center">

<a href="https://suraj7-qa.github.io/suraj-navgire-qa/">
<img src="https://img.shields.io/badge/Portfolio-Visit_Website-087E8B?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/>
</a>
<a href="https://github.com/Suraj7-qa/demo-web-shop">
<img src="https://img.shields.io/badge/AI_Project-Demo_Web_Shop-7B26C9?style=for-the-badge&logo=github&logoColor=white" alt="Demo web shop"/>
</a>
<a href="https://linkedin.com/in/suraj-navgire">
<img src="https://img.shields.io/badge/LinkedIn-Let's_Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</a>
<a href="mailto:surajnavgire092@gmail.com">
<img src="https://img.shields.io/badge/Email-Suraj-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:071952,50:088395,100:37B7C3&height=120&section=footer" alt="Footer banner" width="100%"/>

"Quality is not just about finding defects. It's about helping build better software."

</div>
