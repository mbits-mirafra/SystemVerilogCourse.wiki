# Assertion

Assertions are primarily used to validate the behavior of a design. An assertion is a check embedded in design or bound to a design unit during the simulation. Warnings or errors are generated on the failure of a specific condition or sequence of events.  

![assertion](https://user-images.githubusercontent.com/110443214/193401940-f563aec9-ae86-466c-acbb-dc86883b86f0.png)

                                     Figure.1.Types of assertion

**Advantages of using Assertions**

* Checks design specifications and reports errors or warnings in case of failure.   
* It improves debugging time. For example, a bug due to an illegal state transition can propagate to the output. Writing an assertion helps out to improve debugging time.   
* Can be used in formal verification.  


**There are two kinds of assertions:**

* Immediate Assertions
* Concurrent Assertions

---

## Immediate Assertion

The immediate assertion statement is a test of an expression performed when the statement is executed in the procedural code. If the expression evaluates to X, Z or 0, then it is interpreted as being false and the assertion is said to fail. Otherwise, the expression is interpreted as being true and the assertion is said to pass.  

**Syntax:**``label: assert(expression) action_block; ``   
 
* The action block is executed immediately after the evaluation of the assert expression.  
* The action_block specifies what actions are taken upon success or failure of the assertion.   

`action_block`  

* The pass statement is executed if the expression evaluates to true.  
* The statement associated with else is called a fail statement and is executed if the expression evaluates to false.  
* Both pass and fail statements are optional.    
* Since the assertion is a statement that something must be true, the failure of an assertion shall have a severity associated with it. By default, the severity of an assertion failure is an error.  

* Other severity levels can be specified by including one of the following severity system tasks in the fail statement:  
 
1. **$fatal** - It generates a run-time fatal assertion error, which terminates the simulation with an error code.  

2. **$error** - It is a simple SystemVerilog construct that emits an error severity message.  

3. **$warning** - It is a run-time warning, which can be suppressed in a tool-specific manner.  

4. **$info** - It indicates that the assertion failure carries no specific severity.  

* If an assertion fails and no else clause is specified, the tool shall, by default call $error.

Below are the different forms of immediate assertion syntax with and without optional items  

1. **With Pass and Fail statement; Fail verbosity info**

       assert(expression)   
       $display(“expression evaluates to true”); 
       else   
       $display(“expression evaluates to false”);  
 
2. **Only With Pass statement**  

       assert(expression)  
       $display(“expression evaluates to true”); 
 
3. **With Pass and Fail statement; Fail verbosity fatal**

       assert(expression) $display(“expression evaluates to true”);  
       else 
       $fatal(“expression evaluates to false”);  
 
4. **Only With Fail statement; Multiple statements in Faile condition and Fail verbosity fatal**

       assert(expression)  
       else begin  
        …….  
        …….  
       $fatal(“expression evaluates to false”);  
       end 
 
5. **Only With Fail statement; Fail verbosity warning**  

       assert(expression)  
       else 
       $warning(“expression evaluates to false”);
 
6. **With Label and Fail statement; Fail verbosity warning**

       label: assert(expression)   
       else 
       $warning(“expression evaluates to false”);  

---

## Concurrent Assertion  

* An assertion that checks the sequence of events spread over multiple clock cycles is called a concurrent assertion.  
* They execute in parallel with other always blocks concurrently, hence it is known as a concurrent assertion.    
* Unlike immediate assertion, the concurrent assertion is evaluated only at clock tick. Thus, it is a clock-based evaluation model and an expression used in the concurrent assertion is always tied to a clock definition.   
* The Keyword differentiates the immediate assertion from the concurrent assertion is “property.”  

**Following are the steps to create assertions:**

**Step 1:** Create Boolean expressions  
**Step 2:** Create sequence expressions  
**Step 3:** Create property  
**Step 4:** Assert property  

![assert steps](https://user-images.githubusercontent.com/110443214/193404169-e3f0203a-e949-409b-ae4c-730cc2ed9331.png)

                  Figure.2. Steps to create assertion  


**1.Boolean expressions**

The functionality is represented by the combination of multiple logical events. These events could be simple Boolean expressions.  

**2.Sequence**  

* In any design model, the functionality is represented by the combination of multiple logical events.  
* These events could be simple Boolean expression that get evaluated on the same clock edge or could be events that evaluate over a period of time involving multiple clock cycles.  
* Systemverilog asserion provides a key word to represent these events called "sequence".  
* The basic syntax of a sequence is given below,

**Syntax**

`sequence name_of_sequence;`  
`<test expression>`  
`endsequence`  

**3.Property**

* A number of sequences can be combined logically or sequentially to create more complex sequences.  
* Systemverilog asserion provides a keyword to represent these complex sequential behaviors called “property”.  

**Syntax**

`property name_of_property;`  
  `<test expression> or`  
  `<complex sequence expressions>`  
`endproperty`  

**4.Assert**

The property is the one that is verified during a simulation. It has to be asserted to take effect during a simulation. SVA provides a keyword called “assert” to check the property.  

**Syntax**

`assertion_ name: assert property( property_name );`
 




