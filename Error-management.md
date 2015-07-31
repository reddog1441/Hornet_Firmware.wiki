Due to the fact that the arduino system dont suport exeptions we use a dedicated error object. This object is passed everyere as a refrence to increase efrfiancy. The error object can hold up to 10.

Add the posible error codes to the function header

	/**
	 * \fn	int CircularBuffer_Manager::remove(Error *e)
	 *
	 * \brief	Removes an object from the buffer
	 *
	 * \author	Nicholas
	 * \date	1/08/2015
	 *
	 * \throw	E_ILLEGAL_ACCESS	If full
	 *
	 * \return	The index of the object to remove
	 */

If an object in a funtion needs a E the heigher object must take it