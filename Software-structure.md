# Main operation
A centerla HornetManager class stores the state of hornet and is responsible for receiving and routing messages between relevent components

# Construction
Because the HornetManager Class has many circular dependencies it must be constructed ina  factory, this is done in the arduino Setup method.

# Config
The firmware can run for difrent board targets and XBee targes, to facilitae this all "magic num,bers" are stored in a header file called CONFIG that has different #defins based on the target board, change the board here if building for a different platform