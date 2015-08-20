# Servo.h, RPLidar.h ,ArduinoUnit.h missing
## Cause
Libraries are managed by the Arduino IDE not the project so if the project is copied or checked out onto a new computer it will not find them.
## Fix
Re add the library, see setup