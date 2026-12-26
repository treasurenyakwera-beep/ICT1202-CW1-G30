# EVENT AND VENUE HIRE SYSTEM
## PROJECT DOCUMENTATION

**Name:** Nyakwera Treasure Esther  
**Registration Number:** VU-BCD-2607-1249-DAY  
**University:** Victoria University  
**Module:** ICT1202 – Programming Fundamentals  
**Group:** 30  
**Case:** 35, Version E  
**Role:** Documenter

---

# 1. INTRODUCTION

The Event and Venue Hire System is a C programming project developed by Group 30 as part of the ICT1202 Programming Fundamentals coursework at Victoria University.

The system is designed to assist customers in selecting event coverage services based on their preferred service type and the duration of coverage. Customers can choose photography, video recording, or a combination of photography and video services.

The program processes the customer's selection and determines the applicable package price. It further calculates the total booking cost, the required deposit, and the outstanding balance. In addition, the system provides an estimated delivery period for the selected service.

This project demonstrates the application of programming fundamentals in developing a system that simplifies service pricing and booking calculations.

# 2. PROJECT OBJECTIVES

The main objectives of the Event and Venue Hire System are:

- To provide customers with different event coverage service options.
- To determine the appropriate package cost according to the selected service and coverage duration.
- To compute the total booking amount, deposit, and outstanding balance accurately.
- To minimize calculation errors associated with manual pricing.
- To generate booking information for customers.
- To provide customers with an estimated service delivery timeline.
- To validate customer input and prevent invalid selections from being processed.

# 3. DEVELOPMENT ENVIRONMENT AND TOOLS

The following tools were used in the development and management of the project:

| Tool | Purpose |
|---|---|
| C Programming Language | Used to implement the system logic and calculations. |
| Code::Blocks | Used as the integrated development environment for writing, compiling, and executing the program. |
| GitHub | Used for collaborative code management, repository sharing, and reporting software issues. |

# 4. SYSTEM OPERATION AND FUNCTIONALITY

The system operates through a sequence of input, processing, and output activities.

## 4.1 Service Selection

At the beginning of execution, the program presents the customer with three service categories:

1. Photography
2. Video
3. Photography and Video

The customer selects the preferred service by entering the corresponding option number.

## 4.2 Duration Input

After selecting a service, the customer specifies the number of hours required for event coverage.

The program accepts coverage durations within the range of 1 to 12 hours and uses the duration to determine the applicable pricing category.

## 4.3 Price Determination

The selected coverage service and number of hours are evaluated using conditional statements. The program then identifies the corresponding package price from the predefined pricing structure.

## 4.4 Booking Cost Calculation

An editing charge of UGX 150,000 is added to the selected package price.

The system calculates the total booking amount and determines the initial payment required from the customer.

## 4.5 Booking Information Display

After completing the calculations, the program displays the booking details, including the selected coverage service, applicable charges, deposit, outstanding balance, and expected delivery period.

# 5. SERVICE PRICING STRUCTURE

The system uses the following package rates, expressed in Uganda Shillings (UGX).

| Coverage Service | 1–3 Hours | 4–6 Hours | 7–12 Hours |
|---|---:|---:|---:|
| Photography | 400,000 | 700,000 | 1,100,000 |
| Video | 600,000 | 1,000,000 | 1,600,000 |
| Photography and Video | 900,000 | 1,500,000 | 2,400,000 |

**Additional editing charge: UGX 150,000**

The editing charge is applied to every booking regardless of the selected service category.

# 6. FINANCIAL COMPUTATIONS

The system uses mathematical operations to establish the customer's payment requirements.

### 6.1 Total Booking Cost

The total cost is obtained by adding the package price to the editing charge.

Total Cost = Package Price + Editing Fee

### 6.2 Deposit Calculation

The customer is required to pay 50% of the total booking cost as a deposit.

Deposit = Total Cost × 50%

### 6.3 Outstanding Balance

The outstanding balance represents the amount remaining after the deposit has been deducted.

Balance = Total Cost − Deposit

## Illustrative Example

Consider a customer who selects photography services for five hours.

| Description | Amount (UGX) |
|---|---:|
| Photography package (4–6 hours) | 700,000 |
| Editing charge | 150,000 |
| Total booking cost | 850,000 |
| Required deposit (50%) | 425,000 |
| Outstanding balance | 425,000 |

Therefore, the customer is required to pay UGX 425,000 initially, while the remaining UGX 425,000 constitutes the outstanding balance.

