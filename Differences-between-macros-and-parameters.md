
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
 
<img width="734" alt="cons_1" src="https://user-images.githubusercontent.com/110443268/190629477-ff70f07c-db95-4387-bdff-2b5ba7589cae.png">

                             fig -1 Output - Parameters used in macros  

**GitHub lab file link**-https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/macros_and_parameters/parameters_used_macros.sv

**GitHub log file link** -https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/macros_and_parameters/parameters_used_macros.log   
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

**GitHub lab file link**-https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/systemVeilog20Feb/macros_and_parameters/parameters/macros_used_parameters.sv

**GitHub log file link** -https://github.com/mbits-mirafra/SystemVerilogCourse/blob/production/systemVeilog20Feb/macros_and_parameters/parameters/macros_used_parameters.log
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
  $display("[%0t] a = %0d",$time,a);
  #1 a = `name;
  $display("[%0t] a = %0d",$time,a);
end
endmodule
```
We  can give inputs to macros in command line interface using `-timescale 1ns/1ns +define+name=20` in compile options .





