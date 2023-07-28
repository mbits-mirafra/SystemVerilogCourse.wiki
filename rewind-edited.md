
       module file_eof;
       int fd;
       string str;
       int dummy;

       initial begin:BEGIN_I

        //open the file in the write mode
        fd = $fopen ("hihihi.sv", "w+");

        //displays the contents into the file
        $fdisplay(fd,"teams");

        $fdisplay(fd,"c");

        dummy = $rewind(fd);

         $fdisplay(fd,"abcde");
    

         //close the file
         $fclose(fd);

         //open the file in read mode
         fd = $fopen("hihihi.sv","r");
         dummy = $feof(fd);
         $display("EOF=%0d",dummy);
         repeat(3) begin
         dummy = $fgets(str,fd);
    
        $display("line:%0s",str);
        end
        dummy=$feof(fd);
        $display("EOF=%0d",dummy);
        $fclose(fd);

        end:BEGIN_I

        endmodule:file_eof



![Screenshot from 2023-07-28 12-41-14](https://github.com/muneeb-mbytes/SystemVerilog_Course/assets/126483491/2510ae13-2c2c-423c-99f3-15f110042fbc)


![image](https://github.com/muneeb-mbytes/SystemVerilog_Course/assets/126483491/ac804795-39f9-4f22-b10b-615f350363bd)

