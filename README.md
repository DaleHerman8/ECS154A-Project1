# Project 1 README

Student: Dale Herman (920862742)

## Project Status


## Known Issues
There are no known issues in the project, aside from being not fully optimized.

## References
I only used in-class notes/resources for this project.

## Generative AI Use
I did not use generative AI for this project.


### Prompt 1
Use Logisim Evolution to design a circuit to do a three-bit unsigned comparison of two
values. Use X2, X1, X0 and Y2, Y1, Y0 as inputs. Outputs should be E and N. E is true
if X = Y and N is true if X < Y. 

### Response 1
First, to get E, we use XNOR gates on X0 and Y0, X1 and Y1, and X2 and Y2. These gates are true if and only if the two inputs are the same. The outputs of these XNORs are then put into an AND gate and then output to E, as all of the bits must be the same for the two values to be equivelant. 

Next, to get N, we have three AND gates into one three input OR that outputs N. The first AND gate (2-input) checks if Y2 > X2, because if it is, N is true. The second AND gate (3-input) takes E2 from our XNORs to validate that X2 and Y2 are the same and, if they are, check if Y1 > X1. If both of these conditions are true, then N is true. Lastly, the third AND gate (4-input) takes both E2 and E1 from our XNORs as it addresses the case where X2 and Y2 as well as X1 and Y1 are the same. It then checks the last pair, X0 and Y0, to see if Y0 > X0. If it is, then N is output as true.


### Changes 1
Initially, I tried to use truth tables for the first section of this problem, but I quickly found that just thinking about it logically helped me arrive at my solution. 


### Prompt 2
Use Logisim Evolution to design a circuit to convert a 4-bit binary value into a 4-bit Gray
code. In a Gray code successive values differ in only one bit. Your Gray code will be based
upon the last digit of you SID

### Response 2
My Gray code is based on 2 (my SID last digit). To solve this problem, I found it easiest to make K-maps for the 4 individual Gray code bits. I also quickly realized in making these that G3 was just the value of NOT B3, so I didn't fully make a K-map. However the K-maps for G2, G1, and G0 are as follows:

G2:
                | 
      __________|__________
      |  1 |  0 |  1 |  0 |           
      |____|____|____|____|____
      |  1 |  0 |  1 |  0 |
______|____|____|____|____| 
      |  1 |  0 |  1 |  0 |
      |____|____|____|____|____
      |  1 |  0 |  1 |  0 |
      |____|____|____|____|
                |
                | 

G1:
                | 
      __________|__________
      |  0 |  1 |  1 |  0 |           
      |____|____|____|____|____
      |  0 |  1 |  1 |  0 |
______|____|____|____|____| 
      |  1 |  0 |  0 |  1 |
      |____|____|____|____|____
      |  1 |  0 |  0 |  1 |
      |____|____|____|____|
                |
                | 


G0:
                | 
      __________|__________
      |  0 |  0 |  0 |  0 |           
      |____|____|____|____|____
      |  1 |  1 |  1 |  1 |
______|____|____|____|____| 
      |  0 |  0 |  0 |  0 |
      |____|____|____|____|____
      |  1 |  1 |  1 |  1 |
      |____|____|____|____|
                |
                | 

From these three K-maps I derived the following:
G2 = ((NOT B3) AND (NOT B2)) OR (B3 AND B2)
G1 = (B2 AND (NOT B1)) OR ((NOT B2) AND B1 )
G0 = ((NOT B1) AND B0) OR (B1 AND (NOT B0))

From these equations I was able to make the appropriate circuits for each bit which I wired to the outputs. 

### Changes 2
This problem was pretty straightforward, no major changes were made in the process.


### Prompt 3
Use Logisim Evolution to design a circuit to convert a five-segment counting rod like
encoding to a seven-segment display output. Make sure to get all correct encodings of vertical and horizontal lines to the seven-segment display.

### Response 3
This problem I approached essentially as two separate problems in one. First, we had to turn the counting rod input into a signal we can use in the circuit. Then, we take this encoded signal and wire it to our outputs to display the correct corresponding digit.

To start, I wired all of the digits that shared vertical line numbers (e.g. 4 and 9, 1 and 6, 0 and 5, etc.). These were easier to wire together because the only thing differentiating them is whether the horizontal line is true or not. 0 and 5 and 4 and 9 were the simplest, as all you have to check is whether all the vertical lines are activated (or not) and then check the horizontal line. 

It starts getting more complicated when we get into 3 lines and 2 lines, because ANY of the three lines can be activated to be counted as 3. Furthermore, for 3 and 8, we use 4 AND gates and 1 OR to check if any 3 of the lines are activated, and then an AND to check if the horizontal is on, similar to the previous pairs. For 2 and 7, I used similar logic as before, checking all of the combinations of 2 rods and then checking the horizontal. To finish this section, 1 and 6, I used two stages of XORs to check if any 1 of the inputs is activated, but no more than that. All of the outputs from these pairs were then taken to the second part of the circuit, where I wired them to match the corresponding display output. 

For this part of the problem, I observed the provided figure of the display and wrote down what values caused what outputs to be inactive (0). I then used OR gates to take the numbers for which each output was false, and then wired them each into an XOR with a second constant input of 1. By doing so, the system default has all cells set to 1, and then turns off the appropriate cells for the given input. I felt this to be more efficient because many of the cells are used in more numbers than they're not used in, so only for 1 of them (E) was it less efficient. 

### Changes 3
I had some issues while working on this problem with outputs clashing with one another (e.g. 1 would output on 2 and 3). To avoid this issue I added in another layer of AND gates that check to see if outputs of greater value are true and, if they are, not output the lesser value. This took more gates/connections for the numbers with fewer vertical lines (except 0 and 5, because no vertical lines have to be accounted for, so 0 only needs to check 1). Once I had this change fully implemented, my system worked. 

*I used Z OR (NOT Z) for the input into the XORs because this was before I knew there was a constant feature in Logisim. 