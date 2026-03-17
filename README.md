# Multiplexers and Demultiplexers

In this lab you have learned about multiplexers and demultiplexers.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Names
Tylor Sorenson, Bryson Leatham

## Summary
In this lab, we implemented a 4-to-1 multiplexer and a 1-to-4 demultiplexer in Verilog and connected them together on the Basys3 FPGA board. The multiplexer selects one of four 4-bit inputs (CEO, You, Fred, or Jill) using two selector buttons and sends that data to a single output. The demultiplexer then routes that 4-bit signal to one of four destinations (Library, Fire Department, School, or Rib Shack) based on another pair of selector buttons. An enable button controls whether the data passes through the system. Switches were used to input data and LEDs displayed the selected outputs.
## Lab Questions


### In plain English describe the function and use of a multiplexer.
A circuit that chooses one signal from several inputs and sends it to one output. It uses control signals to decide which input gets passed through. In other words, it works like a switch that picks one of several options.
### In plain English describe the function and use of a demultiplexer.
Its like a reverse MUX. A circuit that takes one signal and sends it to one of several outputs. It uses control signals to decide which output receives the signal. In other words, it works like a switch that directs the signal to one of several places.
### What other uses might these circuits have? (Think Shannon’s)
Multiplexers and demultiplexers can also be used to implement logic functions, based on Shannon’s Expansion Theorem. By using the select lines as variables and connecting the inputs to fixed values or other signals, a multiplexer can act like different logic gates and perform Boolean functions. This allows complex digital circuits to be built using multiplexers instead of many separate logic gates.
