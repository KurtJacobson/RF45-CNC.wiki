On my mill control panel I have an MPG and two rotary switches to select the axis and jog increment. The output from the rotary switches is multiplexed with diodes so that each switch only uses up two inputs on the 7i76 Mesa card. I wrote a LinuxCNC HAL component that demultiplex the switch signals and outputs pins that can be connected directly so the jog-scale and axis enable pins in HAL.

## Selector Switches

The switches I used are standard 1-pole 4-throw selector switches. I used some small signal diodes to multiplex the outputs as shown in the schematic below. There is also a truth table with the outputs for the various switch positions.

### Multiplexing Diodes
<a href="http://i.imgur.com/G1GR01a.jpg">
  <img src="http://i.imgur.com/G1GR01a.jpg" width="250">
</a>
 

### Schematic
<img src="http://i.imgur.com/ndlJEbc.png" width="500">


### Truth Table

| Axis | Position | Out0 | Out1 |
| ---- | -------- | ---- | ---- |
| X | 1 | 0 | 0 |
| Y | 2 | 1 | 0 |
| Z | 3 | 0 | 1 |
| A | 4 | 1 | 1 | 

## Decoding the Switches

There are several ways to demux the selector switch signals using existing HAL components. Jon Elson has an MPG example on [his site](http://pico-systems.com/pendant.html) that uses the select8 and weighted_sum components for this purpose. While this approach works, it results in a cluttered HAL file and does not seem very elegant. Since I wanted to learn more about the HAL anyway I wrote a dedicated component to make setting up the MPG as simple as possible.

## MPG HAL Component

### NAME  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; mpg − 4 axis MPG with multiplexed axis and increment selector switches

### SYNOPSIS
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **loadrt mpg[count**=_N_|**names**=_name1_**[**,_name2..._**]]**

### FUNCTIONS
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_

### PINS  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.axis0** bit in  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Input from out0 of the axis selection switch  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.axis1** bit in  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Input from out1 of the axis selection switch

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.scale0** bit in  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Input from out0 of the scale selection switch

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.scale1** bit in  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Input from out1 of the scale selection switch

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.mpg_scale** float out  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Outputs selected mpg scale

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.enable-x** bit out  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _TRUE_ if x-axis is selected (**axis0**=_FALSE_ and **axis1**=_FALSE_)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.enable-y** bit out  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _TRUE_ if y-axis is selected (**axis0**=_TRUE_ and **axis1**=_FALSE_)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.enable-z** bit out  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _TRUE_ if z-axis is selected (**axis0**=_FALSE_ and **axis1**=_TRUE_)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.enable-a** bit out  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; _TRUE_ if a-axis is selected (**axis0**=_TRUE_ and **axis1**=_TRUE_)

### PARAMETERS  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.mpg-scale1** float rw (default: _.01_)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Desired jog scale for first increment switch position  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.mpg-scale2** float rw (default: _.001_)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Desired jog scale for second increment switch position  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.mpg-scale3** float rw (default: _.0001_)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Desired jog scale for third increment switch position  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.mpg-scale4** float rw (default: _.00001_)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Desired jog scale for fourth increment switch position  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **mpg.**_N_**.mpg_pulses** s32 rw (default: 4)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Number of pulses per MPG detent  

### LICENSE

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; GPL


## Installing the MPG HAL Component

The mpg.comp file can be downloaded [here](https://raw.githubusercontent.com/KurtJacobson/RF45-CNC_conversion/master/LinuxCNC/HAL%20Components/MPG/mpg.comp).

If you have the LinuxCNC development packages the easiest way to install it is to say

        sudo halcompile --install mpg.comp

while in the directory where mpg.comp is located.


If you don't have the LinuxCNC development packages you can install them by saying

        sudo apt-get install linuxcnc-dev

**Note** _If you would like to use my mpg HAL comp with and an older version of LinuxCNC (PathPilot?) you might have trouble finding and installing linuxcnc-dev. I have compiled versions of the component that will most like work, just let me know what you need by opening an Issue and I will see what I can do._

## MPG HAL File

By using the custom HAL component the MPG.hal file becomes very simple.

Load the mpg componend and add it to the servo thread.

        loadrt mpg
        addf mpg.0 servo-thread

Connect the axis select switch signals to the appropriate HAL pins. I am using a Meas 5i25-7i76 combo and have the switch connected to pins 4 and 5 on TB6, if you are using a parport you will need to use the appropriate pin names.

        net axis1 mpg.0.axis0 <= hm2_5i25.0.7i76.0.0.input-04
        net axis2 mpg.0.axis1 <= hm2_5i25.0.7i76.0.0.input-05

Connect the enable pins from the the hal component to the axis enable pins. 

        net mpg-x axis.x.jog-enable <= mpg.0.enable-x
        net mpg-y axis.y.jog-enable <= mpg.0.enable-y
        net mpg-z axis.z.jog-enable <= mpg.0.enable-z
        net mpg-a axis.a.jog-enable <= mpg.0.enable-a

Connect the mpg scale select switch signals to the appropriate HAL pins. Again, you will probably need to chance the pin names to match the pins you have the switch connected to.

        net scale1 mpg.0.scale0 <= hm2_5i25.0.7i76.0.0.input-06
        net scale2 mpg.0.scale1 <= hm2_5i25.0.7i76.0.0.input-07

Connect the mpg scale output pin form the HAL component to each axis jog scale pin.

        net mpg-scale <= mpg.0.mpg-scale
        net mpg-scale => axis.x.jog-scale
        net mpg-scale => axis.y.jog-scale
        net mpg-scale => axis.z.jog-scale
        net mpg-scale => axis.a.jog-scale

Send the encoder pulses to each axis jog counts pin. Only the selected axis will move.

        net encoder-counts <= hm2_5i25.0.encoder.00.count
        net encoder-counts => axis.x.jog-counts
        net encoder-counts => axis.y.jog-counts
        net encoder-counts => axis.z.jog-counts
        net encoder-counts => axis.a.jog-counts

That is all that is needed to get the MPG going, about as simple as it can get. If you use of on the configuration wizards I would suggest putting the HAL code in custom.hal so it will not get over written. If not I would put the code in its own file and add a line to the [HAL] section of the INI. You can find my complete mpg.hal file [here](https://raw.githubusercontent.com/KurtJacobson/RF45_config/master/mpg.hal)


## Other LinuxCNC MPG examples:

http://linuxcnc.org/docs/html/examples/mpg.html  
http://gnipsel.com/linuxcnc/hardware/mpg.html  
http://pico-systems.com/pendant.html  