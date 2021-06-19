The TimerService is a task scheduler that allows for multiple callbacks to be scheduled on a single timer compare register.

# Public Function Descriptions

## General Functions
### uint32_t GetTick()
Returns the current tick of the timer. All timers are treated as 32 bit timers. See the Building an Abstraction page for how to achieve this with lower resolution timers.

### uint32_t GetTicksPerSecond()
Returns the speed of the timer in terms of the number of ticks per second.

### uint32_t GetElapsedTick(uint32_t lastTick)
This will return the elapsed number of ticks between now and the lastTick.

### float GetElapsedTime(uint32_t lastTick)
This will return the elapsed time between now and the lastTick. This is returned in seconds.

## Scheduling Functions
### void ScheduleCallBack(std::function<void()> callBack, uint32_t tick)
This schedules a callBack to be executed at the input tick. This is for scheduling an infrequent callBack. This will not update a previously scheduled callBack. The callBack is not able to be unscheduled.

### void ScheduleTask(Task *task, uint32_t tick)
This schedules a task to be executed at the input tick. This is for scheduling more frequent tasks. This will also update the task execute tick if the task is already scheduled.

### void UnScheduleTask(Task *task)
This unschedules a task that was previously scheduled.

# Examples
Below is an example to blink an LED
### Declaration and CallBack Function
<code>
    ITimerService *_timerService;
    IDigitalService *_digitalService;
    bool val = false;
    void toggleLED()
    {
        //set LED pin to val
        _digitalService->WritePin(45, val); //PC13
        //toggle val
        val = !val;
    }
    Task toggleLEDTask = Task(&toggleLED);
</code>
### Setup
`
    //Initialize LED pin
    _digitalService->InitPin(45, PinDirection::Out); //PC13 as Output
    //Setup first execution of task to be now + 1 second
    _timerService->ScheduleTask(&toggleLEDTask, _timerService->GetTick() + _timerService->GetTicksPerSecond());
`
### Loop
`
    //if the task has been executed and is no longer scheduled, rescheduled the task for 1 second after the previous scheduled time.
    if(!toggleLEDTask.Scheduled)
        _timerService->ScheduleTask(&toggleLEDTask, toggleLEDTask.Tick + _timerService->GetTicksPerSecond());
`
