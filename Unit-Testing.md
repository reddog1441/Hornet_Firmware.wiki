# Overview 
The intention of the uni tests it to test the functionality of code modules themselves in absence of the hardware. Simulated hardware data should be used to ensure repeat-ability of test.

# Test package
To simplify the testing we are using the ArduinoUnit library (https://github.com/mmurdoch/arduinounit). Because this is an external libraries it must be added to the project (see setup). Please note that the library must be manually added on every computer that uses it, it cannot just be copied from person to person. This is because its your local version of the Arduino IDE that manages external libraries.

# Structure
The tests by there nature need to run on the hardware so there is a separate bu
