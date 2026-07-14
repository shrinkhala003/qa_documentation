**Swag Labs E-Commerce Website – Test Plan Document**  
 Module Covered: Login, Product Listing, Product Details, Cart, Checkout

**Prepared By:** Shrinkhala Oli  
**Date:** 17 Nov 2025  
**Version:** 1.0

## **Introduction** This Test Plan defines the testing strategy, scope, resources, environment, risks, and schedule for validating the functionality of the **Swag Labs (saucedemo.com)** e-commerce demo application. The goal is to ensure the site works correctly for end-to-end e-commerce flow including login, product browsing, adding items to cart, checkout, and logout.

## **Application Overview**

Swag Labs is a sample e-commerce web application used for QA practice.  
 Main features include:

* User login  
* Product listing page  
* Product detail pages  
* Add to cart & remove from cart  
* Shopping cart summary  
* Checkout: information, overview, completion  
* Menu options (About, Logout, Reset App State)

## 

## **Objectives**

* Verify the core e-commerce flow end-to-end.  
* Ensure login works with valid and invalid credentials.  
* Validate product listing, sorting, and detail view.  
* Confirm correct behavior of cart items (add/remove).  
* Test checkout functionality through all steps.  
* Identify UI/UX issues, functional bugs, and broken links.  
* Ensure stability across supported browsers.

## **Scope**

### **In Scope**

* Login & Logout  
* Product listing page functionality  
* Sorting options  
* Product details  
* Add/Remove items from cart  
* Cart page  
* Checkout process (all steps)  
* Sidebar menu functions  
* Basic UI testing  
* Browser compatibility (Chrome, Firefox)

### **Out of Scope**

* Backend performance testing  
* API-level testing (unless separately provided)  
* Mobile app testing  
* Security penetration testing  
* Payment gateway testing (not present)

## **Test Approach**    

## **1\. Functional Testing** We will test core workflows such as login, product listing, product details, adding/removing items from the cart, and the complete checkout process. Each feature will be verified for correct behavior using both valid and invalid inputs.

## **2\. UI Testing** UI testing will cover layout alignment, fonts, colors, button positioning, labels, spacing, and responsiveness across different screen sizes and browsers. The goal is to ensure a clean and consistent user interface.

## **3\. Exploratory Testing** Testers will freely explore the application without predefined scripts to find hidden defects, unusual behavior, and edge-case issues not covered in normal scenarios.

## **4\. Regression Testing** Executed after major code changes or bug fixes to ensure previously working features (login, cart, checkout) still function correctly and no new defects are introduced.

## **5\. Equivalence Partitioning & BVA** Used for input field validations—checking valid/invalid data ranges, boundary limits, and field constraints (like username/password length, form entries).

## **6\. Error Guessing** Based on tester experience, we will try likely failure points such as broken buttons, incorrect price updates, invalid session handling, or missing UI elements.

## **7\. Defect Logging** All defects will be documented with clear steps, expected vs. actual results, screenshots, environment details, and will be tracked until resolved.

## **Test Deliverables**

**​​Before Testing Deliverables**  
These are prepared before execution begins:

* Test Plan Document  
* Test Scenarios & Test Cases  
* Test Data Sheet

**After Testing Deliverables**  
These are produced after or during execution:

* Defect Reports  
* Test Execution Report  
* Final Test Summary Report

**Test case design**  
**1\. Equivalence Partitioning (EP)**  
This technique divides input data into valid and invalid partitions.

### **2\. Boundary Value Analysis (BVA)** Given that fields have input limits (e.g., username length, password length), boundary values are tested.

### **3\. State Transition Testing** Used for scenarios where the system changes state (e.g., adding/removing items from the cart).  Example:

* State change from empty cart → item added → item removed

### **4\. Exploratory Testing** Explored the system without predefined scripts to uncover hidden issues.

## **Test Environment**

* **URL:** [https://www.saucedemo.com](https://www.saucedemo.com)  
* **Browser:** Chrome (latest), Firefox (latest)  
* **OS:** macOS / Windows  
* **Test Data:**  
  * Valid user: standard\_user / secret\_sauce  
  * Locked user: locked\_out\_user / secret\_sauce  
  * Problem user: problem\_user / secret\_sauce  
  * Performance user: performance\_glitch\_user / secret\_sauce

## 

## **Schedule & Milestones**

| Activity | Start Date | End Date |
| :---- | :---- | :---- |
| Test Planning | Nov 17 | Nov 17 |
| Test Case Designing | Nov 18 | Nov 19 |
| Test Environment Setup | Nov 18 | Nov 18 |
| Test Execution | Nov 20 | Nov 22 |
| Defect Reporting | Nov 20 | Nov 23 |
| Final Report | Nov 24 | Nov 24 |

## **Risk & Mitigation**

### **Risk**

* Website may change or reset unexpectedly.  
* Demo site can be slow (performance\_user).  
* No backend validation (demo app limitations).

### **Mitigation**

* Take screenshots for proof.  
* Re-attempt with different test accounts.  
* Maintain separate notes for environment-related issues.

## **Entry & Exit Criteria**

### **Entry Criteria**

* Requirements understood  
* Test environment ready  
* Test data prepared  
* Test cases reviewed & approved

### **Exit Criteria**

* All planned test cases executed  
* All critical & high-severity defects fixed  
* No P1/P2 defects open  
* Test summary report shared

## 

## 

## **Team & Responsibilities**

| Role | Responsibility |
| :---- | :---- |
| QA Engineer | Test case design, execution, defect logging |
| QA Lead | Reviewing test plan, monitoring progress |
| Developer | Fixing defects, clarifying functionality |
| Product Owner | Requirement validation |

## **Test Tools & Defect Management**

* Test Case Management: Excel / Google Sheets  
* Defect Tracking Tool: Excel/Google Sheets  
* Browser DevTools: Chrome DevTools  
* Screenshot Tool: System default / Lightshot  
* Automation: Playwright (future)

## **Version Control**

| Version | Date | Description | Author |
| :---- | :---- | :---- | :---- |
| 1.0 | 17 Nov 2025 | Initial Test Plan | Shrinkhala Oli |

## 

## 

## **Test Plan Approval**

| Name | Designation | Signature |
| :---- | :---- | :---- |
| \_\_\_\_\_\_ | QA Lead | \_\_\_\_\_\_ |
| \_\_\_\_\_\_ | Product Owner | \_\_\_\_\_\_ |
| \_\_\_\_\_\_ | Developer Lead | \_\_\_\_\_\_ |

## 

## **Closing Notes**

This Test Plan serves as the baseline for testing the Swag Labs e-commerce demo website. Any changes to requirements or schedule should be communicated in advance and updated in this document. Continuous collaboration is expected for smooth execution.

