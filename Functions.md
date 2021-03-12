# Functions
<details>
<summary>RCChannel: Create an RCChannel object.</summary>
<p>

```C++
RCChannel(int channel, void (*interruptFunction)(void), RCChannel **rcPtr);
RCChannel(int channel, void (*interruptFunction)(void), RCChannel **rcPtr, int mapLow, int mapHigh);
RCChannel(int channel, void (*interruptFunction)(void), RCChannel **rcPtr, int mapLow, int mapHigh, int minMap, int maxMap);
RCChannel(int channel, void (*interruptFunction)(void), RCChannel **rcPtr, int mapLow, int mapHigh, int minMap, int maxMap, int deadZoneMin, int deadZoneMax, int deadZoneValue);
```
```
RCChannel : 3, 5, 7, or 10 parameters.

int channel                    : Pin connected to Signal pin on RC receiver
void (*interruptFunction)(void): Function that will be called when an interrupt occurs (when PWM data is sent by the RC receiver)
RCChannel **rcPtr              : Pointer to an RCChannel pointer. Used for initializing the interrupt.
[optional1] int mapLow         : Lowest value expected to be received. Will be mapped to 0 or minMap if set.
[optional1] int mapHigh        : Highest value expected to be received. Will be mapped to 255 or maxMap if set.
[optional2] int minMap         : The value to map the lowest value to. For example, if the data from the RC receiver is mapLow or lower, this
                                 value will be outputted.
[optional2] int maxMap         : The value to map the highest value to. For example, if the data from the RC receiver is mapHigh or higher, this
                                 value will be outputted.
[optional3] int deadZoneMin    : The minimum value of the dead zone.
[optional3] int deadZoneMax    : The maximum value of the dead zone.
[optional3] int deadZoneValue  : The value that will be outputted if the data is inside the dead zone. For example, if the mapped data is greater
                                 than deadZoneMin and less than deadZoneMax, this value will be outputted instead.
                                 Note that the dead zone is applied AFTER the data is mapped using mapLow, mapHigh, minMap, and maxMap.
```
</p>
</details>
<details>
<summary>begin: Initialize the RCChannel.</summary>
<p>

```C++
void begin()
```
```
begin : 0 parameters.
```
</p>
</details>
<details>
<summary>setMap: Set or adjust mapping values and enable data mapping.</summary>
<p>

```C++
void setMap(int mapLow, int mapHigh);
void setMap(int mapLow, int mapHigh, int minMap, int maxMap);
```
```
setMap : 2 or 4 parameters.

int mapLow                     : Lowest value expected to be received. Will be mapped to 0 or minMap if set.
int mapHigh                    : Highest value expected to be received. Will be mapped to 255 or maxMap if set.
[optional1] int minMap         : The value to map the lowest value to. For example, if the data from the RC receiver is mapLow or lower, this
                                 value will be outputted.
[optional1] int maxMap         : The value to map the highest value to. For example, if the data from the RC receiver is mapHigh or higher, this
                                 value will be outputted.
```
</p>
</details>
<details>
<summary>setDeadZone: Set or adjust the dead zone values and enable the dead zone.</summary>
<p>

```C++
void setDeadZone(int deadZoneMin, int deadZoneMax, int deadZoneValue);
```
```
setDeadZone: 3 parameters.

int deadZoneMin                : The minimum value of the dead zone.
int deadZoneMax                : The maximum value of the dead zone.
int deadZoneValue              : The value that will be outputted if the data is inside the dead zone. For example, if the mapped data is greater
                                 than deadZoneMin and less than deadZoneMax, this value will be outputted instead.
                                 Note that the dead zone is applied AFTER the data is mapped using mapLow, mapHigh, minMap, and maxMap and only if
                                 mapping is enabled.
```
</p>
</details>
<details>
<summary>disableMap: Disable mapping.</summary>
<p>

```C++
void disableMap();
```
```
disableMap : 0 parameters.
```
</p>
</details>
<details>
<summary>disableDeadZone: Disable the dead zone.</summary>
<p>

```C++
void disableDeadZone();
```
```
disableDeadZone : 0 parameters
```
</p>
</details>
<details>
<summary>pwmInterrupt: interrupt function for reading the RC data.</summary>
<p>

```C++
void pwmInterrupt();
```
```
pwmInterrupt : 0 parameters
```
</p>
</details>

See the [Home Page](Home) or the Arduino examples for how to use pwmInterrupt().

<details>
<summary>getDataFromRC: wait for and get a mapped and dead-zoned value from the RC receiver</summary>
<p>

```C++
int getDataFromRC();
```
```
getDataFromRC : 0 parameters

return                         : Mapped and dead-zoned value from the RC receiver
```
</p>
</details>
<details>
<summary>lastDataFromRC: get a mapped and dead-zoned value from the RC receiver, but do not wait for new data</summary>
</p>

```C++
int lastDataFromRC();
```
```
lastDataFromRC : 0 parameters

return                         : Mapped and dead-zoned value from the RC receiver
```
</p>
</details>