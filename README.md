# Number Theory: Addition

In this lab, you’ve learned about One Hot and Binary state machines and how to build them.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Questions

### Compare and contrast One Hot and Binary encodings
One Hot encodings uses a d flip flop for every state that is from each letter like A,B,C,etc... Binary encodings on the other hand use a d flip flop for every bit that is used to reference a letter like A or B.
So Binary encodings for letters from A to E used 3 d flip flops but One hot encodings used 5 d flip flops.

### Which method did your team find easier, and why?
The one hot was easier because we just had to create a d flip flop for each letter and then assign variables for the next values.
### In what conditions would you have to use one over the other? Think about resource utilization on the FPGA.
If I wanted to use less resources I would use the Binary encodings because they could end up using less.
