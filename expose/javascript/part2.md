### Question 1 
Prints: 3

i is declared with var inside the for loop so it has function scope and is accessible outside the loop after the loop finishes iterating over 3 items i increments to 3 and the condition fails exiting the loop so consolelog(i) prints 3

---

### Question 2 
Prints: 150

discountedPrice is declared with var inside the for loop so it also has function scope and leaks out after the last iteration discountedPrice = 150 that value persists after the loop ends so line 13 prints 150

---

### Question 3 
Prints: 150

finalPrice is declared with var on line 4 at the function level so it's always in scope after the last iteration finalPrice =  150 so line 14 prints 150

---

### Question 4 
Returns: [50 100 150]

All consolelog lines are commented out so nothing is printed the function loops through [100 200 300] calculates each discounted price the final array [50 100 150] is returned

---

### Question 5 
ReferenceError: i is not defined

i is declared with let in the for loop header so it's block-scoped to the loop once the loop finishes i no longer exists outside of it line 12 is outside the loop block so accessing i throws a ReferenceError

Got them! I notice you're missing Q5 — do you have that image? But here are Q6 Q7 and Q8:

---

### Question 6
ReferenceError: discountedPrice is not defined

discountedPrice is declared with let inside the for loop block (line 7) so it's block-scoped to that loop once the loop ends it no longer exists line 13 is outside the loop so trying to access it throws a ReferenceError

---

### Question 7 
Prints: 150

finalPrice is declared with let on line 4 at the function level (outside the loop) so it's accessible anywhere in the function after the last iteration finalPrice = 150 line 14 prints 150

---

### Question 8 
Returns: [50 100 150]

All consolelog lines are commented out so nothing is printed discounted and finalPrice are declared with let at the function level so they work correctly throughout The loop calculates 50% off each price rounds pushes to discounted and the array [50 100 150] is returned

Got all three! Here are Q9 Q10 and Q11:

---

### Question 9 
ReferenceError: i is not defined

i is declared with let in the for loop header so it's block-scoped to the loop Line 11 is outside that block so i doesn't exist there

---

### Question 10 
Prints: 3

length is declared with const on line 4 at the function level outside the loop const is block-scoped just like let but since it was declared in the function body (not inside the loop) it's accessible anywhere in the function priceslength = 3 so it prints 3

---

### Question 11 
Returns: [50 100 150]

All consolelog lines are commented out so nothing is printed The function works correctly — const discounted = [] is at the function level so it persists const discountedPrice is recalculated each iteration inside the loop (which is fine since it's a new block each time) and each discounted value gets pushed in Returns [50 100 150]

---
### Question 12

A: student.name
B: student['Gard Year']
C: student.greeting()
D: student['Favorite Teacher'].name
E: student.courseLoad[0]

---
### Question 13


A: '3' + 2 = '32'
(+) with a string triggers string concatenation 2 is converted to '2' 
  
B: '3' - 2 = 1 
(-) has no string version so '3' is converted to number 3 

C: 3 + null = 3
null converts to 0 in numeric context 

D: '3' + null = '3null'
(+) with a string triggers concatenation null converts to the string 'null'

E: true + 3 = 4
true converts to 1. 1 + 3 = 4.

F: false + null = 0
false converts to 0, null converts to 0. 

G: '3' + undefined = '3undefined'
(+) with a string triggers concatenation undefined converts to the string 'undefined'

H: '3' - undefined = NaN
(-) tries to convert both to numbers undefined converts to NaN. Any math with NaN gives NaN

---

### Question 14

A: '2' > 1 = true
'2' is converted to the number 2 and  2 > 1 is true

B: '2' < '12' = false
Both are strings so they are compared lexicographically '2' has a larger character code than '1' so '2' < '12' is false

C: 2 == '2' = true
(==) uses loose equality so '2' is converted to number 2 and  2 == 2 is true

D: 2 === '2' = false
(===) uses strict equality with no type conversion. 2 is a number and '2' is a string
Different types so false.

E: true == 2 = false
true converts to 1. 1 == 2 is false

F: true === Boolean(2) = true
Boolean(2) converts 2 to true since any non-zero number is true. true === true is true

---

### Question 15

(==) is the loose equality operator it compares values after performing type conversion
meaning it will try to convert both sides to the same type before comparing

(===) is the strict equality operator it compares both value AND type with no conversion
If the types are different it immediately returns false.

---

### Question 17

The result of modifyArray([1,2,3], doSomething) is [2, 4, 6]

modifyArray loops through [1,2,3] and for each element calls the callback function doSomething(num) which returns num * 2 each result is pushed into newArr. So 1 becomes 2, 2 becomes 4, 3 becomes 6. The function returns [2, 4, 6]

---

### Question 19

Output:
1
4
3
2

Explanation:
console.log(1) runs immediately — prints 1
setTimeout with 1000ms delay — queued for later
setTimeout with 0ms delay — queued, but still async (runs after current code finishes)
console.log(4) runs immediately — prints 4
Then the 0ms timeout fires — prints 3
Then the 1000ms timeout fires — prints 2