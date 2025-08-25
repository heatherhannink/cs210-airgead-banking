# CS 210 Project Submission — Airgead Banking Investment Calculator

## Project Summary
This C++ application models how investments grow over time using compound interest. Users enter an initial investment, optional monthly deposit, annual interest rate, and number of years. The program then calculates and displays year-by-year growth. The goal is to give users a clear, data-driven view of long-term savings—a practical problem in financial planning.

## What I Did Well
I organized the program into clear, testable functions and separated responsibilities to keep the logic easy to follow. I also focused on input validation and readable output formatting so users could quickly trust and understand the results. My inline comments and consistent naming helped maintain readability.

## Areas for Enhancement
I would enhance input validation to handle edge cases like extremely large values, negative numbers, or non-numeric entries more gracefully. I’d also consider adding file-based reporting (CSV export) and possibly a simple UI or charting layer. These changes would improve robustness, usability, and maintainability.

## Challenges and How I Overcame Them
The most challenging piece was getting the compound interest math and yearly rollups exactly right. I verified with hand calculations and small test cases until outputs matched expectations. I also relied on the course text, lecture notes, and debugging in Visual Studio to confirm both logic flow and formatting.

## Transferable Skills
- Modular C++ design with functions and headers
- Defensive programming and input validation
- Incremental development and debugging in an IDE
- Clear documentation and professional code comments

These apply directly to future coursework and real-world software—especially anything involving data modeling, finance, or user-facing calculation tools.

## Maintainability, Readability, and Adaptability
I used clear function boundaries, descriptive variable names, and comments that explain why—not just what. The structure makes it easy to add features like different compounding intervals, varying monthly deposits, or data export without rewriting core logic.
