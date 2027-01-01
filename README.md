# Xojo-Si470x-FM-Receiver-Raspberry-Pi
Programming an FM Receiver using Xojo 2026 r4 with a Si470x Electronics Module. This uses I2C communication protocol and uses the headset wires an an antenna. 

This also uses the lgpio library and Eugene's lgpio wrapper. The lgpio wrapper is free and the latest version can be downloaded at: 
[Github lgpio free library](https://github.com/eugenedakin/lgpio-GPIO)

Below is a screen grab of the running program listening to a local radio station near the Calgary, Alberta, Canada area. 

![](https://github.com/eugenedakin/Xojo-Si470x-FM-Receiver-Raspberry-Pi/blob/main/ScreenGrab.png)

Here is a picture of the breadboard diagram. 

![](https://github.com/eugenedakin/Xojo-Si470x-FM-Receiver-Raspberry-Pi/blob/main/Si470x_Breadboard_Rev1.png)

The lgpio library can be installed Raspberry Pi OS (24 Dec 2026) and instructions are available at https://github.com/joan2937/lg (updated 2024)

Install instructions are:

1. install Raspberry Pi OS (64-bit)
2. Open a terminal and type the following commands:
3. sudo apt install swig python3-dev
4. sudo apt install python3-setuptools
5. sudo apt install libunwind8
6. wget https://github.com/joan2937/lg/archive/master.zip
7. unzip master.zip
8. cd lg-master
9. make
10. sudo make install
11. Place a small resistor and LED on GPIO pin #26
12. create a Blink example program and copy the program and libraries to the RaspberryPi Desktop (make a 64-bit version)
13. give the executable permission to run with something like: 'sudo chmod +x Blink'
14. run the program with something like: 'sudo ./Blink'
