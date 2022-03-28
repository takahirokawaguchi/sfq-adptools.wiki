# Functions
* Calculate the arrival times at the pins of the cells
* Display the arrival times
* Calculate the timing slacks
* Output the result of the timing slacks

# How to use
Click SFQ-ADP -> diaplay arrival time -> OK

# Option
![sta](https://user-images.githubusercontent.com/2383534/160332663-84c0de6f-5464-4702-a565-ffd2c84e89cb.png)
* net delay
> * zero: net delay is 0
> * manhatan: net delay is (0.1597 / 0.1875) * manhattan distance
> * net_length: net delay is (0.1597 / 0.1875) * the sum of the lengths of the figs in the net
> * net_length_layout: net delay is (0.1597 / 0.1875) * the sum of the lengths of the wires corresponding to the net in Layout Editor
* max (min) bias voltage
> * 100% is nominal voltage 
> * Selectable in 5% increments
* static timing analysis
> * off: do not output [timing slacks]()
> * on: output all [timing slacks]()
> * filtering: output filtered [timing slacks]

# Configuration
Edit configuration files (if not, they are automatically generated)
* inputTimeMap*.txt
* designIntention_*.csv


# Output
Timing slacks, the difference of PTL cells
* timingslack_*.csv