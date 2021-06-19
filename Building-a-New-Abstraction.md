<!-- vscode-markdown-toc -->
  1. [Introduction](#Introduction)
  2. [Analog Service](#AnalogService)
  3. [Digital Service](#DigitalService)
  4. [PWM Service](#PWMService)
  5. [TimerService](#TimerService)

#  1. <a name='Introduction'></a>Introduction
This page will explain the functions needed to be implemented in order to create a new abstractions that follows the EmbeddedIOServices interface.

#  2. <a name='AnalogService'></a>Analog Service
Similar Information can be found in the [Analog Function Descriptions](https://github.com/FL0WL0W/EmbeddedIOServices/wiki/AnalogService#FDesc)

### void InitPin(uint16_t pin)
Anything needed to initialize a pin as an analog input should be called here. This includes GPIO setup, ADC setup, Clock setup, etc.

### float ReadPin(uint16_t pin)
This should return the voltage level of the input pin. This reading should be fairly close to when requested. If there is an error with the reading, an error value of -1000000 should be returned.

#  3. <a name='DigitalService'></a>Digital Service
Similar Information can be found in the [Digital Function Descriptions](https://github.com/FL0WL0W/EmbeddedIOServices/wiki/DigitalService#FDesc)

### void InitPin(uint16_t pin, PinDirection direction)
Anything needed to initialize a pin as a digital input or output should be called here. This includes GPIO setup, Clock setup, etc.

### bool ReadPin(uint16_t pin)
This should return the digital value for the pin. This reading should be fairly close to when requested. return true for High and false for Low.

### void WritePin(uint16_t pin, bool value)
This should write a value to the pin of High for true and Low for false.

### void AttachInterrupt(uint16_t pin, std::function<void()> callBack)
This should attach an interrupt to any changing event on the pin. Calling this function with a new callBack will overwrite any existing callBack.

### void DetachInterrupt(uint16_t pin)
This should detach any callBack interrupt from the pin.

#  4. <a name='PwmService'></a>PWM Service
Similar Information can be found in the [PWM Function Descriptions](https://github.com/FL0WL0W/EmbeddedIOServices/wiki/PwmService#FDesc)

### void InitPin(uint16_t pin, PinDirection direction, uint16_t minFreqeuncy)
Anything needed to initialize a pin as a PWM input or output should be called here. This includes GPIO setup, Clock setup, etc. minFrequency is the minimum frequency expected to either be output, or read in. That is used to setup the timer appropriately.

### PwmValue ReadPin(uint16_t pin)
This should return the period and the pulse width for the pin.

### void WritePin(uint16_t pin, PwmValue value)
This should write the period and pulse width to be output on the pin.

#  5. <a name='TimerService'></a>Timer Service
Information can be found in the [Timer Function Descriptions](https://github.com/FL0WL0W/EmbeddedIOServices/wiki/TimerService#FDesc) on how the Timer Service is used. However, the below functions are the only functions that need to be implemented in the abstraction.

### uint32_t GetTick()
Returns the current tick of the timer. All timers are treated as 32 bit timers. ...

### uint32_t GetTicksPerSecond()
This should return the speed of the timer in number of ticks per second.
