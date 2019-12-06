Following are the steps to enable UART on BeagleBone Black running bare Linux built using Buildroot.

Similar steps should work for enabling I2C and SPI (it has not been tested).

### **Step 1:**

Open am335x-bone-common.dtsi file located at the path as shown in the following figure.
![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/step_1.PNG)

### **Step 2:**

Add the following lines in am335x-bone-common.dtsi file. 

(Refer to the P8 and P9 headers of BBB to make sense of the following lines of code: [Cape Expansion Headers](https://www.mathworks.com/help/supportpkg/beagleboneio/ug/beaglebone_black_pinmap.png) --- [P8 Header](https://vadl.github.io/images/bbb/P8Header.png) --- [P9 Header](https://vadl.github.io/images/bbb/P9Header.png))

![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/step_2_1.PNG)
![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/step_2_2.PNG)

### **Step 3:**

Remove the following files.
![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/step_3_1.PNG)
![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/step_3_2.PNG)
![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/step_3_3.PNG)

### **Step 4:**

Run the provided build script.
![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/step_4.PNG)

### **Proof:**

dmesg can be checked on BeagleBone Black to confirm the activation of UART.
![](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/proof.png)
ttyO1, ttyO4 and ttyO5 will now be visible in /dev/.

### **References:**

1. https://groups.google.com/forum/#!topic/linux.kernel/kwYvQJjJWpg
2. http://wind.cs.purdue.edu/doc/beaglebone_ubuntu.html
3. [TI Device Tree Overview](https://github.com/cu-ecen-5013/final-project-assignment-MohitRane8/blob/master/wiki_images/7635.Device%20Tree%20Overview.pdf)
4. http://aut.elektro.dtu.dk/staff/sh/rsewiki/BBB_guide_101v3.pdf
5. https://buildroot.org/downloads/manual/manual.html
