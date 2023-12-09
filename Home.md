# Laser Lidar Turret
**Team Members: Hyeonjae Park, John Bowzard**

ECE 4180 Fall 2023

# Table of Contents
  * [Description](#description)
  * [Features](#features)
  * [Hardware Used](#hardware-used)
  * [Hardware Pinouts](#hardware-pinouts)
  * [Schematic](#schematic)
  * [Libraries](#libraries)
  * [Code walkthrough](#code-walkthrough)
  * [Controls](#controls)
  * [Videos](#Videos)
  * [Photo Gallery](#photo-gallery)
  * [Future Work](#future-work)

# Description
The Laser Lidar Turret is designed to act as a Bluetooth controllable motion detection system. By connecting to the Adafruit Bluetooth module mobile app, the end user can manipulate the horizontal and vertical sensor position to the desired field of view. The chassis is equipped with a high definition laser pointer indicating the current direction that the Lidar is pointed and hence where the motion will be detected as well as an RGB LED representing the current state of the robot. When the culprit is caught, an audio exclaiming "FREEZE!" plays and the systems resets.

![](https://i.imgur.com/CDPoVTb.jpg)  
Full Assembly

![](https://i.imgur.com/Tx86mmh.png)  
The overall block diagram for the Laser Lidar Turret; each hardware component is exemplified as separate subsystem with the respective Mbed interfacing method written on the connection. These will be looked at in further detail in later sections!

# Features
  * Bluetooth X-Y bidirectional control
  * Dual-servo implementation
  * RGB LED state representation (Red = repositioning sensor, Yellow = calibration, Green = Ready)
  * LCD warning message display
  * Lidar motion sensing with laser confirmation
  * Personalized audio message when "intruder" detected

# Hardware Used
  * [Mbed LPC1768 x1](https://os.mbed.com/platforms/mbed-LPC1768/)
  * [uLCD-144-G2 128 by 128 Smart Color LCD x1](https://os.mbed.com/users/4180_1/notebook/ulcd-144-g2-128-by-128-color-lcd/)
  * [RGB LED x1](https://os.mbed.com/users/4180_1/notebook/rgb-leds/)
  * [VL42L0X LIDAR TOF sensor x1](https://www.adafruit.com/product/3317)
  * [Class D audio amplifier x1](https://os.mbed.com/users/4180_1/notebook/tpa2005d1-class-d-audio-amp/)
  * [Sparkfun 8 ohm .1W speaker x1](https://os.mbed.com/users/4180_1/notebook/using-a-speaker-for-audio-output/)
  * [Adafruit Bluetooth LE UART Friend x1](https://os.mbed.com/users/4180_1/notebook/adafruit-bluefruit-le-uart-friend---bluetooth-low-/)
  * [SD card file system x1](https://os.mbed.com/cookbook/SD-Card-File-System)
  * [RC Servo x2](https://os.mbed.com/users/4180_1/notebook/an-introduction-to-servos/)
  * [Commercial Laser](https://www.amazon.com/Tactical-Flashlight-rechargeableUSB-Adjustable-Teaching/dp/B0B7D4K7HV/ref=sr_1_5?crid=2BMFAQFGVXDAY&keywords=laser&qid=1700187578&sprefix=laser%2Caps%2C110&sr=8-5)


# Hardware Pinouts

### uLCD-144-G2: 

Will be used to display desired graphic: 

![](https://i.imgur.com/h6hSW1C.png)

![](https://i.imgur.com/kKwHjHE.png)

Make sure to connect the 5V pin to the Mbed's VU and not an external 5V power source!


### RGB LED

This will be used to represent the current state of the turret:

![](https://i.imgur.com/PhyJt79.jpg)

![](https://i.imgur.com/AqRUDuY.png)

![](https://i.imgur.com/HzXZGv4.png)

One note here is to ensure you chain the correct resistors in series with each LED pin to prevent frying the bulb! They don't have to be exactly the same value as those mentioned above; 300 ohm resistors were used in our implementation.


### VL42L0X LIDAR TOF sensor

Main component of the design. Mounted on the laser and towards front of chassis.

![](https://i.imgur.com/Xbr6lOD.jpg)

![](https://i.imgur.com/bIVjaLj.png)


### Speaker & Class D Audio Amp

Responsible for improving sound level to say "FREEZE":

![](https://i.imgur.com/IrHqjHC.jpg)

![](https://i.imgur.com/1zj9TFn.jpg)

![](https://i.imgur.com/0thBrxY.png)


### RC Servo

Control left, right, up, and down movement!

![](https://os.mbed.com/media/uploads/4180_1/htservo.jpg)

![](https://i.imgur.com/4RIRzzK.png)

Servo 1 is currently controlling the horizontal movement and servo 2 the vertical. This can be changed by manipulating the pin parameter in the object declaration. We also used two 5V external power supplies because one didn't have enough current to run both.

### SD Card Reader

Processes .wav file from SD card.

![](https://os.mbed.com/media/uploads/simon/usd-breakout_i_ma.jpg)

![](https://i.imgur.com/WjOUPNk.png)


### Adafruit Bluetooth Module

Responsible for Bluetooth connection and app data transfer.

![](https://i.imgur.com/uF5kSUL.jpg)

![](https://i.imgur.com/luwkQrs.png)


# Schematic

![](https://i.imgur.com/pzon5U3.png)

The above schematic summarizes all pin connections to I/O and serial devices aforementioned. Each servo is driven by its own motor and the Mbed acts as the centralized controller.

# Libraries
  * [Mbed](http://mbed.org/users/mbed_official/code/mbed/builds/031413cf7a89)
  * [uLCD-144-G2](http://os.mbed.com/users/4180_1/code/4DGL-uLCD-SE/)
  * [RTOS](http://developer.mbed.org/users/mbed_official/code/mbed-rtos/)
  * [VL53L0X LIDAR TOF sensor](https://developer.mbed.org/teams/ST/code/X_NUCLEO_53L0A1/)
  * [SD File System](https://developer.mbed.org/users/4180_1/code/SDFileSystem_OldbutworkswithRTOS/)
  * [Wave Player](https://os.mbed.com/users/sravet/code/wave_player/)
  * [RC Servo](https://os.mbed.com/users/simon/code/Servo/)

# Code Walkthrough

In this section, step by step instructions will be given to help understand the concepts behind the code and ideally address any logistical obstacles.

### Step 1: Import libraries

When dealing with RTOS on the Mbed, you have to be careful with library versions. Make sure to **use th Mbed 2.0 RTOS libraries linked above and NOT the more recent 5.0 versions**. Otherwise, continue including all dependencies listed in the previous section. For newer users to the Mbed online compiler: **File->"Add Mbed Library to Active Project"->Paste the link->select default branch!** Once you finish, your header files should be as such:

    #include "mbed.h"
    #include "rtos.h"  
    #include "SDFileSystem.h"  
    #include "wave_player.h"  
    #include "uLCD_4DGL.h"  
    #include "XNucleo53L0A1.h"  

### Step 2: RGB LED Class

The majority of this code was introduced in previous labs. However, at the start of project conception, there were concerns about the number of available PWMOut Mbed pins; therefore we decided to replace them with DigitalOut signals since no color fluctuation was required for the state change.

    class RGBLed
    {
    public:
        RGBLed(PinName redpin, PinName greenpin, PinName bluepin);
        void write(float red,float green, float blue);
    private:
        DigitalOut _redpin;
        DigitalOut _greenpin;
        DigitalOut _bluepin;
    };
    
    RGBLed::RGBLed (PinName redpin, PinName greenpin, PinName bluepin)
        : _redpin(redpin), _greenpin(greenpin), _bluepin(bluepin)
    {
    }
    
    void RGBLed::write(float red,float green, float blue)
    {
        _redpin = red;
        _greenpin = green;
        _bluepin = blue;
    }


### Step 3: Object & Variable Declaration

The hardware components, pinouts, and schematic have been visualized above, so you should have a good idea about what is used in the project. If not make sure to take another look! Using the header file constructors and Mbed pin names, you can match the arguments to the required parameter. We will also need global variables that identify when the servo is being moved, when motion is detected, which Bluetooth button is being pressed, and the current servo position. When written, it should look like:

    //Object Initialization

    //I2C sensor pins
    #define VL53L0_I2C_SDA   p28
    #define VL53L0_I2C_SCL   p27

    static XNucleo53L0A1 *board=NULL;

    SDFileSystem sd(p5, p6, p7, p8, "sd");
    AnalogOut DACout(p18);
    wave_player waver(&DACout);
    RGBLed rgb(p20,p19,p17);
    Servo horizontal(p23);
    Servo vertical(p21);
    uLCD_4DGL uLCD(p9,p10,p30);
    Serial bluemod(p13,p14);
    Serial pc(USBTX,USBRX);
    DigitalOut shdn(p22);

    // Global Variables

    // flag indicating current movement state (moving = false, stopped = true)
    volatile bool valid = true;
    // boolean to detect motion
    volatile bool detected = false;
    // horizontal servo value
    volatile float x = 0.0;
    // vertical servo value
    volatile float y = 0.0;
    // left button pressed
    volatile bool left = false;
    // right button pressed
    volatile bool right = false;
    // up button pressed
    volatile bool up = false;
    // down button pressed
    volatile bool down = false;

### Step 4: Audio Thread

When the Lidar sensor detects motion, the code should read a .wav file from the SD card and output the sound through the speaker. For this project we recorded a custom audio and downloaded it onto the SD card, but any open source file would work. **Make sure to down-sample your file to 8kHz through Audacity or else it will not produce the sound you are looking for!**

    void audio_thread(void const *args)
    {
        while(1)
        {
            
            if (detected)
            {
                FILE *wave_file;
                printf("\r\n\nHello, wave world!\n\r");
                Thread::wait(1000);
                wave_file=fopen("/sd/mydir/Freeze.wav","r");
                if(wave_file==NULL) printf("file open error!\n\n\r");
                waver.play(wave_file);
                fclose(wave_file);
                Thread::wait(1000);
            }

        }
    }

### Step 5: Movement Threads

Two servos controlled by the Bluetooth touchpad will manipulate the direction the Lidar sensor is pointed. Therefore, we will need four movement threads (one for each direction) that increment or decrement the respective X-Y value. From step 3 we have our volatile float x,y so in the threads we have to implement the change and set the new value (assuming all global flags are satisfied). The step size can be changed to improve the fluidity of the movement; if the step size is too large and corresponding wait is not long enough wires could be yanked out of position!

    void move_right(void const*args)
    {
        while(1)
        {
            if (!valid && x < 1.0 && right)
            {
                x += .05;
                horizontal = x;
                Thread::wait(200);
            }
        }
    }


    void move_left(void const*args)
    {
        while (1)
        {
            if (!valid && x > 0.0 && left)
            {
                x -= .05;
                horizontal = x;
                Thread::wait(200);
            }
        }
    }

    void move_up(void const*args)
    {
        while (1)
        {
            if (!valid && y > 0.0 && up)
            {
                y -= .05;
                vertical = y;
                Thread::wait(200);
            }
        }
    }

    void move_down(void const*args)
    {
        while (1)
        {
            if (!valid && y < 1.0 && down)
            {
                y += .05;
                vertical = y;
                Thread::wait(200);
            }
        }
    }

### Step 6: Bluetooth Thread

One of the most involved threads, yet most rewarding when functional! Much like in lab 3, this thread reads the serial port for incoming button pressed data and acts accordingly. Once you are able to register which arrow is pressed, the state variables (button pressed, valid flag, RGB value) can be updated. It is easiest to use a switch-case clause to represent each button number. The Thread::wait(x) function can be manipulated to provide desired timing ranges.

    void Bluetooth_thread(void const *args)
    {
        char bnum = 0;
        char bhit = 0;
        while(1) {
            if (bluemod.readable())
            {
                pc.printf("GOT HERE \n");
                if (bluemod.getc()=='!') {
                    pc.printf("EXCLAIM \n");
                    if (bluemod.getc()=='B') { 
                        pc.printf("BUTTON \n");
                        bnum = bluemod.getc();
                        bhit = bluemod.getc();
                        pc.printf("NUMBER = %c \n", bnum);
                        if (bluemod.getc()==char(~('!' + 'B' + bnum + bhit))) { //checksum OK?
                            switch(bnum)
                            {
                                case '5':
                                    // UP ARROW
                                    if (bhit == '1')
                                    {
                                        valid = false;
                                        up = true;
                                        rgb.write(1.0, 0.0, 0.0);  // Red movement state
                                        Thread::wait(50);
                                    } 
                                    else
                                    {
                                        up = false;
                                        rgb.write(1.0, 1.0, 0.0); // Yellow transition state
                                        Thread::wait(2000);
                                        rgb.write(0.0, 1.0, 0.0);  // Green ready state
                                        valid = true;
                                    }
                                    break;
                                
                                case '6':
                                    // DOWN ARROW
                                    if (bhit == '1')
                                    {
                                        valid = false;
                                        down = true;
                                        rgb.write(1.0, 0.0, 0.0);
                                        Thread::wait(50);
                                    } 
                                    else
                                    {
                                        down = false;
                                        rgb.write(1.0, 1.0, 0.0);
                                        Thread::wait(2000);
                                        rgb.write(0.0, 1.0, 0.0);
                                        valid = true; 
                                    }
                                    break;
                                case '7':
                                    // LEFT ARROW
                                    if (bhit == '1')
                                    {
                                        valid = false;
                                        left = true;
                                        rgb.write(1.0, 0.0, 0.0);
                                        Thread::wait(50);
                                    } 
                                    else
                                    {
                                        left = false;
                                        rgb.write(1.0, 1.0, 0.0);
                                        Thread::wait(2000);
                                        rgb.write(0.0, 1.0, 0.0);
                                        valid = true;
                                    }
                                    break;
                                case '8':
                                    // RIGHT ARROW
                                    if (bhit == '1')
                                    {
                                        valid = false;
                                        right = true;
                                        rgb.write(1.0, 0.0, 0.0);
                                        Thread::wait(50);
                                    } 
                                    else
                                    {
                                        right = false;
                                        rgb.write(1.0, 1.0, 0.0);
                                        Thread::wait(2000);
                                        rgb.write(0.0, 1.0, 0.0);
                                        valid = true;
                                    }
                                    break;
                                default:
                                    break;
                            }
                            
                            Thread::wait(100);
                        }
                    }
                }
            }
        }
    }

### Step 7: Thread Spawn & uLCD Write

Now we are in the main thread! To activate the threads created in the previous steps we need to spawn them and have them sit in their while loops. Additionally, any design you wish to have displayed on the LCD screen throughout the demo should be coded; in our case a warning message and frowny face was chosen.

    Thread thread6(move_up);
    Thread thread7(move_down);
    Thread thread1(move_left);
    Thread thread2(move_right);
    Thread thread3(audio_thread);
    Thread thread4(Bluetooth_thread);

    // Write constant LCD display
    uLCD.cls();
    uLCD.locate(0, 0);
    uLCD.text_height(2);
    uLCD.text_width(2);
    uLCD.printf("DONT MOVE WE WILL CATCH YOU");
    uLCD.filled_circle(84, 72, 10,  0xfff0);
    uLCD.filled_circle(40, 72, 10,  0xfff0);
    uLCD.filled_circle(84, 72, 4,  0x00ff);
    uLCD.filled_circle(40, 72, 4,  0x00ff);
    uLCD.filled_rectangle(15, 96, 113, 110, 0x0ff0);
    uLCD.filled_rectangle(15, 110, 23, 125, 0x0ff0);
    uLCD.filled_rectangle(105, 110, 113, 125, 0x0ff0);

### Step 8: Lidar Thread

Within main underneath the thread spawn and initial LCD drawing, the lidar sensor thread is spinning. After initializing the board, you must get two distance values, one at time 1 and one at time 2. The difference in these values will verify whether or not there was movement. By setting a millimeter threshold (distance function return scale) you can define how sensitive your sensor is; in this project 50mm was determined. It is important to note that the Lidar sensor we used (the one in the kit) has a maximum reading of 1000mm so in many cases you will need a flat surface within that range to test. As seen in our demo below, we got a slab of cardboard to place in front of the assembly.

    // Initialize LIDAR board and associated variables
    int status;
    int move;
    uint32_t distance;
    int first = 0;
    DevI2C *device_i2c = new DevI2C(VL53L0_I2C_SDA, VL53L0_I2C_SCL);
    /* creates the 53L0A1 expansion board singleton obj */
    board = XNucleo53L0A1::instance(device_i2c, A2, D8, D2);
    shdn = 0; //must reset sensor for an mbed reset to work
    wait(0.1);
    shdn = 1;
    wait(0.1);
    /* init the 53L0A1 board with default values */
    status = board->init_board();
    while (status) {
        pc.printf("Failed to init board! \r\n");
        status = board->init_board();
    }
    while (1) {
        if (valid)
        {
            status = board->sensor_centre->get_distance(&distance);
            if (status == VL53L0X_ERROR_NONE) {
                pc.printf("D=%ld mm\r\n", distance);
                first = distance;
            }
            Thread::wait(50);
            move = board->sensor_centre->get_distance(&distance);
            if (move == VL53L0X_ERROR_NONE) {
                pc.printf("Sec=%ld mm\r\n", distance);
            }
            pc.printf("Num1=%ld mm\r\n", abs((int)(first) - (int)(distance)));
            if(abs((int)(first) - (int)(distance)) > 50)
            {
                detected = true;
                Thread::wait(4000);
                detected = false;
            }
            Thread::wait(100);
        }
    }

### Step 9: Combine

Now combine everything to yield a complete RTOS multi-threaded Lase Lidar Turret!


    #include "mbed.h"
    #include "rtos.h"
    #include "SDFileSystem.h"
    #include "wave_player.h"
    #include "uLCD_4DGL.h"
    #include "XNucleo53L0A1.h"
    #include "Servo.h"


    class RGBLed
    {
    public:
        RGBLed(PinName redpin, PinName greenpin, PinName bluepin);
        void write(float red,float green, float blue);
    private:
        DigitalOut _redpin;
        DigitalOut _greenpin;
        DigitalOut _bluepin;
    };

    RGBLed::RGBLed (PinName redpin, PinName greenpin, PinName bluepin)
        : _redpin(redpin), _greenpin(greenpin), _bluepin(bluepin)
    {
    }

    void RGBLed::write(float red,float green, float blue)
    {
        _redpin = red;
        _greenpin = green;
        _bluepin = blue;
    }

    //I2C sensor pins
    #define VL53L0_I2C_SDA   p28
    #define VL53L0_I2C_SCL   p27

    static XNucleo53L0A1 *board=NULL;

    SDFileSystem sd(p5, p6, p7, p8, "sd");
    AnalogOut DACout(p18);
    wave_player waver(&DACout);
    RGBLed rgb(p20,p19,p17);
    Servo horizontal(p23);
    Servo vertical(p21);
    uLCD_4DGL uLCD(p9,p10,p30);
    Serial bluemod(p13,p14);
    Serial pc(USBTX,USBRX);
    DigitalOut shdn(p22);
    DigitalOut myLED(LED1);
    // flag indicating current movement state (moving = false, stopped = true)
    volatile bool valid = true;
    // boolean to detect motion
    volatile bool detected = false;
    // horizontal servo value
    volatile float x = 0.0;
    // vertical servo value
    volatile float y = 0.0;
    // left button pressed
    volatile bool left = false;
    // right button pressed
    volatile bool right = false;
    // up button pressed
    volatile bool up = false;
    // down button pressed
    volatile bool down = false;

    void audio_thread(void const *args)
    {
        while(1)
        {
            
            if (detected)
            {
                FILE *wave_file;
                printf("\r\n\nHello, wave world!\n\r");
                Thread::wait(1000);
                wave_file=fopen("/sd/mydir/Freeze.wav","r");
                if(wave_file==NULL) printf("file open error!\n\n\r");
                waver.play(wave_file);
                fclose(wave_file);
                Thread::wait(1000);
            }

        }
    }

    void move_right(void const*args)
    {
        while(1)
        {
            if (!valid && x < 1.0 && right)
            {
                x += .05;
                horizontal = x;
                Thread::wait(200);
            }
        }
    }


    void move_left(void const*args)
    {
        while (1)
        {
            if (!valid && x > 0.0 && left)
            {
                x -= .05;
                horizontal = x;
                Thread::wait(200);
            }
        }
    }

    void move_up(void const*args)
    {
        while (1)
        {
            if (!valid && y > 0.0 && up)
            {
                y -= .05;
                vertical = y;
                Thread::wait(200);
            }
        }
    }

    void move_down(void const*args)
    {
        while (1)
        {
            if (!valid && y < 1.0 && down)
            {
                y += .05;
                vertical = y;
                Thread::wait(200);
            }
        }
    }

    void Bluetooth_thread(void const *args)
    {
        char bnum = 0;
        char bhit = 0;
        while(1) {
            if (bluemod.readable())
            {
                pc.printf("GOT HERE \n");
                if (bluemod.getc()=='!') {
                    pc.printf("EXCLAIM \n");
                    if (bluemod.getc()=='B') { 
                        pc.printf("BUTTON \n");
                        bnum = bluemod.getc();
                        bhit = bluemod.getc();
                        pc.printf("NUMBER = %c \n", bnum);
                        if (bluemod.getc()==char(~('!' + 'B' + bnum + bhit))) { //checksum OK?
                            switch(bnum)
                            {
                                case '5':
                                    // UP ARROW
                                    if (bhit == '1')
                                    {
                                        valid = false;
                                        up = true;
                                        rgb.write(1.0, 0.0, 0.0);  // Red movement state
                                        Thread::wait(50);
                                    } 
                                    else
                                    {
                                        up = false;
                                        rgb.write(1.0, 1.0, 0.0); // Yellow transition state
                                        Thread::wait(2000);
                                        rgb.write(0.0, 1.0, 0.0);  // Green ready state
                                        valid = true;
                                    }
                                    break;
                                
                                case '6':
                                    // DOWN ARROW
                                    if (bhit == '1')
                                    {
                                        valid = false;
                                        down = true;
                                        rgb.write(1.0, 0.0, 0.0);
                                        Thread::wait(50);
                                    } 
                                    else
                                    {
                                        down = false;
                                        rgb.write(1.0, 1.0, 0.0);
                                        Thread::wait(2000);
                                        rgb.write(0.0, 1.0, 0.0);
                                        valid = true; 
                                    }
                                    break;
                                case '7':
                                    // LEFT ARROW
                                    if (bhit == '1')
                                    {
                                        valid = false;
                                        left = true;
                                        rgb.write(1.0, 0.0, 0.0);
                                        Thread::wait(50);
                                    } 
                                    else
                                    {
                                        left = false;
                                        rgb.write(1.0, 1.0, 0.0);
                                        Thread::wait(2000);
                                        rgb.write(0.0, 1.0, 0.0);
                                        valid = true;
                                    }
                                    break;
                                case '8':
                                    // RIGHT ARROW
                                    if (bhit == '1')
                                    {
                                        valid = false;
                                        right = true;
                                        rgb.write(1.0, 0.0, 0.0);
                                        Thread::wait(50);
                                    } 
                                    else
                                    {
                                        right = false;
                                        rgb.write(1.0, 1.0, 0.0);
                                        Thread::wait(2000);
                                        rgb.write(0.0, 1.0, 0.0);
                                        valid = true;
                                    }
                                    break;
                                default:
                                    break;
                            }
                            
                            Thread::wait(100);
                        }
                    }
                }
            }
        }
    }

    int main()
    {
        Thread thread6(move_up);
        Thread thread7(move_down);
        Thread thread1(move_left);
        Thread thread2(move_right);
        Thread thread3(audio_thread);
        Thread thread4(Bluetooth_thread);

        // Write constant LCD display
        uLCD.cls();
        uLCD.locate(0, 0);
        uLCD.text_height(2);
        uLCD.text_width(2);
        uLCD.printf("DONT MOVE WE WILL CATCH YOU");
        uLCD.filled_circle(84, 72, 10,  0xfff0);
        uLCD.filled_circle(40, 72, 10,  0xfff0);
        uLCD.filled_circle(84, 72, 4,  0x00ff);
        uLCD.filled_circle(40, 72, 4,  0x00ff);
        uLCD.filled_rectangle(15, 96, 113, 110, 0x0ff0);
        uLCD.filled_rectangle(15, 110, 23, 125, 0x0ff0);
        uLCD.filled_rectangle(105, 110, 113, 125, 0x0ff0);

        // Initialize LIDAR board and associated variables
        int status;
        int move;
        uint32_t distance;
        int first = 0;
        DevI2C *device_i2c = new DevI2C(VL53L0_I2C_SDA, VL53L0_I2C_SCL);
        /* creates the 53L0A1 expansion board singleton obj */
        board = XNucleo53L0A1::instance(device_i2c, A2, D8, D2);
        shdn = 0; //must reset sensor for an mbed reset to work
        wait(0.1);
        shdn = 1;
        wait(0.1);
        /* init the 53L0A1 board with default values */
        status = board->init_board();
        while (status) {
            pc.printf("Failed to init board! \r\n");
            status = board->init_board();
        }
        while (1) {
            if (valid)
            {
                status = board->sensor_centre->get_distance(&distance);
                if (status == VL53L0X_ERROR_NONE) {
                    pc.printf("D=%ld mm\r\n", distance);
                    first = distance;
                }
                Thread::wait(50);
                move = board->sensor_centre->get_distance(&distance);
                if (move == VL53L0X_ERROR_NONE) {
                    pc.printf("Sec=%ld mm\r\n", distance);
                }
                pc.printf("Num1=%ld mm\r\n", abs((int)(first) - (int)(distance)));
                if(abs((int)(first) - (int)(distance)) > 50)
                {
                    detected = true;
                    Thread::wait(4000);
                    detected = false;
                }
                Thread::wait(100);
            }
        }
    }


# Controls

We have mentioned the Bluetooth control system a bunch, but in case you are not familiar, download the Bluefruit Connect app and ensure the Bluetooth module is powered and wired correctly. Upon entry you will see this page:

![](https://i.imgur.com/L580Ufv.jpg)

Choose your chip and you'll be guided to this page:

![](https://i.imgur.com/7EGovx5.jpg)

Click Controller->Control Pad and voila:

![](https://i.imgur.com/IjlZvDl.jpg)

The arrows control the direction the laser is pointed assuming you are looking the same direction that the laser is.

# Videos

Quick Demo: https://www.youtube.com/watch?v=Zwwxa-yJVOc&ab_channel=HyeonjaePark

Extended Cut: https://www.youtube.com/watch?v=pCe3_N6heQo&ab_channel=JohnBowzard

# Photo Gallery

![](https://i.imgur.com/LuhnpuR.jpg)

![](https://i.imgur.com/OO2Wlj9.jpg)

![](https://i.imgur.com/qeuObJE.jpg)

![](https://i.imgur.com/EncCdU8.jpg)

For mechanical mounting purposes, the vertical control servo was installed on top spinning a pulley connected to fishing line which anchored to the plane that the laser/lidar assembly was attached to. The central system was glued to the rotating axis and the bottom plate was stuck onto the horizontally spinning servo within the black box. The breadboards are mounted on the outside of the box to allow for portability and compact size.

# Future Work

  1. Connect the Pi with the Mbed in order to link an external webcam for utilizing OpenCV to track the motion of foreign object.
  2. Implementing a mechanism to remotely control the ON/OFF switch of the laser pointer.
  3. Utilize 3D printed components to improve turret's durability and stability.
  4. Invest in higher quality Lidar to increase reading accuracy at longer distances.
  5. Improve reliability of overall system (audio trigger, LCD updating)


## THANK YOU!! 
 


***
