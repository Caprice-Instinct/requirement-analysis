# Requirement Analysis in Software Development.

This repository is dedicated to exploring and documenting the requirement analysis phase of the software development lifecycle (SDLC). It serves as a foundation for understanding how to identify, organize, and define project requirements for a booking management system, ensuring clear objectives, structured documentation, and alignment between business needs and technical solutions.

## What is Requirement Analysis?
Requirement analysis is the process of gathering, analyzing, and defining the needs and conditions for a new or altered product. It involves understanding stakeholder expectations, documenting requirements, and ensuring that the final product meets business objectives.

## Key Activities in Requirement Analysis.
1. Requirement gathering
- Interviews
- Surveys/questionnaires
- Workshops
- Observation
- Document analysis
2. Requirement elicitation
- Brainstorming
- Focus groups
- Prototyping
3. Requirement documentation
- Requirement spec doc(with all functional and nonfunctional requirements)
- User stories - write user stories to describe functionalities from user’s perspectives
- Use cases - show interaction btn user and the system
4. Requirement analysis and modeling
- Requirement prioritization
- Based on impact and importance
- Feasibility analysis
- Modeling
5. Requirement validation
- Review and approval by stakeholders
- Acceptance criteria: establish clear criteria for feature completion
- Conditions to be met by a feature to be accepted by stakeholders
- Specific and measurable
- Functional and nonfunctional aspects
- Traceability 

## Why is Requirement Analysis Important?
- Clarity and understanding
- Scope definition
- Basis for design and development
- Cost and time estimation
- Quality assurance

## Types of Requirements.
### Functional Requirements
Specifies what the system should do eg
- Authentication Module
- Payment module
- Booking management
### Non-Functional Requirements
Specifies how the system performs a function eg
- Performance
- Security
- Usability
- Reliability

## Use Case Diagrams.
Use case diagrams visually represent the interactions between users (actors) and the system, illustrating the various functionalities and how users engage with them.

### Benefits
- Clarifies system scope and user interactions.
- Helps identify functional requirements.
- Improves communication between developers, stakeholders, and clients.
- Provides a high-level visual overview of system behavior.

![Booking System Use Case Diagram](./alx-booking-uc.png)


## Acceptance Criteria.
Acceptance criteria are specific conditions that a software product must meet to be accepted by stakeholders. They define the expected behavior and outcomes of features or functionalities.

 ## Acceptance Criteria.
 Acceptance criteria are specific conditions that a software product must meet to be accepted by stakeholders. They define the expected behavior and outcomes of features or functionalities.

### Example: Acceptance Criteria for a "Checkout" Feature

**User Story:** As a customer, I want to complete my booking by providing payment details so that I can confirm my reservation.
**Scenario 1: Successful Payment with a Valid Credit Card**
   **Given** I am a logged-in user with items in my cart.
   **And** I have navigated to the checkout page.
   **When** I enter valid credit card information (card number, expiration date, and CVC).
   **And** I click the "Confirm and Pay" button.
   **Then** the system should process the payment successfully.
   **And** I should be redirected to a confirmation page with my booking summary.
   **And** I should receive a booking confirmation email.

**Scenario 2: Payment Failure with an Invalid Credit Card**
   **Given** I am on the checkout page.
   **When** I enter invalid credit card details (e.g., an expired card).
   **And** I click the "Confirm and Pay" button.
   **Then** the system should decline the payment.
   **And** an error message "Payment failed. Please check your card details." should be displayed.
   **And** I should remain on the checkout page to correct my information.


