This document outlines the function of the coms encode class

This object is designed to take message request from other components and convert them into valid messages and send them over the communications lines.

This component supports Serial communications as well as xbee API communications, which one to use its based on the COM_MODE option in the config file.

Due to the nature of the class it must know about all classes that call it so that it can encode communications properly.

Each message type has its own buffer of messages. The buffer is managed by a circular buffer managers (this cant be a regular circular buffer because you cannot return solid char array in c++). Buffer sizes are managed in the config file.
