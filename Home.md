LabBox is a PyQt based tool that is mainly used to play&learn and monitor any activity related to a microcontroller(thereafter MCU). The intention was to create a playground with lots of various widgets to interact with MCU.  

## Table of Contents
- [Start](#start)
- [Config generator](#config-generator)
- [Communication interface](#communication-interface)
  - [Plot](#plot)
  - [Playground](#playground)
- [MCU code](#mcu-code)

## Start  
Launch LabBox as explained in [README.md](link to the project) and you will see the main window:  

<img width="1100" height="668" alt="image" src="https://github.com/user-attachments/assets/fcd2df09-630c-4df2-a580-e9d5702cfb72" />  

Take a look on the right side of that window, so far only 'Serial' communication is implemented. To connect you need to specify the device path and baudrate. If you use *labbox_generator* tool, on launch it will write you the path to the file you have to use:  
``` shell
$ labbox_generator -b 115200 -f "1;2;3" -s "sin;tri;sqr"
[INFO] File for communication: /dev/pts/2
```  
If you connect a real FTDI chip then the device name under Linux distros will be something like '/dev/ttyUSBx', where 'x' is some number. But let us try to connect to Generator first to make sure that everything works as expected:  

![generator](https://github.com/user-attachments/assets/673f1ded-6084-4523-9218-36ce59cdb304)  

So far Generator doesn't support widgets activity and we're not sure we will implement it in the future since the main purpose of that tool is to test LabBox.  

## Config generator  
Next to "Connect" button you can notice the gear button, press it. You will get that window:  

<img width="372" height="498" alt="image" src="https://github.com/user-attachments/assets/2ad48532-60ff-4eab-96e4-c928dac0411f" />  

Every field is mandatory, let take a look on them in short:  
- *Number of signals* that MCU has to send and that will be drawn on the plot;
- *Signal names* that will appear in the plot's legend;
- *Min voltage* and *Max voltage* are values that will be used to set min and max boundaries of the plot. The plot is not scalable;
- *Update time* is the period that will be used to read values from MCU and update the plot.  

Click "Generate" button and in the field below you will get static code that you can copy-paste to your MCU code. That config array should be sent to LabBox once and only once and values can't be changed afterward within a session. More info you can find in the following section.  


## Communication interface
LabBox uses master/slave model, which means that LabBox process is the one who initiates and drops communication. Here is the flowchart of how communication could look like:  

![](uploads/a944992c7db9bd1e827ba3f89a3ec205/Untitled_Diagram_3_.png)  

Both sides exchange packets with a predefined size. All PC/LabBox commands are 4 bytes long, which is done on purpose, to let MCU read the packet at once. MCU commands have variable length due to the fact that the payload is sent separately from the command. All information is transmitted in little-endian format to avoid unnecessary conversion since most of the systems are little-endian. Despite that, we will use native/big-endian format to represent internal structure.  

<img width="381" height="202" alt="image" src="https://github.com/user-attachments/assets/b007115b-1b98-4e79-8458-ddb05105fe79" />  
<br>
<img width="381" height="156" alt="image" src="https://github.com/user-attachments/assets/efb7f08a-18d9-4a0a-9e79-4e442933550b" />  

As seen from the flowchart Labbox initiates communication by sending PC_HELLO. MCU has to reply with CFG_START command followed by config array payload that you can get from [Config generator](#config-generator).  

### Plot  
After establishing communication MCU should start sending data packets. This data should be sent periodically with a period you have set in *Update time* field in [Config generator](#config-generator). The structure of the data packet is the following:  

<img width="411" height="61" alt="3dfb043f-6282-4923-b158-6908099fd02d_whitebg" src="https://github.com/user-attachments/assets/56701f0e-1639-4337-b7c6-50ba5a1d4d18" />


As shown above, right after 4 bytes DATA_START MCU has two sends 2 bytes of data for each signal respecting the order. This data will be represented as a dot on a plot and will be connected with the previous one by interpolation.  

### Playground  
Below the plot, you can notice some amount of widgets to play with. They will be enabled right after the connection is established. On every widget click\change LabBox will send the appropriate command to MCU.  

<img width="311" height="161" alt="7a603b8e-531d-481d-96da-f90da7a3f059_whitebg" src="https://github.com/user-attachments/assets/83392dfc-ec96-45c2-995c-c921e347924f" />

As you can see in all cases first byte will be always 0xDD, that is PLAYGROUND command from <a href="#labbox_commands">LabBox commands</a>. After PLAYGROUND byte coming byte that identifies widget that was clicked that was clicked/changed. For modes and buttons, the last two bytes are zeroes and for slider and line edit it is unsigned data values. 

It worth saying that slider is restricted to send values not more often than *update time* that you have chosen in [Config generator](#config-generator). That is done to avoid overwhelming on the MCU side. Don't forget that data is sent in little-endian format.  

## MCU code  
In that section, we will provide a possible implementation of the MCU code. We have tested it on STM32 board and with other board, you might need to change the code according your architecture. We will use pseudo C code and do not stick to any library or implementation.  

First of all copy-paste static code that you got from [Config generator](#config-generator). You can place it on some header files. Same you can do to [defines](https://gitlab.com/swag_engineering/labbox/-/blob/master/labbox/defines.py), wrap them into structs\enums or make defines.  

``` c
#include "defines.h"
#include <string.h>   // for memcpy
#include <math.h>     // for sin and cos

uart_t uart_inst;
timer_t timer_inst;
uint32_t cmd;
uint16_t slider;      // variable to store slider position
uint16_t line_edit;   // variable to store line edit value

int main(void)
{
    uart_inst = uart_init();
    timer_inst = timer_init();
    wait_for_uart_it(uart_inst, &cmd, sizeof(cmd));
}
```  

Init all your needed peripheral units and call to wait for UART interrupt. Some things to take care of here:  
- UART baudrate should match whatever you are planning to choose in [connection setup frame](#start)
- timer's counter should match whatever you have set in *Update time* field in [Config generator](#config-generator)
- make sure that your *cmd* variable is 4 bytes long or alternatively you can make an array of 4 units 1 bytes each, then you will need to do type casts instead of using bitwise operations  

Here the possible implementation of UART interrupt callback: 

``` c
void uart_it_callback()
{
    // mask for MSB
    switch(cmd & (0xFF << (3 * 8)))
    {
        case PC_HELLO:
	    // send config back
	    uart_transmit(&uart_inst, config, config_size);
	    // and start timer
	    timer_start_it(&timer_inst);
	    break;
        case PLAYGROUND:
            // extract second byte
            switch((cmd >> (2 * 8)) & 0xFF)
            {
                case MODE_1:
                    ...
                    break;
                case MODE_2:
                    ...
                    break;
                case MODE_3:
                    ...
                    break;
                case BTN_1:
                    ...
                    break;
                case BTN_2:
                    ...
                    break;
                case LINE_EDIT:
                    line_edit = cmd & 0xffff;
                    break;
                case SLIDER:
                    slider = cmd & 0xffff;
                    break;
            }
            break;
        case PC_BYE:
	    software_reset();
	    break;
    }
    // wait for next command
    wait_for_uart_it(uart_inst, &cmd, sizeof(cmd));
}
```  

It seems that the code is pretty self-explanatory, yet we would like to comment on some moments:
- remember that slider and line edit values are unsigned and 2 bytes long;
- on PC_BYE we have decided to make software reset to be able to reconnect to MCU again without the need to make hardware reset;
- depending on your architecture it might be not possible/recommended to call *wait_for_uart_it* inside UART interrupt routine, in that case, you can call it in a timer interrupt routine.  


Here the possible implementation of timer interrupt callback: 

``` c
void timer_it_callback()
{
    static float time = 0;        // in seconds
    int16_t signal1;
    int16_t signal2;
    uint32_t tmp = DATA_START;    // from defines
    data_len = sizeof(tmp) + sizeof(signal1) + sizeof(signal2);
    uint8_t data[data_len];

    memcpy(data, &tmp, sizeof(tmp);
    signal1 = slider * sin(2 * M_PI * time) + PLOT_MAX / 2;
    memcpy(data + sizeof(tmp), &signal1, sizeof(signal1));
    signal2 = line_edit * cos(2 * M_PI * time) + PLOT_MAX / 2;
    memcpy(data + sizeof(tmp) + sizeof(signal1), &signal2, sizeof(signal2));

    uart_transmit(&uart_inst, data, data_len);
    time += UPDATE_TIME / 1000;    // assuming that UPDATE_TIME is in ms
    // wait_for_uart_it(uart_inst, &cmd, sizeof(cmd));
}
```  
Some explanations:  
- PLOT_MAX is the *Max voltage* you have set in [Config generator](#config-generator);
- UPDATE_TIME is the value you have set in *Update time* field in [Config generator](#config-generator);
- as mentioned before, you can place *wait_for_uart_it* at the end of a timer interrupt routine;
- alternatively, you can use type casting magic to avoid using memcpy.


