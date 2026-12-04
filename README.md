# SIMULATION-OF-MEAN-AND-VARIANCE-USING-SCILAB-T1-M4-ODD
# AIM

To write a program for mean, variance and cross correlation in SCILAB and verify the output.

# EQUIPMENTS NEEDED

* Computer with i3 Processor
* SCILAB

# ALGORITHM

1. **Define the Function:** Specify the function you want to simulate. For example,
   `f(x) = sin(x)` or any other function.

2. **Generate Sample Points:** Decide on the range and the number of sample points. Generate these sample points within the desired range.

3. **Evaluate the Function:** Compute the function values at each of these sample points.

4. **Compute Mean, Variance and Cross Correlation:** Use Scilab's functions to calculate the mean and variance of the computed function values.

5. **Display Results:** Output the computed mean, variance and Cross Correlation.

# PROCEDURE

* Refer Algorithms and write code for the experiment.
* Open SCILAB in System.
* Type your code in New Editor.
* Save the file.
* Execute the code.
* If any Error, correct it in code and execute again.
* Verify the generated results.

# CODE
clear;
clc;

// MEAN VALUE

function X=f(x)
    z=2*(1-x)^2;  // Marginal Probability Density Function
    X=x*z;
endfunction

a=0;
b=1;

EX=intg(a,b,f);  // Mean value of X

function Y=c(y)
    z=2*(1-y)^2;  // Marginal Probability Density Function
    Y=y*z;
endfunction

EY=intg(a,b,c);  // Mean value of Y

disp(EX,"i) Mean of X =");
disp(EY,"Mean of Y =");

// VARIANCE

function X=g(x)
    z=2*(1-x)^2;  // Marginal Probability Density Function
    X=x^2*z;
endfunction

EX2=intg(a,b,g);

function Y=h(y)
    z=2*(1-y)^2;  // Marginal Probability Density Function
    Y=y^2*z;
endfunction

EY2=intg(a,b,h);

vX2=EX2-(EX)^2;  // Variance of X
vY2=EY2-(EY)^2;  // Variance of Y

disp(vX2,"ii) Variance of X =");
disp(vY2,"Variance of Y =");

// CROSS CORRELATION

x=input("Type in the reference sequence = ");
y=input("Type in the second sequence = ");

n1=max(size(y))-1;
n2=max(size(x))-1;

r=corr(x,y,n1);

plot2d3(r);
xtitle("Cross Correlation","Lag","Correlation");
# TABULATION

<img width="764" height="1280" alt="image" src="https://github.com/user-attachments/assets/65906c73-2608-4379-a9b7-57f822368cd0" />

# CALCULATION
<img width="1600" height="1435" alt="image" src="https://github.com/user-attachments/assets/5f09a56f-7995-4414-879a-88800f6ad1b5" />
<img width="813" height="1280" alt="image" src="https://github.com/user-attachments/assets/f3b62b85-b46a-4d30-bf4e-6c8c122f8004" />
<img width="772" height="1280" alt="image" src="https://github.com/user-attachments/assets/a8397c2a-696f-46d0-9ddd-8f65643156a1" />
<img width="1600" height="1583" alt="image" src="https://github.com/user-attachments/assets/54958360-8675-43c7-bebb-d6044a88b9af" />

# OUTPUT
<img width="918" height="1280" alt="image" src="https://github.com/user-attachments/assets/313133ab-0061-4add-95cb-b7c0c40d1712" />

# RESULT
Thus, the mean ,variance and cross correlation are executed in SCILAB and output is verified.
