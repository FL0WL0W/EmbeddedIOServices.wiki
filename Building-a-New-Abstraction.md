<!-- vscode-markdown-toc -->
  1. [Introduction](#Introduction)
  2. [Analog Service](#AnalogService)
  3. [Digital Service](#DigitalService)

#  1. <a name='Introduction'></a>Introduction
This page will explain the functions needed to be implemented in order to create a new abstractions that follows the EmbeddedIOServices interface.

#  2. <a name='AnalogService'></a>Analog Service

### void InitPin(uint16_t pin)
Anything needed to initialize a pin as an analog input should be called here. This includes GPIO setup, ADC setup, Clock setup, etc.

### float ReadPin(uint16_t pin)
This should return the voltage level of the input pin. This reading should be fairly close to when requested. If there is an error with the reading, an error value of -1000000 should be returned.

#  3. <a name='DigitalService'></a>Digital Service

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