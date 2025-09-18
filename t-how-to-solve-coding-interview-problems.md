# How to solve coding interview problems
This article is based on Cracking the Coding Interview by Gayle Laakmann McDowell, a great book that I highly recommend.

The problem-solving flow is as follows:
1. Listen carefully to the problem
2. Example
3. Brute force solution
4. Optimize
5. Walkthrough
6. Implement
7. Test

## 1. Listen carefully to the problem
Make sure you understand the problem statement and requirements. Ask clarifying questions if needed.

Suggestions: 
- Take notes while the interviewer is explaining the problem.
- Repeat the problem in your own words to ensure you understand it correctly.

## 2. Example
Most examples are either too small (not covering edge cases) or special cases. The examples should give you a good idea of what the problem is about. 

Suggestions:
- Draw the example on paper or a whiteboard: it should be specific (using real numbers, strings, values), sufficiently large and general (not a special case).
- Debug the example by hand. Is it a special case? Why? 

## 3. Brute force solution
DO NOT CODE this solution. Start with a simple brute-force solution that works, even if it's not efficient. This helps you understand the problem better and can serve as a baseline for optimization.

Note: Some candidates think that the brute-force solution would be obvious and terrible and that the interviewer wants to see the optimal solution right away. This is not true. The interviewer wants to see your problem-solving skills and how you approach the problem. Also, not every candidate can come up even with a brute-force solution, meaning it is a good starting point.

## 4. Optimize
Apply the BUD optimization:
- **B**ottleneck: Identify the bottleneck in your brute-force solution. Where is the most time or space being consumed?
- **U**nnecessary work: Look for any unnecessary work being done. Can you eliminate redundant calculations or data structures?
- **D**uplicate work: Check if there is any duplicate work being performed. Can you reuse results or avoid repeating the same calculations?

Additionally:
- Is there any info in the problem description that is not being used?
- Is there any trade off between time and space that can be made? Example: using a hash table to store intermediate results.
- When you solve it manually, do you notice any patterns that can be used to optimize the solution?

## 5. Walkthrough
Before coding, walk through your optimized solution with a few examples to ensure it works correctly and efficiently.

## 6. Implement
Write the code for your optimized solution. Make sure to follow best practices and write clean, readable code. Use meaningful variable names, add comments where necessary, and format your code properly. Use functions to break down your code into smaller, manageable pieces. Add error handling to account for edge cases and invalid inputs.

The code should be:
- Correct: It should solve the problem as specified.
- Efficient: It should be optimized for time and space complexity.
- Simple: If it can be 10 lines instead of 1000, it should be.
- Readable: It should be easy to understand - what it does and how it does it, preferably without many comments.
- Maintainable: It should be easy to modify and extend in the future.


## 7. Test
Test your code with various test cases including edge cases. Make sure it produces the expected output and handles errors gracefully. If you find any bugs, don't rush to fix them immediately. Take a step back, analyze the problem, and come up with a plan to fix it. You don't want the interviewer to see you panic or get frustrated and getting back and forth.
