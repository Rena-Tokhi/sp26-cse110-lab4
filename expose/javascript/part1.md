
### var keyword

**Q1: What is printed by line 9?**
values added:  20

**Q2: What is printed by line 13?**
final result:  20 

**Q3: Why should you not use  var ?**
 var  has function scope instead of block scope  meaning variables declared inside blocks (like  if  statements or loops) leak out into the rest of the function this can cause hard-to-track bugs from unintended variable access or naming collisions 

---

### let  keyword

**Q4: What is printed by line 9?**
 values added:  20 

**Q5: What is printed by line 13?**
ReferenceError: result is not defined
Because let is block-scoped result  was declared inside the if block so it doesn't exist outside of it line 13 is outside that block so accessing result throws a ReferenceError 

---

### const  keyword

**Q6: What is printed by line 9?**
TypeError: Assignment to constant variable 
 const result = 0  is declared on line 5  then line 7 tries to reassign it with (result = num1 + num2)  since  const  cannot be reassigned after initialization this throws a TypeError before line 9 is ever reached 

**Q7: What is printed by line 13?**
Nothing — the error on line 7 (reassigning a  const ) crashes execution before line 13 is reached 


