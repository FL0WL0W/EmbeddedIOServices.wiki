<!-- vscode-markdown-toc -->
  1. [Introduction](#Introduction)
  2. [Function Descriptions](#FDesc) \
  3. [Examples](#Examples) \
     &nbsp;&nbsp;[Blink LED](#BlinkLED)

#  1. <a name='Introduction'></a>Introduction
The CommunicationService is a basic abstraction that can be used to represent UART, USB CDC, CAN, etc.

#  2. <a name='FDesc'></a>Function Descriptions
### void Send(std::function<size_t(void *data, size_t length)> *callBack)
This sends data on the communication bus.

### void RegisterReceiveCallBack(std::function<size_t(void *data, size_t length)> *callBack)
This registers a callBack to be executed when the communication service receives data through the Receive function.

### void UnRegisterReceiveCallBack(std::function<size_t(void *data, size_t length)> *callBack)
This unregisters a callBack from being executed when the communication service receives data through the Receive function.

#  3. <a name='Examples'></a>Examples
