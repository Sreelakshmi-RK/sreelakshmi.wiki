# Day 3 : Library Cell design using Magic layout and Characterisation of Library Cell
**Spice deck**
* Spice deck is the one which gives information regarding the connectivity of components.In other words we can call this as netlist. 

**Component values**
The components which are used are PMOS and NMOS.The width and length value of these play an important role in determining the output. The W and L values of PMOS and NMOS respectively are
> M1:PMOS W/L=0.375u / 0.25 
> M2 :NOMS W/L=0.375u / 0.25u 

**Node**
* A Node is a point where in between component is present. Node is a positive number starting from 0 to n.It can be either vdd,gnd,in,out.
The Model parameters and netlist description of PMOS and NMOS are as follows
PMOS:
Pre-layout and post-layout simulation
* M1 out in Vdd  Vdd  pmos W=0.375u L=0.25u
The above M1 represents PMOS which is connected in the specified order of drain gate source substrate.
NMOS:
* M2 out in 0  0  nmos  W=0.375u  L=0.25u
The above M1 represents NMOS which is connected in the specified order of drain gate source substrate.
* Cload out 0 10f
Here the load capacitor connected between the out and 0 node having a value of 10fF is specified in the above spice statement.
* Vdd vdd 0 2.5
Here also the power supply Vdd is connected between the vdd and 0 nodes and has value 2.5V is specified in the above spice statement.
Vin in 0 2.5
**Commands for simulating CMOS inverter**
* The following represents the commands for simulating spice model of CMOS inverter
* .op
* .dc Vin 0 2.5 0.05
* The spice which are mentioned above are used to sweep input voltage from 0 to 2.5v in steps of 0.05v to get the output voltage.
The following represents the cases of PMOS and NMOS where there is variation in waveform
* When, `Wn = Wp = 0.375u and Ln,p = 0.25u - The (W/L)n = (W/L)p = 1.5 `
*  The VTC Curve is shifted towards the left and the switching threshold Vm = 0.98 V
* When, `Wn = 0.375u, Wp= 0.9375 ( observe that Wp = 2.5 * Wn ) `
*  The VTC Curve is exactly at the middle , and the switching threshold Vm = 1.2 V
* Hence we can observe the transfer characteristics of CMOS inverter are as follows

![47](https://user-images.githubusercontent.com/86832219/124352341-58fbee80-dc1d-11eb-8d99-ab019968f754.PNG)  ![48](https://user-images.githubusercontent.com/86832219/124352493-feaf5d80-dc1d-11eb-808b-d041e93d5ba0.PNG)
# 
**Layout of CMOS inverter**
* The layout is drawn taking the connectivity information from netlist and Euler path has to be taken into consideration.The DRC rules have to be considered for drawing a layout.DRC is a foundary document which gives information about spacing,extension,overlap,contact size etc.
**CMOS Inverter characterisation**
* The characterisation of Inverter depends upon the following factors
* Derive actual dimensions for the function
* Script to create layout in Magic
* Final layout and input output * 

* The standard cell library is obtained into our design by cloning git repository
* The git link is as follows
* `https://github.com/nickson-jose/vsdstdcelldesign.git`

![image](https://user-images.githubusercontent.com/86832219/124353140-59e34f00-dc22-11eb-98cc-92ab75c2b5bc.png)

![vsdstdcelldesign](https://user-images.githubusercontent.com/86832219/124353066-c6aa1980-dc21-11eb-9c47-c10735813386.PNG)

* The tech file is copied using cp command
![image](https://user-images.githubusercontent.com/86832219/124354361-3cfe4a00-dc29-11eb-8da1-424ff910d607.png)

![image](https://user-images.githubusercontent.com/86832219/124354184-666aa600-dc28-11eb-80a5-09b46be654a0.png)
![image](https://user-images.githubusercontent.com/86832219/124354520-096fef80-dc2a-11eb-9442-7930b0445e55.png)




