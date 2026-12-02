# Task-01: Test Cases for a Simple Calculator Application

**Intern Name:** Ganesh Shankar Nikam  
**Internship:** Software Testing Intern — Prodigy InfoTech  
**Duration:** 1st December, 2026 – 31st December, 2026  
**Test Environment:** Standard Calculator (Windows Calculator / Basic Calculator)

---

## Overview
This document contains test cases covering basic arithmetic operations (`+`, `-`, `*`, `/`), valid inputs (positive numbers, negative numbers, decimals, and BODMAS/operator precedence), and invalid or boundary inputs (division by zero, non-numeric characters, and clear/reset functionality).

---

## Test Cases

| Test Case ID | Test Description | Preconditions | Test Steps | Expected Results | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC_01** | Addition of two positive integers | Calculator is open and display shows `0` | 1. Enter `12`<br>2. Click `+`<br>3. Enter `8`<br>4. Click `=` | Display should show `20` | Display shows `20` | Pass |
| **TC_02** | Subtraction of two positive integers | Calculator is open and display shows `0` | 1. Enter `25`<br>2. Click `-`<br>3. Enter `10`<br>4. Click `=` | Display should show `15` | Display shows `15` | Pass |
| **TC_03** | Subtraction resulting in a negative number | Calculator is open and display shows `0` | 1. Enter `10`<br>2. Click `-`<br>3. Enter `25`<br>4. Click `=` | Display should show `-15` | Display shows `-15` | Pass |
| **TC_04** | Addition with a negative number | Calculator is open and display shows `0` | 1. Enter `-15`<br>2. Click `+`<br>3. Enter `5`<br>4. Click `=` | Display should show `-10` | Display shows `-10` | Pass |
| **TC_05** | Multiplication of a negative and a positive number | Calculator is open and display shows `0` | 1. Enter `-6`<br>2. Click `*`<br>3. Enter `4`<br>4. Click `=` | Display should show `-24` | Display shows `-24` | Pass |
| **TC_06** | Multiplication of two negative numbers | Calculator is open and display shows `0` | 1. Enter `-7`<br>2. Click `*`<br>3. Enter `-3`<br>4. Click `=` | Display should show `21` | Display shows `21` | Pass |
| **TC_07** | Division of two positive integers with exact result | Calculator is open and display shows `0` | 1. Enter `20`<br>2. Click `/`<br>3. Enter `4`<br>4. Click `=` | Display should show `5` | Display shows `5` | Pass |
| **TC_08** | Division resulting in a decimal value | Calculator is open and display shows `0` | 1. Enter `7`<br>2. Click `/`<br>3. Enter `2`<br>4. Click `=` | Display should show `3.5` | Display shows `3.5` | Pass |
| **TC_09** | Addition and multiplication with decimal numbers | Calculator is open and display shows `0` | 1. Enter `2.5`<br>2. Click `+`<br>3. Enter `1.5`<br>4. Click `=`<br>5. Click `*`<br>6. Enter `2`<br>7. Click `=` | First result is `4`, final result is `8` | First result is `4`, final result is `8` | Pass |
| **TC_10** | BODMAS / operator precedence (`*` before `+`) | Calculator is open and display shows `0` | 1. Enter `2 + 3 * 4`<br>2. Click `=` | Display should show `14` | Display shows `14` | Pass |
| **TC_11** | BODMAS with parentheses | Calculator is open and display shows `0` | 1. Enter `(2 + 3) * 4`<br>2. Click `=` | Display should show `20` | Display shows `20` | Pass |
| **TC_12** | Division by zero handling | Calculator is open and display shows `0` | 1. Enter `15`<br>2. Click `/`<br>3. Enter `0`<br>4. Click `=` | Calculator should not crash and should display an error message (e.g., `Cannot divide by zero`) | Displays `Cannot divide by zero` without crashing | Pass |
| **TC_13** | Non-numeric character input handling | Calculator is open and display shows `0` | 1. Try typing `abc` or special characters like `@#$` | Non-numeric characters should be ignored or rejected | Non-numeric characters are ignored by numeric input | Pass |
| **TC_14** | Clear / Reset (`C` or `CE`) functionality | Calculator shows a previous result or error | 1. Calculate `9 * 9 =` (`81`)<br>2. Click `C` / `CE` | Display resets cleanly to `0` | Display resets to `0` | Pass |