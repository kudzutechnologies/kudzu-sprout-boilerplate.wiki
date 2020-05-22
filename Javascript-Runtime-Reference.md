<!-- MarkdownTOC -->

* [Language Features](#language-features)
* [Entry Points](#entry-points)
    - [1. Standard Entry Points](#1-standard-entry-points)
    - [2. Module Life-Cycle](#2-module-life-cycle)
    - [3. Events](#3-events)
* [Functions](#functions)
    - [1. Timers](#1-timers)
        * [`setTimeout(function_handler, timeout_ms)`](#settimeoutfunction_handler-timeout_ms)
        * [`clearTimeout(timer_id)`](#cleartimeouttimer_id)
        * [`setInterval(function_handler, interval_ms)`](#setintervalfunction_handler-interval_ms)
        * [`clearInterval(timer_id)`](#clearintervaltimer_id)
    - [2. Built-in LED](#2-built-in-led)
        * [`ledOn()`](#ledon)
        * [`ledOff()`](#ledoff)
        * [`ledBlink(on_ms, off_ms, blinks)`](#ledblinkon_ms-off_ms-blinks)
    - [3. Idle Management](#3-idle-management)
        * [`markBusy()`](#markbusy)
        * [`markIdle()`](#markidle)
    - [4. External Peripherals](#4-external-peripherals)
        * [`enablePeripherals()`](#enableperipherals)
        * [`disablePeripherals()`](#disableperipherals)
    - [5. System Commands](#5-system-commands)
        * [`restart()`](#restart)
        * [`deepSleep()`](#deepsleep)
    - [6. Digital I/O](#6-digital-io)
        * [`pinMode(pin, [INPUT | OUTPUT | INPUT_PULLUP | INPUT_DOWN])`](#pinmodepin-input-%7C-output-%7C-input_pullup-%7C-input_down)
        * [`digitalWrite(pin, [HIGH | LOW])`](#digitalwritepin-high-%7C-low)
        * [`digitalRead(pin)`](#digitalreadpin)
    - [7. Analog](#7-analog)
        * [`analogRead(pin)`](#analogreadpin)
    - [8. I2C Interface](#8-i2c-interface)
        * [`i2cReset()`](#i2creset)
        * [`i2cRead(addr, num_bytes)`](#i2creadaddr-num_bytes)
        * [`i2cWrite(addr, [data])`](#i2cwriteaddr-data)
        * [`i2cWriteRead(addr, [data], num_bytes)`](#i2cwritereadaddr-data-num_bytes)
    - [9. Network Functions](#9-network-functions)
        * [`sendData([string|array], [CRITICAL | DEFAULT | LOW_POWER] )`](#senddatastring%7Carray-critical-%7C-default-%7C-low_power-)
        * [`sampleAllSensors()`](#sampleallsensors)
        * [`sampleAdd(sensor, { key: value })`](#sampleaddsensor--key-value-)
        * [`samplesFlush()`](#samplesflush)
    - [10. Built-in Sensors](#10-built-in-sensors)
        * [`getBatterySoC()`](#getbatterysoc)
        * [`getBatteryVoltage()`](#getbatteryvoltage)
        * [`getTemperature()`](#gettemperature)
    - [11. Time Functions](#11-time-functions)
        * [`millis()`](#millis)
        * [`micros()`](#micros)
    - [12. Math Functions](#12-math-functions)
        * [`random()`](#random)
        * [`abs(value)`](#absvalue)
        * [`sq(value)`](#sqvalue)
        * [`sqrt(value)`](#sqrtvalue)
        * [`log(value)`](#logvalue)
        * [`cos(value)`](#cosvalue)
        * [`sin(value)`](#sinvalue)
        * [`tan(value)`](#tanvalue)
        * [`max(a,b)`](#maxab)
        * [`min(a,b)`](#minab)
        * [`constrain(value, min, max)`](#constrainvalue-min-max)
        * [`map(value, fromLow, fromHigh, toLow, toHigh)`](#mapvalue-fromlow-fromhigh-tolow-tohigh)
        * [`round(value)`](#roundvalue)
        * [`floor(value)`](#floorvalue)
        * [`ceil(value)`](#ceilvalue)
    - [13. SD Card Functions](#13-sd-card-functions)
        * [`sdFileWrite(filename, contents)`](#sdfilewritefilename-contents)
        * [`sdFileAppend(filename, contents)`](#sdfileappendfilename-contents)
        * [`sdFileRead(filename, [offset, [length=256]])`](#sdfilereadfilename-offset-length256)
        * [`sdFileSize(filename)`](#sdfilesizefilename)
    - [14. System Functions](#14-system-functions)
        * [`getRunlevel()`](#getrunlevel)
        * [`setRunlevel(level)`](#setrunlevellevel)
* [Events](#events)
    - [1. SensorHub Events](#1-sensorhub-events)
        * [`sensors.sample`](#sensorssample)
        * [`sensors.flush`](#sensorsflush)
    - [2. Uplink Events](#2-uplink-events)
        * [`uplink.error`](#uplinkerror)
        * [`uplink.done`](#uplinkdone)
        * [`uplink.data`](#uplinkdata)
    - [3. UART Events](#3-uart-events)
        * [`uart0.data`](#uart0data)
        * [`uart1.data`](#uart1data)
    - [4. System Events](#4-system-events)
        * [`runlevel.changing`](#runlevelchanging)
        * [`runlevel.reached`](#runlevelreached)

<!-- /MarkdownTOC -->

## Language Features

The Sprout Javascript Engine is using a very reduced subset of the ECMAScript specification in order to fit in the tight memory constraints of the embedded device.

The following restrictions apply:

- No standard library. No String, Number, RegExp, Date, Function, etc.
- **`JSON.parse()`** and **`JSON.stringify()`** are available.
- No closures, only lexical scoping (i.e. nested functions are allowed).
- No exceptions.
- No `new`. In order to create an object with a custom prototype, use
  **`Object.create()`**, which is available.
- Strict mode only.
- No `var`, only `let`.
- No `for..of`, `=>`, destructors, generators, proxies, promises.
- No getters, setters, `valueOf`, prototypes, classes, template strings.
- No `==` or `!=`, only `===` and `!==`.
- Strings are byte strings, not Unicode strings: `'ы'.length === 2`,
  `'ы'[0] === '\xd1'`, `'ы'[1] === '\x8b'`.
  String can represent any binary data chunk.


## Entry Points

The user code can be placed in any of the following entry-point functions. The engine will call-out to the respective function if it's defined.

### 1. Standard Entry Points

```js
function main() {
    ...
}

function loop() {
    ...
}
```

Like with any typical sketch, the default entry point functions that can be used are `main` and `loop`. 

`main` is called only once when the module is loaded, while `loop` is called at every system tick.


### 2. Module Life-Cycle

```js
function activate() {
    ...
}

function deactivate() {
    ...
}
```

The module life-cycle entry points `activate` and `deactivate` are triggered when the javascript module is activated or de-activated as a result of a manual operation or normal system boot.

### 3. Events

```js
onEvent("event_name", function() {
    ...
})
```

Unlike the default entry points, the system emits various events your sketch can subscribe to. Refer to the [events section](#events) for more details.


## Functions

The following functions are available to the Javascript scripting engine:


### 1. Timers

#### `setTimeout(function_handler, timeout_ms)`
#### `clearTimeout(timer_id)`
#### `setInterval(function_handler, interval_ms)`
#### `clearInterval(timer_id)`

Example:

```js
function sample() {
    print("Sampling sensor...");    
}

function setup() {
    setInterval(sample, 1000); // Sample every second
}
```

The `xxxTimeout` functions schedule the given function to be called after a given number of milliseconds. After the function is handled, the timer is expired and never fired again.

The `xxxInterval` function schedule a reoccurring invocation of the given function at a fixed interval. This will continue forever until the timer is canceled, or the module is deactivated.


### 2. Built-in LED

#### `ledOn()`
#### `ledOff()`
#### `ledBlink(on_ms, off_ms, blinks)`

Example:

```js
function handleFailure() {
    print("Failed");
    ledBlink(10, 10, 5); // 5 rapid blinks
}
function handleSuccess() {
    print("Success");
    ledBlink(500, 500, 2); // 2 slow blinks
}
```

Controls the built-in led on the board. The `ledOn` and `ledOff` commands permanently sets the led state.

The `ledBlink` command toggles the led, applying the given pattern.

### 3. Idle Management

#### `markBusy()`
#### `markIdle()`

Example:

```js
function sampleSensor() {
    markBusy();
    // do some work ...
    markIdle();
}
```

Toggles the module _busy_ state. While busy, the module prohibits the system from going into deep sleep.


### 4. External Peripherals

#### `enablePeripherals()`
#### `disablePeripherals()`

Example:

```js
function sampleSensor() {
    // Power-up external peripherals
    enablePeripherals();
    // Use the sensor ...

    // Cut the power from the peripherals
    disablePeripherals();
}
```

Toggles the power to the external peripherals. 


### 5. System Commands

#### `restart()`
#### `deepSleep()`

The `restart` function reboots the device.

The `deepSleep` schedules the system to enter deep sleep.


### 6. Digital I/O

#### `pinMode(pin, [INPUT | OUTPUT | INPUT_PULLUP | INPUT_DOWN])`
#### `digitalWrite(pin, [HIGH | LOW])`
#### `digitalRead(pin)`

Example:

```js
function setup() {
    pinMode(D0, OUTPUT);
    pinMode(D34, INPUT);
}

function loop() {
    let value = digitalRead(D34);
    digitalWrite(D0, value);
}
```

Similar to Arduino, these commands configure, write and read a digital GPIO pin.

The possible values for `pin` are:

<table>
    <tr>
        <th>Pin</th>
        <th>Alias</th>
        <th>Direction</th>
        <th>Description</th>
    </tr>
    <tr>
        <th>0</th>
        <td><code>D0</code></td>
        <td>In/Out</td>
        <td>Built-in LED / GPIO0</td>
    </tr>
    <tr>
        <th>16</th>
        <td><code>D16</code></td>
        <td>In/Out</td>
        <td>UART1 Rx / GPIO16</td>
    </tr>
    <tr>
        <th>17</th>
        <td><code>D17</code></td>
        <td>In/Out</td>
        <td>UART1 Tx / GPIO17</td>
    </tr>
    <tr>
        <th>18</th>
        <td><code>D18</code></td>
        <td>In/Out</td>
        <td>SPI SCK / GPIO18</td>
    </tr>
    <tr>
        <th>19</th>
        <td><code>D19</code></td>
        <td>In/Out</td>
        <td>SPI MISO / GPIO19</td>
    </tr>
    <tr>
        <th>23</th>
        <td><code>D23</code></td>
        <td>In/Out</td>
        <td>SPI MOSI / GPIO23</td>
    </tr>
    <tr>
        <th>25</th>
        <td><code>D25</code></td>
        <td>In/Out</td>
        <td>DAC1 / ADC2_CH8 / GPIO25</td>
    </tr>
    <tr>
        <th>26</th>
        <td><code>D26</code></td>
        <td>In/Out</td>
        <td>DAC2 / GPIO26</td>
    </tr>
    <tr>
        <th>27</th>
        <td><code>D27</code></td>
        <td>In/Out</td>
        <td>I2C SDA / GPIO27</td>
    </tr>
    <tr>
        <th>32</th>
        <td><code>D32</code></td>
        <td>In/Out</td>
        <td>I2C SCL / GPIO32</td>
    </tr>
    <tr>
        <th>33</th>
        <td><code>D33</code></td>
        <td>In/Out</td>
        <td>ADC1_CH5 / GPIO33</td>
    </tr>
    <tr>
        <th>34</th>
        <td><code>D34</code></td>
        <td>In</td>
        <td>External Interrupt</td>
    </tr>
    <tr>
        <th>36</th>
        <td><code>D36</code></td>
        <td>In</td>
        <td>ADC1_CH0 / GPIO36</td>
    </tr>
</table>


### 7. Analog

#### `analogRead(pin)`

Example:

```js
function setup() {
    pinMode(A33, INPUT);
}

function readNTC(pin) {
    let ntcNominalT = 25;       // Nominal temperature
    let ntcNominalR = 10e3;     // Resistance at 25°C
    let ntcBCoeff   = 3950;     // usually 3000-4000 
    let seriesResistor = 10e3;  // The other resistor

    // Analog reference is not the same as system voltage
    let vSys = 3.3;
    let vIn = analogRead(pin);

    // Compute NTC resistance connected with series resistor
    let R = (vIn * seriesResistor) / (vSys - vIn);

    // Compute temperature using Steinhart-Hart equation
    let steinhart = (log(R / ntcNominalR) / ntcBCoeff) +
                  (1.0 / (ntcNominalT + 273.15));
    return (1.0 / steinhart) - 273.15;  
}

function loop() {
    print("temp=", readNTC(A33));
}
```

Reads an analog voltage of the given pin and returns the read value in millivolts.

Not all pins are capable of reporting analog values. The possible values for `pin` are:

<table>
    <tr>
        <th>Pin</th>
        <th>Alias</th>
        <th>Description</th>
    </tr>
    <tr>
        <th>33</th>
        <td><code>A33</code></td>
        <td>ADC1_CH5 / GPIO33</td>
    </tr>
    <tr>
        <th>36</th>
        <td><code>A36</code></td>
        <td>ADC1_CH0 / GPIO36</td>
    </tr>
</table>


### 8. I2C Interface

#### `i2cReset()`
#### `i2cRead(addr, num_bytes)`
#### `i2cWrite(addr, [data])`
#### `i2cWriteRead(addr, [data], num_bytes)`

These helper functions implement th high-level interface to the external I2C bus available through the `SDA` (`GPIO27)`) and  `SCL` (`GPIO32)`).

The `i2cReset` resets the I2C bus by sending a STOP signal.

The `i2cRead` reads up to `num_bytes` bytes from the device with the given address. Returns an array with the read bytes.

The `i2cWrite` writes the given byte array to the device with the given address.

The `i2cWriteRead` first writes the given byte array to the device, then re-starts the communication in read mode and reads up to `num_bytes` from the device. Returns an array with the read bytes.


### 9. Network Functions

#### `sendData([string|array], [CRITICAL | DEFAULT | LOW_POWER] )`

Example:

```js
void sendReading() {
    // You can send a JSON object as string
    sendData(JSON.stringify({
        key: "value"
    }));
    // Or you can send a plain string
    sendData("hello world");
    // Or you can send an array of bytes
    sendData([0x10, 12, 0x4F]);
    // Or a mixed array of strings, bytes or nested arrays
    sendData([
        "one", [0x10, 0x20, 0x30],
        "two", [0x40, 0x50, "x"]
    ]);
}
```

These functions provide a handy abstraction to the data uplink of the device.

The `sendData` function will schedule a transmission of a raw string using either of the available uplink modules. The optional second argument controls the transmission strategy to use:

* `CRITICAL` denotes that the message contains critical information and must be sent as quickly as possible. Critical messages never expire and all the available uplinks will be considered. So be cautious when using this argument in low-power environments.

* `LOW_POWER` denotes that the message should be sent using as little energy as possible. Low power messages might have bigger transmission latency, but are guaranteed to use only the low-power uplinks. If a low-power message cannot be transmitted with any of the low-power uplinks it will be discarded.

* `DEFAULT` strategy (selected by default if missing) is a balance between critical and low-power strategies. All the uplinks will be considered, starting with the ones with the smallest possible power consumption and continuing with the more power-hungry until it's transmitted. If it cannot be transmitted, the message will be discarded.

#### `sampleAllSensors()`
#### `sampleAdd(sensor, { key: value })`
#### `samplesFlush()`

Example:

```js
function setup() {
    // When started, ask all sensors to commit their
    // findings to the SensorHub
    sampleAllSensors();
}

// SensorHub will call-out this function when the module should
// provide measurements.
onEvent("sensors.sample", function() {
    // Add a sample on the "battery" sensor with the given values
    sampleAdd("battery", {
        soc: getBatterySoC(),
        v: getBatteryVoltage()
    });

    // Let other modules collect sensor values and commit
    // the data after 100 milliseconds.
    setTimeout(function() {
        samplesFlush();
    }, 100);
});
```

The `addSample` function adds one or more measurement values for a given sensor to the system. You can call this function as many times as needed and it will always replace the previous values with the new ones.

**Important:** No data will be sent unless you call `samplesFlush`!

The `sampleAllSensors` function will ask all modules registered in the _SensorHub_ (including the javascript run-time) to take a sample and commit their findings to the hub.

The `samplesFlush` function summarizes the current values from all sensors in the _SensorHub_ and sends them via the uplink path.

### 10. Built-in Sensors

#### `getBatterySoC()`
#### `getBatteryVoltage()`
#### `getTemperature()`

These functions returns information from the built-in sensors available on the Sprout mainboard.

`getBatterySoC` returns the State of Charge (SoC) of the built-in LiPo battery. The returning value is an integer number between 0~100 (percent).

`getBatteryVoltage` returns the voltage of the built-in LiPo battery. The returning value is an integer number representing the battery voltage in millivolts.

`getTemperature` returns the ambient temperature of the mainboard in Celcius.


### 11. Time Functions

#### `millis()`
#### `micros()`

The `millis` and `micros` functions returns the time since the system boot in milliseconds or microseconds respectively.

### 12. Math Functions

#### `random()`

Returns a random 32-bit integer.

#### `abs(value)`

Returns the absolute value of the given number.

#### `sq(value)`
#### `sqrt(value)`

Calculates the square of a value and the square root of a value. 

#### `log(value)`

Calculates the natural logarithm of the given value.

#### `cos(value)`
#### `sin(value)`
#### `tan(value)`

Computes the trigonometric cosine, sine or tangent of the given angle in radians.

#### `max(a,b)`
#### `min(a,b)`

Returns the minimum or the maximum out of the given values.

#### `constrain(value, min, max)`

Constrains the value so it's always within the min-max range.

#### `map(value, fromLow, fromHigh, toLow, toHigh)`

Re-maps a number from one range to another. That is, a value of fromLow would get mapped to toLow, a value of fromHigh to toHigh, values in-between to values in-between, etc.

#### `round(value)`
#### `floor(value)`
#### `ceil(value)`

Rounds the given number to the closest integer.

The `floor` function rounds it always down while `ceil` rounds it always up.

### 13. SD Card Functions

#### `sdFileWrite(filename, contents)`
#### `sdFileAppend(filename, contents)`
#### `sdFileRead(filename, [offset, [length=256]])`
#### `sdFileSize(filename)`

These functions provide a high-level access to the SD card file-system.

You can use `sdFileWrite` or `sdFileAppend` to create and replace or append a chunk of data on a file in the SD card.

The `sdFileRead` reads a string from the file (at most 256 bytes). If you want to read more data you can use the `offset` property to start reading from another location in the file.

The `sdFileSize` returns the file size in bytes.

### 14. System Functions

#### `getRunlevel()`

Example:

```js
function setup() {
    // Check if we are running on internal battery
    if (getRunlevel() == 2) {
        print("Running on battery");
    } else {
        print("Running on power supply");
    }
}
```

Returns the current system run-level. This can be one of:

<table>
    <thead>
            <tr>   
                <th>Level</th>
                <th>Alias</th>
                <th>Description</th>
            </tr>
    </thead>
    <tbody>
        <tr>
            <th>0x00</th>
            <th><code>RUNLEVEL_BOOT</code></th>
            <td>Early boot sequence.</td>
        </tr>
        <tr>
            <th>0x01</th>
            <th><code>RUNLEVEL_EXT_POWER</code></th>
            <td>The device is externally powered.</td>
        </tr>
        <tr>
            <th>0x02</th>
            <th><code>RUNLEVEL_BAT_POWER</code></th>
            <td>The device is powered by the internal battery.</td>
        </tr>
        <tr>
            <th>0xFE</th>
            <th><code>RUNLEVEL_RESTART</code></th>
            <td>Restart system.</td>
        </tr>
        <tr>
            <th>0xFF</th>
            <th><code>RUNLEVEL_SHUTDOWN</code></th>
            <td>Shut down system (eg. deep sleep)</td>
        </tr>
    </tbody>
</table>

#### `setRunlevel(level)`

Example:

```js
function restart() {
    // Switch system to restart runlevel
    setRunlevel(0xFE);
}
```

This function changes the system runlevel to the given number. This function is intended to be used in cases where you have implemented custom run-levels that you want to use.


## Events

### 1. SensorHub Events

```js
onEvent("sensors.sample", function() {
    //
})
onEvent("sensors.flush", function() {
    //
})
```

#### `sensors.sample`

Fired when the _SensorHub_ module is requesting all register modules to provide a sample. Each module should call `sampleAdd` to send one or more measurements as a response to this event.

#### `sensors.flush`

Fired when the _SensorHub_ has finished flushing the data to the uplink modules.


### 2. Uplink Events

```js
onEvent("uplink.error", function() {
    // 
})
onEvent("uplink.done", function() {
    //
})
onEvent("uplink.data", function(data) {
    //
})
```

#### `uplink.error`

Fired when the _Uplink_ module has encountered an error while uploading the data.

#### `uplink.done`

Fired when the _Uplink_ module completed the transmission.

#### `uplink.data`

Fired when the server has responded with some downlink data. The `data` argument is a binary string with the incoming data.


### 3. UART Events

```js
onEvent("uart0.data", function(data) {
    //
})
onEvent("uart1.data", function(data) {
    //
})
```

#### `uart0.data`
#### `uart1.data`

Fired when there is an incoming data chunk on either of the UART0 or UART1 interfaces.

Note that UART1 is available only when a respective peripheral is installed on the device.

### 4. System Events

```js
onEvent("runlevel.changing", function(toLevel, fromLevel) {
    //
})
onEvent("runlevel.reached", function(toLevel) {
    //
})
```

#### `runlevel.changing`
#### `runlevel.reached`

The `runlevel.*` events are dispatched when the kernel is switching run-levels. Refer to [`getRunlevel()`](#getrunlevel) function above for more details on run-levels.

The `runlevel.changing` is dispatched when the system is about to switch run-levels. This can occur for example when the external power supply is disconnected or re-supplied.
