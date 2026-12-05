# EXP 6 : SIMULATION OF MUTLTIRATE DSP WITHOUT FUNCTION

## AIM: 

To perform and verify multirate DSP without function using SCILAB.

## APPARATUS REQUIRED: 
PC installed with SCILAB. 

## PROGRAM : 

clc;
clear;
close;

// Input sequence
x = [1 2 3 4];
N = length(x);
n = 0:N-1;

// Plot input signal
subplot(3,1,1);
plot2d3(n,x);
xlabel("n");
ylabel("Amplitude");
title("Input Signal");

// Upsampling by factor L=2
L = 2;
xu = zeros(1,N*L);

for i = 1:N
    xu((i-1)*L+1) = x(i);
end

nu = 0:length(xu)-1;

// Plot upsampled signal
subplot(3,1,2);
plot2d3(nu,xu);
xlabel("n");
ylabel("Amplitude");
title("Upsampled Signal");

// Downsampling by factor M=2
M = 2;
xd = [];

for i = 1:M:length(xu)
    xd = [xd xu(i)];
end

nd = 0:length(xd)-1;

// Plot downsampled signal
subplot(3,1,3);
plot2d3(nd,xd);
xlabel("n");
ylabel("Amplitude");
title("Downsampled Signal");

## OUTPUT: 

<img width="751" height="572" alt="image" src="https://github.com/user-attachments/assets/4d18d317-d1aa-4491-b889-0e4d85597ea5" />

## RESULT: 
Thus the decimation process by a factor M and interpolation process by a factor L using 
SCILAB was implemented. 
