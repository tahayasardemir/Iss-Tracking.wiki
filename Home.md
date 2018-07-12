Welcome to the Iss-Tracking wiki!

We made a 2 axis tracking system that tracks the ISS at any location. 

The process are as fallows
1. Searched and tried to understand basic orbital mechanics concepts
2. Chose a microcontroller that is suitable for our purpose (Arduino Uno)
3. Found our position vector in ECI 
4. Found the position vector of ISS in ECI 
    *  Got TLE data and found the position of ISS at epoch time ()
    *  Calculated the current position using time difference with epoch time and local time 
5. Used the information from (3) and (4) transformed the vectors in to topocentric-horizontal inertial frame. 
6. Using tranformed vectors, took the vectorel difference and found our Azimuth and Elevation angles.
7. We choose to control our system via serial port connection through Matlab. Using found look angles, we controlled our system 

We know that our system does not gives very accurate results. For much more accurate results we suggest using STK codes

Working System Video
[Youtube](https://youtu.be/Cw5ufyPqywI)