## Interview question and answers cheat sheet  

sr. no. | **Interview question and answers**         |
|:--|:---------------------- |
|1.|[]() |
|2.|[]() |   
|3.|[]() |
|4.|[]() |   
|5.|[]() |
|6.|[]() |


# Differences between macros and parameters
|**Macros**|**Parameters**|
|------|----|
|macros are replaceable|parameters are like variables |
|macros works in pre-compilation state | parameters works in Elaboration state|
|***syntax :*** **`define macro_name value**  |***syntax :*** **parameter parameter_name=value**|
|We can use **`define** in any file|we can use **parameter** within the file|
|we can't give datatypes in macros|we can use and change datatype in parameters|
|Macros can have multiple lines| multiple lines cannot be possible here because parameter is just like declaring variables |
|We can give value for a macro in command line | parameters value can't be changed in command line|

## Execution stage of macros and parameters

![Untitled Diagram drawio (44)](https://user-images.githubusercontent.com/110509375/208600538-05875a31-1ca6-43ad-b0b5-7840cda420c7.png) 



  
### Parameters used in macros     
```systemverilog
parameter data = 5; // data will be replaced by value 5 in Elaboration
`define  DATA data // in pre-compilation `DATA will be replaced with data
module tb();
  int a,b;
  initial begin
   
    $display("DATA=%0d",`DATA);
    
     
     b= `DATA + 2;  

    $display(" b=%0d",b);
  end 
endmodule
```   
* **Output Snap**  
The below output, fig -1 shows The macro DATA is replaced with the text data during preprocessing, and the parameter data is evaluated to 5 during elaboration, The output shows that the macro DATA resolves to the parameter data, which has the value 5. The calculation b = DATA + 2results inb = 7`.  
 
![image](https://github.com/user-attachments/assets/0ad4ebd3-2422-487f-bf4d-3722c9bbf234)

                             fig -1 Output - Parameters used in macros  

**Github lab link**: https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/macros_and_parameters/macros/parameters_used_macros/parameters_used_macros.sv  
**Github lab link**: https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/macros_and_parameters/macros/parameters_used_macros/parameters_used_macros.log
      
---
### Macros used in parameters  
```systemverilog
`define DATA 5  

parameter data = `DATA;  

module tb();
  int a, b; 

  initial begin
    $display("data=%0d", data); 
    $display("DATA=%0d", `DATA); 

    a = data + 5;  
    b = `DATA + 2; 

    $display("a=%0d b=%0d", a, b); 
  end
endmodule 
``` 
* **Output Snap**  
The below output, fig -2 shows The macro (DATA) is replaced by 5 before compilation like a pre-compilation stage. The parameter (data) is also assigned the value 5, which is resolved during elaboration. The values are printed using $display and arithmetic operations are performed.  
 
![image](https://github.com/user-attachments/assets/59e42af9-36fe-49af-a8d2-f86370df0305)

                             fig -2 Output - macros used Parameters  

**Github lab link**: https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/macros_and_parameters/parameters/macros_used_parameters/macros_used_parameters.sv   
**Github lab link**: https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/macros_and_parameters/parameters/macros_used_parameters/macros_used_parameters.log 

---
 **Macros(`define) can be used  in command line**
```systemverilog
 
-timescale 1ns/1ns +define+name=20
```
```systemverilog
`define name 10

module hi;
  int a;

  initial begin
    $display("[%0t] a = %0d", $time, a);
    #1 a = `name;
    $display("[%0t] a = %0d", $time, a);
  end
endmodule
```

* **Output Snap**  
The below output, fig -3 shows We can give inputs to macros in the command line interface using `-timescale 1ns/1ns +define+name=20` in the compile options.  
 
![image](https://github.com/user-attachments/assets/eab367b9-c14b-4835-89ac-e2eb5a19e86d)

                             fig -3 Output - macros in command line  

**Github lab link**: https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/macros_and_parameters/macros/macros_commandline/macros_commandline.sv  
**Github lab link**: https:https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/macros_and_parameters/macros/macros_commandline/macros_commandline.log

![image](https://github.com/user-attachments/assets/e03b5a90-3498-49fe-84aa-93fb246df907)  

`vlog +define+name=20 -sv macros_commandline.sv`   
using this command we do the override the macro values from the command line like 10 to 20. 
You can see my output below; 20 will be there.   

![image](https://github.com/user-attachments/assets/fe7d79c9-f8a9-44c9-9845-9b17709a6327)
 
 
                             fig -4 Output - after override from the command line

--- 

# Data type Interview questions   

****1.Is there any difference between reg and logic in SystemVerilog?****

**Answer:**  
Before system verilog ,verilog is mainly used for synthesis and verification purposes. In verilog there are two main data type   
 1) reg  
 2)net   
Reg is mainly used when we want to store values in the variable .It is mainly used inside procedural block .mainly it is used for designing of sequential circuit .net variable are mainly continuously driven .In net type variable it is not possible to store value .

So ,there is lots of confusion for designer ,where to use reg and where to use net.This problem is solved in system verilog .System verilog introduced a new data type called as “logic”. This data type can be use at both the places. It can be use for net as well as reg.

**2.What is the difference between logic[7:0] and byte variable in System Verilog?**

**Answer:**
* The 'byte' is a signed variable which means it can only be used to count values till 127.
* A logic[7:0] variable can be used for an unsigned 8 bit variable that can count up to 255.  

**3.What are the difference between 2 state and 4 state?**

**Answer:**
* 4 state includes logic 0, logic 1, logic X where it is related to registers, in real world it is declared as 0 or 1 it is based on the simulators we're using and logic Z, which is related to wires.  
* 2 state includes of logic 1 and logic 0.

**4.Difference between packed and unpacked arrays**

**Answer:**
Refer the below link  
https://github.com/mbits-mirafra/SystemVerilogCourse/wiki/02.Array#static-arrays-has-two-types

**5.Comparision between fixed, dynamic, associative array and queue.**

**Answer:**

Refer the below link 
https://github.com/mbits-mirafra/SystemVerilogCourse/wiki/Choosing-an-array

**6.Given a dynamic array of size 100, how can the array be re-sized to hold 200 elements while the lower 100 elements are preserved as original?**

**Answer:**
A dynamic array needs memory allocation using new[] to hold elements. Here is an example with an integer array that grows from an initial size of 100 elements to 200 elements.
 // Declare the dynamic array.
```systemverilog
  
    // Declare the dynamic array.
    integer addr[]; 
    // Create a 100-element array.
     addr = new[100]; 
    ………
    // Double the array size, preserving previous values.
    addr = new[200](addr);
```
**7.Difference between packed and unpacked structure**

**Answer:**  
Refer the below link  
https://github.com/mbits-mirafra/SystemVerilogCourse/wiki/03.Structure-and-Union#types-of-structure

**8.What happens if we give same value for different names in enumeration data type?**

**Answer:**   
code:
```systemverilog
    
      module set_value_enum;    
      //set same value for MONDAY and TUESDAY.  
       enum {MONDAY=2, 
             TUESDAY=2, 
             WEDNESDAY=5, 
             THURSDAY, 
             FRIDAY=10, 
             SATURDAY, 
             SUNDAY }days;

```
output :       
```systemverilog
      Error: Enum member 'TUESDAY' does not have unique value.
```


**9.What is the output if you declare bit as signed and assign value as 11xz11x1 ?**

**Answer:**   
code:   
```systemverilog
      module data_type_bit;   
        // declare bit signed type 8 bit variable 
        bit signed [7:0] data = 8'b11xz11x1;   

        initial begin
           $display("\nValue of bit signed data in binary = %0b",data);
           $display("Value of bit signed data in decimal = %0d\n",data);
        end
      endmodule: data_type_bit
```

output :   
```systemverilog
      Value of bit signed data in binary = 11001101
      Value of bit signed data in decimal = -51
```
In the above code, we declared bit as 11xz11x1, here bit is 2 state, so x and z are converted to 0 and it will become 11001101. Since it is signed bit it gives -51 in decimal format. 




**10.What is the output if you declare byte as unsigned and assign value as 11101001 ?**

**Answer:**   
code: 
```systemverilog
      module data_type_byte;   
         // declare byte unsigned type 8 bit variable 
         byte unsigned data = 8'b11101001;

         initial begin
           $display("\nValue of byte unsigned data in binary = %0b",data);
           $display("Value of byte unsigned data in decimal = %0d\n",data);
         end
      endmodule: data_type_byte
```

output :   
```systemverilog
      Value of byte unsigned data in binary = 11101001
      Value of byte unsigned data in decimal = 233
```

In the above code, we declared byte as 11101001. Since it is unsigned byte it gives 233 in decimal format.

