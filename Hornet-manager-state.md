# Setup
Due to the cross dependency between objects the Hornet manager must be constructed in an external factory. Once all links are created the start function must be called wich act like the constructor for the now fully built harnet manager object. This sets default states and starts and thread in other components.

# States

## Init
Used during construction only, ignore all input from interrupts.

## Connect
Used when the drone is first looking for a connection to the base station. This state should only exist once at the start.the reconection state should be used if comunications is lost 