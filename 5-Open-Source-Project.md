I created a project called FlowExt at github.com. fec/ sub directory stores source code that pre-compiles FLE code into standard C++ code. Run 
    ./make.sh to compile it. Output file is "flowext". 

Then copy "flowext" into samples/ sub folder. There are flow_helper.fe.cpp and three other .fe.cpp files which are exactly the same as the 3 samples showing in chapter 2.7, 2.8 and 2.9. For each .fe.cpp file. Run fec.sh to convert fe.cpp into standard cpp file:

    ./fec.sh xxx

which convert xxx.fe.cpp into xxx.cpp.

Then, for each sample file, you can compile and link and run using following command:

    g++ -o test timer_test.cpp flow_helper.cpp flow_impl.cpp socklib.cpp
    ./test

Although the conversion logic is simple and direct, C++ language analyzing is a huge effort. So the pre-compiler flowext is kind of shaky because it is written from scratch. But it can successfully convert the provided sample files on ubuntu 14.04 with gcc 4.6.3 and Microsoft Visual Studio 2010 on Windows 8.
