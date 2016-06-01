# Galileo Gen 2 ADC Example

This example program demonstrates how to use the analog-to-digital converter (ADC) on an Intel Galileo Gen 2 board. It uses the VxWorks 7 IIO interface to read a voltage on analog port 0 (A0) and print the digital value. As part of the example, you connect a potentiometer to A0.

## Required Hardware

* an Intel Galileo Gen 2 board connected to the Helix App Cloud
* a [Grove base shield](http://www.seeedstudio.com/depot/Grove-Base-Shield-p-754.html) plugged into the Galileo expansion connector
* a [Grove rotary angle sensor](http://www.seeedstudio.com/depot/Grove-Rotary-Angle-Sensor-p-770.html) plugged into the A0 connector of the Grove adapter

## Before you Begin

* Connect the supplied cable (not shown) between A0 and the potentiometer module.

![](https://github.com/wind-river-vxworks7/vxw-galileo2-adc-app/blob/master/images/intel-galileo-gen2-adc.png)

## Create the Project

1. From Helix App Cloud, select **Create new project**. 
2. When the dialog box appears, enter a project name, and select the **Galileo ADC** example from the Project templates drop-down.

## Description

Most of the pins on the Galileo Gen 2 Arduino interface have multiple functions; analog port 0 is no exception. Therefore, before you can start using the analog-to-digital converter, you must use GPIO to route some signals. GPIO pin 49 enables a pull-up resistor on the A0 input. This following table shows the setup:

| GPIO PIN | Direction | Value  |
|:--------:|:---------:|:------:|
|49        | Output    | 1      |

## Procedure

### Step 1: Allocate the Required Pins

We need to set a GPIO pin 49 to enable the pull-up resistor on ADC port A0 of the Grove Base Shield.  This is implemented in the `setup()` function within main.c.  We use some helper functions from the [GalileoGPIO](galileo_gpio_example.md) to set these up.

``` cpp
    if (gpio_alloc(gpionum))
        {
        fprintf(stderr, "Error allocating GPIO %d, errno = %d\n", gpionum, errno);
        return (1);
        }
  
    if (gpio_set_direction(gpionum, "out"))
        {
        fprintf(stderr, "Error setting GPIO %d direction, errno = %d\n", gpionum, errno);
        return (1);
        }
        
    if (gpio_write_pin(gpionum, "1")) 
        {
        fprintf(stderr, "Error setting GPIO %d value, errno = %d\n", gpionum, errno);
        return (1);
        }
```

### Step 2: Open the Analog-to-Digital Converter

The **aio0( )** function in **main.c** implements a loop that continuously reads the value on A0, prints it, and pauses for 1 second. The code block that uses the **open( )** function to open the A0 input uses the **in_voltageN_raw** file. For example:

``` cpp
   /* Open the ADC device 0, pin 0 */
    fd = open("/sys/bus/iio/devices/iio:device0/in_voltage0_raw",
              O_RDONLY, 0664);
```

### Step 3: Read the Digital Value

The digital value is read like any other file. The interface returns the ASCII value of the current digital value corresponding to the level of the analog input. The example program does this in a continuous loop, printing the current digital value, until it reads a 0 value.

``` cpp
     while (1)
        {
        read(fd, buf, 5*sizeof(char));       /* Read the ADC port */

        if (sscanf(buf, "%d", &value) == 1)  /* Convert and print */
            {
            printf ("A0 = %d\n", value);
            }
        else
            {
            fprintf (stderr, "Error reading voltage %s\n", buf);
            }

        if (value == 0) /* Check for 0 volts and break out */
            break;

        sleep(1);       /* Wait approx. 1 second */

        }
```

Before running the program, set the potentiometer to mid-scale. As the program runs, the value on the A0 port is printed once per second. The output is displayed in the Helix App Cloud console. Turning the potentiometer to 0 causes the program to end.  

<center>
![](https://github.com/wind-river-vxworks7/vxw-galileo2-adc-app/blob/master/images/ADC_Out.png)
</center>

## Additional Information

Most of the physical pins on the Galileo Gen 2 board can perform more than one function. The GPIO device driver is used to "steer" signals through various multiplexers and level-shifters to accomplish this. For more information, see the following references:

* [Emutex Labs Getting Started With Intel Galileo Gen 2](http://www.emutexlabs.com/component/content/article?id=203:getting-started-with-intel-galileo-gen-2) This is a great page that describes how to use the board from Arduino or Linux. (Use the documentation for Linux as a guideline for VxWorks 7.)
* [Galileo Gen2 Schematics](http://download.intel.com/support/galileo/sb/galileo_fabh_schem_120514.pdf) (If you're like "Luke" and you want to "use the source".)  