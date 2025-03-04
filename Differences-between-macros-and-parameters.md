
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



