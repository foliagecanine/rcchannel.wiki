# Welcome to the RCChannel wiki!
The RCChannel library is for RC receivers that produce a PWM output. Usually they have a connector similar to:  
`|S|+|-|`  
Where S is signal, + is VCC, and - is GND.  
  
The signal pin must be connected to an interrupt-capable pin.  
You can find a list of interrupt-capable pins at https://www.arduino.cc/reference/en/language/functions/external-interrupts/attachinterrupt/

Ensure the device is powered properly (with correct voltage, etc.) and the RC controller is switched <ins>**ON**</ins>. The RC receiver may not produce any signals if the RC controller is not on.  

## Installation
In the Arduino software, select _Sketch->Include Library ->Add ZIP library_ and select the ZIP file containing the RCChannel library.  
You can find a ZIP release in the Releases section on GitHub.

## Code
The RCChannel library is a bit more complex to set up than normal libraries.  
First, include the header file:
```C++
#include <RCChannel.h>
```
After this, you need to define an RCChannel pointer (which we will use later):
```C++
RCChannel *rcPtr;
```
Next, you need to create a function that calls the RCChannel pointer's pwmInterrupt() function:
```C++
void rcIRQ() {
  rcPtr->pwmInterrupt();
}
```
Then you need to define an RCChannel object.  
The first parameter it takes is the pin which the Signal is connected to.  
The second parameter is the function that calls the RCChannel pointer's pwmInterrupt() function.  
The third parameter is the RCChannel pointer.
```C++
RCChannel rc(RC_PIN /* Change this to the pin you want to use */, rcIRQ, &rcPtr);
```
More parameters are available and are detailed in the [Functions Page](Functions)  
  
To initialize the receiver, you need to call the RCChannel's begin() function somewhere in your code (most likely in setup()):
```C++
void setup() {
  rc.begin();
}
```
  
Now you can call and use the getDataFromRC() function in your code, for example:
```C++
void loop() {
  Serial.println(rc.getDataFromRC()); // Make sure you called Serial.begin(...) first
}
```
  
## Going further
More examples are available in the Arduino examples folder. To choose an example, select _File->Examples->RCChannel_ for a list of examples.
Additional functions and functionality is detailed in the [Functions Page](Functions)