## Test Cases - Calculator Application

---

### Test_Case_ID: TC_ID_01
**Test Description:** Verify pressing Equals (=) without any input.  
**Precondition:** Calculator is launched and display shows 0.  
**Test Steps:**
1. Open the calculator  
2. Press "="  
**Expected Result:** Display remains "0" and app should not crash.

---

### Test_Case_ID: TC_ID_02
**Test Description:** Verify pressing an operator without entering a number  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Press "+"  
2. Press "="  
**Expected Result:** Input ignored or display remains "0".

---

### Test_Case_ID: TC_ID_03
**Test Description:** Verify Square Root (√) without input  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Press "√"  
2. Press "="  
**Expected Result:** Display shows "0" or error message (no crash).

---

### Test_Case_ID: TC_ID_04
**Test Description:** Verify decimal (.) without leading number  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Press "."  
2. Enter "5"  
3. Press "="  
**Expected Result:** Display shows "0.5".

---

### Test_Case_ID: TC_ID_05
**Test Description:** Verify percent (%) without input  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Press "%"  
2. Press "="  
**Expected Result:** Display remains "0".

---

### Test_Case_ID: TC_ID_06
**Test Description:** Verify multiple operators consecutively  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Press "+" then "*"  
2. Enter any number  
**Expected Result:** Only last operator is considered.

---

### Test_Case_ID: TC_ID_07
**Test Description:** Verify invalid input (alphabets/symbols)  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Enter "A" or "@"  
**Expected Result:** Non-numeric input is not accepted.

---

### Test_Case_ID: TC_ID_08 (Positive)
**Test Description:** Verify addition of two positive numbers  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Enter 10  
2. Press "+"  
3. Enter 20  
4. Press "="  
**Expected Result:** Result is 30.

---

### Test_Case_ID: TC_ID_09
**Test Description:** Verify addition with zero  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Enter 7  
2. Press "+"  
3. Enter 0  
4. Press "="  
**Expected Result:** Result is 7.

---

### Test_Case_ID: TC_ID_10
**Test Description:** Verify addition of decimals  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Enter 2.5  
2. Press "+"  
3. Enter 1.5  
4. Press "="  
**Expected Result:** Result is 4.0.

---

### Test_Case_ID: TC_ID_11 (Negative)
**Test Description:** Verify addition with invalid input  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Enter 10  
2. Press "+"  
3. Enter "B"  
4. Press "="  
**Expected Result:** Error message displayed.

---

### Test_Case_ID: TC_ID_12 (Edge)
**Test Description:** Verify addition of large numbers  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Enter 999999999999999999999999  
2. Press "+"  
3. Enter 1  
4. Press "="  
**Expected Result:** Correct result or overflow handled.

---

### Test_Case_ID: TC_ID_13 (Positive)
**Test Description:** Verify subtraction of two numbers  
**Precondition:** Calculator is launched and display shows 0  
**Test Steps:**
1. Enter 50  
2. Press "-"  
3. Enter 20  
4. Press "="  
**Expected Result:** Result is 30.

---

### Test_Case_ID: TC_ID_14
**Test Description:** Verify subtraction (smaller from larger)  
**Test Steps:**
1. Enter 10  
2. Press "-"  
3. Enter 4  
4. Press "="  
**Expected Result:** Result is 6.

---

### Test_Case_ID: TC_ID_15
**Test Description:** Verify subtraction with zero  
**Test Steps:**
1. Enter 8  
2. Press "-"  
3. Enter 0  
4. Press "="  
**Expected Result:** Result is 8.

---

### Test_Case_ID: TC_ID_16
**Test Description:** Verify subtraction of decimals  
**Test Steps:**
1. Enter 5.5  
2. Press "-"  
3. Enter 2.2  
4. Press "="  
**Expected Result:** Result is 3.3.

---

### Test_Case_ID: TC_ID_17 (Negative)
**Test Description:** Verify subtraction with symbol  
**Test Steps:**
1. Enter @  
2. Press "-"  
3. Enter 2  
4. Press "="  
**Expected Result:** Error message displayed.

