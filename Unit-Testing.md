# Overview 
The intention of the uni tests it to test the functionality of code modules themselves in absence of the hardware. Simulated hardware data should be used to ensure repeat-ability of test.

# Test package
To simplify the testing we are using the ArduinoUnit library (https://github.com/mmurdoch/arduinounit). Because this is an external libraries it must be added to the project (see setup). Please note that the library must be manually added on every computer that uses it, it cannot just be copied from person to person. This is because its your local version of the Arduino IDE that manages external libraries.

# Structure
Due to the limitations of the Arduino IDE and visual micro we cannot have test in a separate project as we usually would so instead we have to make them inbuilt into the code itself. To ensure no test code is built for the main version ALL TEST CODE MUST BE INSIDE A #DEFINE REGION THAT WILL NOT BE COMPLIED IF TESTING IS NOT ENABLED. Tests can be switched on from the main .ino file. At the top of the file there is #define BUILD_TYPE and this can be set as either FOR_HARDWARE or FOR_TEST. When FOR_HARDWARE is set the test should not even be compiled. When FOR_TEST is set the regular build cycle for the code will not run and instead the tests will run.

Tests are to be put into a file relating to the component they wish to test. For example the test for the circular buffer are in the Test_CircularBuffer file. This file must be included in the .ino file for the tests to be found.

Tests are to be named based on the component they test and they what they test for example CircularBuffer_Setup

# How to make a test
A test in ArduinoUnit  follow this pattern

test(<NAME>)
{
	<TEST HERE>
}

Were <NAME> is the name of the test and <TEST HERE> is the test code. Please note that Name dose not need to be in "".