# 7. ESTIMATED SERVICE DELIVERY TIME

The system provides a delivery estimate depending on the type of coverage selected.

| Service Category | Expected Delivery |
|---|---|
| Photography | 3 days |
| Video | 5 days |
| Photography and Video | 7 days |

These delivery periods assist customers in understanding when their completed event coverage materials are expected to be available.

# 8. PROCEDURE FOR EXECUTING THE PROGRAM

The following procedure can be followed to compile and execute the system:

1. Access the Group 30 project repository on GitHub.
2. Clone the repository to the local computer or download its contents.
3. Launch the Code::Blocks application.
4. Navigate to the `src` directory within the project folder.
5. Open the source file named `cw1_g30.c`.
6. Build and execute the program using the F9 key.
7. Select the required event coverage service from the displayed options.
8. Enter the desired coverage duration in hours.
9. Review the booking information and payment calculations displayed by the program.

# 9. PROGRAMMING FUNDAMENTALS APPLIED

The implementation of the Event and Venue Hire System demonstrates several fundamental programming concepts.

## 9.1 Variables

Variables are used to hold data entered by the customer and values obtained during processing. These include the service selection, coverage duration, package cost, deposit, and balance.

## 9.2 Constants

Constants represent fixed values used throughout the program. The package rates and editing charge are examples of values that remain unchanged during execution.

## 9.3 Conditional Statements

Conditional statements are used to evaluate the customer's selections and determine the correct price category. They also support the validation of service choices and coverage durations.

## 9.4 Input and Output Functions

The `scanf()` function is used to receive information from the user, whereas the `printf()` function displays instructions, booking details, calculated amounts, and error messages.

## 9.5 Arithmetic Operations

Arithmetic operators are applied in calculating the total booking amount, the 50% deposit, and the remaining balance.

## 9.6 Input Validation

The program incorporates validation mechanisms intended to prevent invalid service selections and unacceptable coverage durations from being processed.

# 10. SOFTWARE TESTING AND VERIFICATION

Testing was included as part of the evaluation of the system to assess whether it produced the expected results under different input conditions.

The test scenarios covered the available service categories, the three pricing intervals, boundary values, and invalid user entries.

The following table presents the testing record provided for the project.

| Test | Coverage | Hours | Expected Result (UGX) | Actual Result | Status |
|---:|---:|---:|---:|---:|---|
| 1 | 1 | 2 | 550,000 | 550,000 | PASS |
| 2 | 1 | 5 | 850,000 | 850,000 | PASS |
| 3 | 1 | 9 | 1,250,000 | 1,250,000 | PASS |
| 4 | 2 | 2 | 750,000 | 750,000 | PASS |
| 5 | 2 | 5 | 1,150,000 | 1,150,000 | PASS |
| 6 | 2 | 9 | 1,750,000 | 1,750,000 | PASS |
| 7 | 3 | 9 | 2,550,000 | 2,550,000 | PASS |
| 8 | 3 | 2 | 1,050,000 | 1,050,000 | PASS |
| 9 | 3 | 5 | 1,650,000 | 1,650,000 | PASS |
| 10 | 4 | N/A | Reject | Rejected | PASS |
| 11 | 1 | 0 | Reject | Rejected | PASS |
| 12 | 2 | 13 | Reject | Rejected | PASS |
| 13 | A | N/A | Reject | Rejected | PASS |
| 14 | 3 | B | Reject | Rejected | PASS |
| 15 | 1 | 2.5 | Reject | Accepted as 2 | FAIL |
| 16 | 1.5 | N/A | Coverage type error | Hours error | FAIL |
| 17 | 1 | 1 | 550,000 | 550,000 | PASS |
| 18 | 3 | 12 | 2,550,000 | 2,550,000 | PASS |
| 19 | 1 | 3 | 550,000 | 550,000 | PASS |
| 20 | 1 | 4 | 850,000 | 850,000 | PASS |
| 21 | 1 | 6 | 850,000 | 850,000 | PASS |
| 22 | 1 | 7 | 1,250,000 | 1,250,000 | PASS |

# 11. ANALYSIS OF TESTING OUTCOMES

The supplied test record contains 22 test cases, of which 20 were successful and two did not produce the expected behavior.

The overall testing performance is summarized below.

| Testing Metric | Result |
|---|---:|
| Total test cases | 22 |
| Successful test cases | 20 |
| Failed test cases | 2 |
| Success rate | 90.91% |
| Failure rate | 9.09% |