---

### Test_Case_ID: TC_ID_18 (Edge)
**Test Description:** Verify subtraction (larger from smaller)  
**Test Steps:**
1. Enter 3  
2. Press "-"  
3. Enter 5  
4. Press "="  
**Expected Result:** Result is -2.

---

### Test_Case_ID: TC_ID_19
**Test Description:** Verify subtraction of large number  
**Test Steps:**
1. Enter 1000000  
2. Press "-"  
3. Enter 1  
4. Press "="  
**Expected Result:** Result is 999999.

---

### Test_Case_ID: TC_ID_20 (Positive)
**Test Description:** Verify multiplication  
**Test Steps:**
1. Enter 4  
2. Press ×  
3. Enter 5  
4. Press "="  
**Expected Result:** Result is 20.

---

### Test_Case_ID: TC_ID_21
**Test Description:** Verify multiplication with zero  
**Test Steps:**
1. Enter 7  
2. Press ×  
3. Enter 0  
4. Press "="  
**Expected Result:** Result is 0.

---

### Test_Case_ID: TC_ID_22
**Test Description:** Verify multiplication with decimal  
**Test Steps:**
1. Enter 2.5  
2. Press ×  
3. Enter 2  
4. Press "="  
**Expected Result:** Result is 5.

---

### Test_Case_ID: TC_ID_23 (Negative)
**Test Description:** Verify multiplication with text  
**Test Steps:**
1. Enter abc  
2. Press ×  
3. Enter 2  
4. Press "="  
**Expected Result:** Error message displayed.

---

### Test_Case_ID: TC_ID_24
**Test Description:** Verify multiplication without second value  
**Test Steps:**
1. Enter 6  
2. Press ×  
3. Press "="  
**Expected Result:** Validation error displayed.

---

### Test_Case_ID: TC_ID_25 (Edge)
**Test Description:** Verify multiplication of large numbers  
**Test Steps:**
1. Enter 99999  
2. Press ×  
3. Enter 99999  
4. Press "="  
**Expected Result:** Correct large result displayed.

---

### Test_Case_ID: TC_ID_26
**Test Description:** Verify multiplication with negative number  
**Test Steps:**
1. Enter -4  
2. Press ×  
3. Enter 3  
4. Press "="  
**Expected Result:** Result is -12.

---

### Test_Case_ID: TC_ID_27 (Positive)
**Test Description:** Verify division  
**Test Steps:**
1. Enter 10  
2. Press ÷  
3. Enter 2  
4. Press "="  
**Expected Result:** Result is 5.

---

### Test_Case_ID: TC_ID_28
**Test Description:** Verify decimal division  
**Test Steps:**
1. Enter 7  
2. Press ÷  
3. Enter 2  
4. Press "="  
**Expected Result:** Result is 3.5.

---

### Test_Case_ID: TC_ID_29 (Negative)
**Test Description:** Verify division by zero  
**Test Steps:**
1. Enter 5  
2. Press ÷  
3. Enter 0  
4. Press "="  
**Expected Result:** Error: Cannot divide by zero.

---

### Test_Case_ID: TC_ID_30 (Negative)
**Test Description:** Verify division with text  
**Test Steps:**
1. Enter xyz  
2. Press ÷  
3. Enter 2  
4. Press "="  
**Expected Result:** Error message displayed.

---

### Test_Case_ID: TC_ID_31 (Edge)
**Test Description:** Verify zero divided by number  
**Test Steps:**
1. Enter 0  
2. Press ÷  
3. Enter 5  
4. Press "="  
**Expected Result:** Result is 0.

---

### Test_Case_ID: TC_ID_32
**Test Description:** Verify negative divided by positive  
**Test Steps:**
1. Enter -10  
2. Press ÷  
3. Enter 2  
4. Press "="  
**Expected Result:** Result is -5.
