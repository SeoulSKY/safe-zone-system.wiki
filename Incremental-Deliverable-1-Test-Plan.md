# **Safe Zone Project Test Plan v1.0**

### Prepared by: Spencer Pilon (Test Lead)

***

### [1.0 Introduction](#10Introduction)
- 1.1 Product
- 1.2 Purpose

### [2.0 Scope](#20Scope)

### [3.0 Testing Strategy](#30Testing_Strategy)
- 3.1 Unit Testing
- 3.2 System and Integration Testing
- 3.3 Performance and Stress Testing
- 3.4 User Acceptance Testing
- 3.5 Batch Testing
- 3.6 Automated Regression Testing
- 3.7 Beta Testing

***

## 1.0 Introduction

### 1.1 Product

The Safe Zone System is a system to support at-risk youth. The main system consists of and iOS app, and Android app, and a webpage. There is also an administrator page. Some features include: 

- “Message in a bottle” system which users can use to create messages and schedule them to be sent if not cancelled.
- Safe plan creator
- Risk assessment tool
- Links/resources/materials that the youth may find beneficial

### 1.2 Purpose

The purpose of this document is to:

1. ensure that the product meets user requirement
2. ensure the the product meets a high level of quality


## 2.0 Scope

- Acceptance Tests
- Regression Tests
- Smoke Tests
- System Tests
- Integration Tests
- Component Tests
- Unit Tests

## 3.0 Testing Strategy

Testing should adhear to Test-Driven Development strategies.

Each phase of testing will correspond to a phase of design:

- Requirements are validated by Acceptance Tests
- Architecture design and use cases are validated by System Tests
- High and medium level design will be validated by Integration Tests
- Low level design will be validated by Unit Tests

Pair programming will be used: 

- Each member of the dev team will have a partner from the testing team. The testing team member will be responsible for making sure their dev team partner's code is tested as outlined below.

### 3.1 Unit Testing

- **Definition**: Testing for a unit of software. A unit is the smallest piece of code that can be encapsulated and used on its own. (e.g. functions/methods) React component tests will also be included in this category
- **Participants**: Testing Team
- **Methodology**: Tests will be written based on the low level design document(s). Testing team should consider the function contract (pre-conditions, post-conditions, parameters, return value). At least 1 test must be written for every function/method.

### 3.2 System and Integration Testing


### 3.3 Performance and Stress Testing


### 3.4 User Acceptance Testing