The results indicate that the program correctly handles most of the tested pricing calculations and input conditions.

However, the two failed cases reveal weaknesses in the input validation process. These issues require correction before the system can be considered fully reliable.

# 12. DEFECTS IDENTIFIED DURING TESTING

## 12.1 Defect One: Acceptance of Decimal Coverage Duration

**Test Case:** 15

**Input:** Coverage type 1, duration of 2.5 hours.

**Observed Behavior:**

The system accepted the decimal input and processed it as two hours. It then generated booking information instead of rejecting the value.

**Expected Behavior:**

The system should only accept whole-number durations within the valid range of 1 to 12 hours. Decimal values such as 2.5 should be rejected.

**Impact:**

This behavior may result in inaccurate booking information because the system does not properly enforce the specified duration requirements.

**Recommended Correction:**

The input validation logic should be improved to ensure that only valid integer values are accepted for the number of hours.

**GitHub Issue:** Issue #1

## 12.2 Defect Two: Incorrect Error Message for Invalid Coverage Selection

**Test Case:** 16

**Input:** Coverage selection of 1.5.

**Observed Behavior:**

The system displayed an error relating to coverage hours even though the invalid value had been entered as the coverage type.

**Expected Behavior:**

The program should identify 1.5 as an invalid coverage selection and display an error message specifically related to the coverage type.

**Impact:**

The incorrect error message may confuse users and make it difficult to identify which input needs correction.

**Recommended Correction:**

The program's validation sequence should be revised so that coverage selection is checked independently before requesting or validating the coverage duration.

**GitHub Issue:** Issue #2

# 13. SYSTEM LIMITATIONS

The evaluation of the system revealed the following limitations:

1. The program does not correctly reject all decimal inputs, particularly when the coverage duration is entered as a fractional number.
2. Some invalid inputs produce error messages that do not accurately describe the problem.
3. The available test record does not establish whether booking information is permanently stored after program execution.
4. The uniqueness of booking references was not verified during the documented testing.
5. The tests were conducted using an earlier program version, and the exact Git commit associated with the testing was not recorded.
6. Some test results were manually confirmed without separate screenshot evidence being available for verification.

These limitations indicate areas that should be addressed in subsequent development and testing activities.

# 14. RECOMMENDATIONS FOR IMPROVEMENT

To enhance the accuracy, usability, and reliability of the Event and Venue Hire System, the following improvements are recommended:

- Strengthen input validation to reject decimal values where whole numbers are required.
- Separate the validation of coverage selection from the validation of coverage duration.
- Provide meaningful and specific error messages for invalid entries.
- Conduct further testing after implementing the necessary corrections.
- Maintain records of the program versions used during testing.
- Capture and preserve evidence of test results for future verification.
- Investigate the storage of booking information and the uniqueness of booking references if these features are required by the system.

# 15. DOCUMENTATION CONTRIBUTION

My assigned responsibility in Group 30 is to serve as the documenter for the Event and Venue Hire System.

My documentation responsibility involves presenting the technical and functional aspects of the project in a clear, organized, and understandable format.

The documentation covers the system's purpose, objectives, development tools, operational procedure, pricing structure, financial calculations, delivery estimates, and programming concepts.

It also includes a structured testing record, an analysis of observed defects, system limitations, and recommendations for improvement.

Through this documentation task, I aim to ensure that the project information is properly organized and that the system's functionality and testing outcomes can be understood by the lecturer, assessors, and other users.

# 16. CONCLUSION

The Event and Venue Hire System demonstrates how the C programming language can be applied to automate service selection, pricing, and booking payment calculations.

The system provides a structured approach to determining the cost of event coverage services, calculating customer deposits and balances, and communicating estimated delivery periods.

The project also provides an opportunity to apply fundamental programming concepts, including variables, constants, conditional statements, input/output functions, and arithmetic operations.

The testing record indicates that most of the evaluated cases produced the expected results. Nevertheless, the identified input validation defects demonstrate the importance of continuous software testing and improvement.

As the documenter, I have focused on organizing and explaining the project's functionality, implementation concepts, testing outcomes, and areas requiring improvement.

The project has contributed to my understanding of software documentation, programming fundamentals, system evaluation, and collaborative development using GitHub.

---

**Prepared by:** Nyakwera Treasure Esther  
**Registration Number:** VU-BCD-2607-1249-DAY  
**Group:** 30  
**Role:** Documenter  
**University:** Victoria University
