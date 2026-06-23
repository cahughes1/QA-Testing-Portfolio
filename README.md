# QA-Testing-Portfolio
all QA Testing samples for job search
# QA Testing Portfolio

Professional QA testing portfolio demonstrating manual testing expertise, comprehensive test case development, and Jira workflow management.

## Overview

- **11 comprehensive test cases** across 3 applications
- **Manual testing** with edge case identification
- **100% test completion** with detailed documentation
- **0 critical bugs found** - high-quality applications

## Applications Tested

### 1. Rock-Paper-Scissors Game
**Test Cases: 4**

#### Test Case 1: User plays Rock
- **Steps:** 1. Open RPS GUI application 2. Click "Rock" button 3. Observe computer choice and result
- **Expected Result:** Game displays player choice, computer choice, and correct winner
- **Actual Result:** User Chose Rock, Computer Chose Paper - Prompt displayed "Computer Wins!" which is correct
- **Status:** PASS ✓

#### Test Case 2: User plays Paper
- **Steps:** 1. Open RPS GUI application 2. Click "Paper" button 3. Observe computer choice and result
- **Expected Result:** Game displays player choice, computer choice, and correct winner
- **Actual Result:** User Chose Paper, Computer Chose Rock - Prompt displayed "You Win!" which is correct
- **Status:** PASS ✓

#### Test Case 3: User plays Scissors
- **Steps:** 1. Open RPS GUI application 2. Click "Scissors" button 3. Observe computer choice and result
- **Expected Result:** Game displays player choice, computer choice, and correct winner
- **Actual Result:** User Chose Scissors, Computer Chose Rock - Prompt displayed "Computer Wins!" which is correct
- **Status:** PASS ✓

#### Test Case 4: UX Observation - Game End Condition
- **Steps:** 1. Open RPS GUI application 2. Play multiple rounds (10+) 3. Observe if there's a suggested end point
- **Expected Result:** Game should have a natural end condition or suggest "Best of X" mode to limit rounds
- **Actual Result:** Game allows unlimited rounds with no end condition suggested. User may not know when to stop playing.
- **Status:** OBSERVATION - Feature Request for improvement
- **Notes:** Consider adding "Best of X" mode to improve user experience and give game natural stopping point

---

### 2. Dice Roller
**Test Cases: 3**

#### Test Case 1: User rolls standard dice (2d6)
- **Steps:** 1. Open Dice Roller GUI application 2. Enter "2" in Number of Dice field 3. Enter "6" in Number of Sides field 4. Click "Roll!" button 5. Observe results and stats display
- **Expected Result:** Shows two random numbers between 1-6; Displays total sum; Shows highest roll, lowest roll, average
- **Actual Result:** User rolled the dice, it displayed a 4 and 6 and the total sum is displaying as 10 which is correct. It also displays the highest, lowest and average roll on the stats as well which is also the expected result.
- **Status:** PASS ✓

#### Test Case 2: User rolls with extreme values (1d100)
- **Steps:** 1. Open Dice Roller GUI application 2. Enter "1" in Number of Dice field 3. Enter "100" in Number of Sides field 4. Click "Roll!" button 5. Observe if it handles large numbers
- **Expected Result:** Game displays one number between 1-100, stats update correctly
- **Actual Result:** User typed 1d100 (1 dice, 100 sides) in the prompt, and the dice roll returned a 90 - which shows the program can handle large numbers. Stats updated correctly as well
- **Status:** PASS ✓

#### Test Case 3: Stats display correctly after multiple rolls
- **Steps:** 1. Open Dice Roller GUI application 2. Roll multiple times with different values (at least 3 rolls) 3. Verify stats accumulate correctly
- **Expected Result:** Total rolls, total sum, highest/lowest, and average all calculate correctly
- **Actual Result:** User tested 5 different prompts (2d6, 1d10, 1d200, 4d200). Stats accumulated accurately - total rolls, total sum, highest/lowest and average included.
- **Status:** PASS ✓

---

### 3. Trivia Game
**Test Cases: 4**

#### Test Case 1: User answers trivia question correctly
- **Steps:** 1. Open Trivia Game GUI application 2. Read the question displayed 3. Enter the correct answer 4. Click "Submit Answer" button 5. Observe feedback and score update
- **Expected Result:** Displays "Correct!" message in green; Score increases by 1; Next question loads automatically
- **Actual Result:** PASS ✓
- **Status:** PASS ✓

#### Test Case 2: User answers trivia question incorrectly
- **Steps:** 1. Open Trivia Game GUI application 2. Read the question displayed 3. Enter an incorrect answer 4. Click "Submit Answer" button 5. Observe feedback and correct answer display
- **Expected Result:** Displays "Incorrect!" message in red; Shows the correct answer; Score does NOT increase; Next question loads automatically
- **Actual Result:** PASS ✓
- **Status:** PASS ✓

#### Test Case 3: Answer validation is case-insensitive (Edge Case)
- **Steps:** 1. Open Trivia Game GUI application 2. When asked for "Russia", enter "RUSSIA" (all caps) 3. Click "Submit Answer" button 4. Observe if it's accepted as correct
- **Expected Result:** Answer should be marked correct regardless of capitalization
- **Actual Result:** PASS ✓
- **Status:** PASS ✓

#### Test Case 4: Score accumulates correctly through all questions
- **Steps:** 1. Open Trivia Game GUI application 2. Answer all 6 questions (mix of correct and incorrect) 3. Observe final score when game ends
- **Expected Result:** Final score should accurately reflect number of correct answers out of 6
- **Actual Result:** PASS ✓
- **Status:** PASS ✓

---

## Summary

| Application | Test Cases | Status |
|---|---|---|
| Rock-Paper-Scissors | 4 | All Pass ✓ |
| Dice Roller | 3 | All Pass ✓ |
| Trivia Game | 4 | All Pass ✓ |
| **TOTAL** | **11** | **100% Pass Rate** |

## Tools & Methodologies

- **Jira:** Test case management and workflow tracking (To Do → In Progress → In Review → Done)
- **Manual Testing:** Comprehensive feature and edge case testing
- **SDLC Knowledge:** Understanding of Software Development Life Cycle and QA's role
- **Test Documentation:** Professional test case writing and bug reporting

## Key Findings

✓ All applications function correctly with valid inputs
✓ Edge cases (extreme values, case sensitivity) handled properly
✓ User experience improvements identified (e.g., "Best of X" mode feature request)
✓ Calculations and statistics tracking accurate across all applications
✓ Zero critical bugs discovered

---

**Clayton A. Hughes | QA Testing Professional**
