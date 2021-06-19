<!-- vscode-markdown-toc -->
  1. [Introduction](#Introduction)
  2. [Public Function Descriptions](#FDesc)
  3. [Examples](#Examples) \
     &nbsp;&nbsp;[Change LED brightness with Analog Input](#BlinkLED)

#  1. <a name='Introduction'></a>Introduction
The AnalogService is a basic hardware abstraction to Read analog pins. All functions are passed down to the underlying abstraction.

#  2. <a name='FDesc'></a>Public Function Descriptions

### void InitPin(uint16_t pin)
Initializes a pin as an analog input.

### float ReadPin(uint16_t pin)
Returns the value of the pin normalized to the voltage level of the input.

#  3. <a name='Examples'></a>Examples
# <a name='BlinkLED'></a>Change LED brightness with Analog Input
### Declaration and CallBack Function
```
IAnalogService *_analogService;
IPwmService *_pwmService;
```
### Setup
```
 // Initialize LED pin
_pwmService->InitPin(45, PinDirection::Out, 100); //PC13 as Output 100 hz PWM pin
 // Initialize analog pin
_analogService->InitPin(0); //PA0 as Analog Input
```
### Loop
```
 // Read analog pin
float inputVoltage = _analogService->ReadPin(0);
 // Set PWM duty cycle to the input voltage
_pwmService->WritePin(45, { 0.01, 0.01 * ( inputVoltage / 3.3 ) });
```
