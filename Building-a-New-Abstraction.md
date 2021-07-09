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
Information can be found in the [Timer Function Descriptions](https://github.com/FL0WL0W/EmbeddedIOServices/wiki/TimerService#FDesc) on how the Timer Service is used. However, the below functions are the only functions that need to be implemented in the abstraction. Note that the task scheduling is implemented by the interface. The underlying abstraction only needs to implement a single CallBack to ReturnCallBack, and does not need to implement the task scheduling. \

### uint32_t GetTick()
Returns the current tick of the timer. All timers are treated as 32 bit timers. See ScheduleCallBack function for how to implement lower resolution timers.

### uint32_t GetTicksPerSecond()
This should return the speed of the timer in number of ticks per second.

### void ScheduleCallBack(uint32_t tick)
This should call the protected function ReturnCallBack() at the input tick. If the input tick is before the current tick, ReturnCallBack imediately.\
\
All timers are treated as 32 bit timers. If the timer is less than 32 bits, there are a few solutions to increase the timers resolution.
- If there is a counter with a higher resolution, the lower resolution timer interrupt can be used to interrupt close before the execution time. The higher resolution counter can be used in a while loop to wait for the exact execution time. See pseudo code below.
```c++
TIM //coarse timer 10uS per tick (100khz)
DCNT //fine timer 0.1uS per tick (10Mhz)
uint32_t _callTick;
void ScheduleCallBack(uint32_t tick)
{
    if(tick < DCNT)
        ReturnCallBack(); // if tick has already passed, then return
    _callTick = tick;
    int32_t coarseTicks = (tick - GetTick()) / 100; //calculate number of coarseTicks away from execution time
    TIM->CCR = TIM->CNT + coarseTicks;
}
void TIM_CC_IRQHandler()
{
    // if this is for a future interrupt, return;
    if(DCNT - _callTick < 0x8000000 && DCNT - _callTick > 0x7FFF * 100)
        return;
    // wait until execute time
    while(DCNT < _callTick) ;
    _callTick = 0;
    ReturnCallBack();
}
```
- Increment upper bits on timer overflow interrupt.
- use the timer count for the Most Significant Bits (MSB) and set zeros for the Least Significant Bits (LSB)
