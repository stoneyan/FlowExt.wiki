Due to asynchronous programming, a series of code that used to implement one single task is split into separate pieces. And it causes the whole program to be heavily fragmented which make the code hard to write, read and maintain. By introducing a few new statements, Flow Language Extension(FLE) makes developers to be able to encapsulate all code that relate to one task into one function. The task is done when the function returns. By doing this, functions can be easily built up to achieve more complicate tasks. The time and cost to finish a project is greatly reduced.

This project is the pre-compiler that converts the code written in FLE into standard C++ files.

[1 Logic Flow](https://github.com/stoneyan/FlowExt/wiki/1-Logic-Flow)

[1.1 Function return means job gets done](https://github.com/stoneyan/FlowExt/wiki/1.1-Function-return-means-job-gets-done)

[1.2 Case 1](https://github.com/stoneyan/FlowExt/wiki/1.2--Case-1)

[1.3 Case 2](https://github.com/stoneyan/FlowExt/wiki/1.3--Case-2)

[1.4 Logic flow](https://github.com/stoneyan/FlowExt/wiki/1.4--Logic-flow)

[1.5 Logic flow vs Threads/Coroutines](https://github.com/stoneyan/FlowExt/wiki/1.5--Logic-flow-vs-Threads-Coroutines)

[2 Logic Flow Statements](https://github.com/stoneyan/FlowExt/wiki/2-Logic-Flow-Statements)

[2.1 Flow Language Extension](https://github.com/stoneyan/FlowExt/wiki/2.1--Flow-Language-Extension)

[2.2 FLOW_OBJECT, flow_init, flow_wait & flow_signal](https://github.com/stoneyan/FlowExt/wiki/2.2--FLOW_OBJECT,-flow_init,-flow_wait-&-flow_signal)

[2.3 flow_fork](https://github.com/stoneyan/FlowExt/wiki/2.3--flow_fork)

[2.4 flow_try/flow_catch](https://github.com/stoneyan/FlowExt/wiki/2.4--flow_try-flow_catch)

[2.5 flow_new/flow_delete](https://github.com/stoneyan/FlowExt/wiki/2.5--flow_new-flow_delete)

[2.6 Flow and flow root functions](https://github.com/stoneyan/FlowExt/wiki/2.6--Flow-and-flow-root-functions)

[2.7 CFlowObject](https://github.com/stoneyan/FlowExt/wiki/2.7-CFlowObject)

[2.8 time_wait and sample 1](https://github.com/stoneyan/FlowExt/wiki/2.8-time_wait-and-sample-1)

[2.9 Sample 2](https://github.com/stoneyan/FlowExt/wiki/2.9-Sample-2)

[2.10 Sample 3](https://github.com/stoneyan/FlowExt/wiki/2.10-Sample-3)


[3 Implementation](https://github.com/stoneyan/FlowExt/wiki/3--Implementation)

[3.1 FLE pre-compiler](https://github.com/stoneyan/FlowExt/wiki/3.1--FLE-pre-compiler)

[3.2 flow function transformation](https://github.com/stoneyan/FlowExt/wiki/3.2--flow-function-transformation)

[3.3 flow stack](https://github.com/stoneyan/FlowExt/wiki/3.3-flow-stack)

[3.4 flow_wait](https://github.com/stoneyan/FlowExt/wiki/3.4-flow_wait)

[3.5 flow expressions](https://github.com/stoneyan/FlowExt/wiki/3.5-flow-expressions)

[3.6 compound block](https://github.com/stoneyan/FlowExt/wiki/3.6-compound-block)

[3.7 if/else](https://github.com/stoneyan/FlowExt/wiki/3.7-if-else)

[3.8 while](https://github.com/stoneyan/FlowExt/wiki/3.8-while)

[3.9 do](https://github.com/stoneyan/FlowExt/wiki/3.9-do)

[3.10 for](https://github.com/stoneyan/FlowExt/wiki/3.10-for)

[3.11 switch](https://github.com/stoneyan/FlowExt/wiki/3.11-switch)

[3.12 flow_fork](https://github.com/stoneyan/FlowExt/wiki/3.12-flow_fork)

[3.13 what need to be done when a flow terminates](https://github.com/stoneyan/FlowExt/wiki/3.13-what-need-to-be-done-when a-flow-terminates)

[3.14 flow_new](https://github.com/stoneyan/FlowExt/wiki/3.14-flow_new)

[3.15 flow_try/flow_catch](https://github.com/stoneyan/FlowExt/wiki/3.15-flow_try-flow_catch)

[3.16 flow_root functions](https://github.com/stoneyan/FlowExt/wiki/3.16-flow_root-functions)

[3.17 flow_impl.h](https://github.com/stoneyan/FlowExt/wiki/3.17-flow_impl.h)

[3.18 flow_impl.cpp](https://github.com/stoneyan/FlowExt/wiki/3.18-flow_impl.cpp)


[4 Flow Extension Transformation for CPP](https://github.com/stoneyan/FlowExt/wiki/4-Flow-Extension-Transformation-for-CPP)

[4.1 constructor](https://github.com/stoneyan/FlowExt/wiki/4.1-constructor)

[4.2 destructor](https://github.com/stoneyan/FlowExt/wiki/4.2-destructor)

[4.3 flow class method](https://github.com/stoneyan/FlowExt/wiki/4.3-flow-class-method)


[5 Open Source Project](https://github.com/stoneyan/FlowExt/wiki/5-Open-Source-Project)
