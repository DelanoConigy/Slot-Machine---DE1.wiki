# VGA/Visuals
Our team designed the VGA using code provided by Dr. Jamieson (Jamieson, P. vga_driver HDL [HDL]. https://miamioh.instructure.com/courses/237581/files/folder/PROJECT). This helped guide us with getting dimensions of the display. We used the variables hs_o and vs_o to control the pixel counts for our display. 

# Top Level 
One of the main things we had to think about was the clock speeds for our inputs/display. The top module acts as the hardware wrapper. It connects the physical pins of the FPGA (keys, clock, pins) to the internal logic modules. It allows for each module to work together. The most important distinction we had to make in this module is the clock speed as seen in Figure 1:

<img width="233" height="114" alt="image" src="https://github.com/user-attachments/assets/58d27502-32f9-4c1c-8826-35ac5617cb27" />
**Figure 1**

Using two different clock speeds is a deliberate design choice driven by the hardware requirements of the DE1 board and the VGA standard. If they had the same clock speed, the monitor would receive data faster than it can display it. This would result in not being able to see the results or just messy looking video. 

# Handling Inputs
The main issue we had to worry about in this part of the project was handling inputs during the slot machine spinning state. We had those inputs handles using key_filter.v which was implemented using a debouncer. It ensures a button press is only registered as a valid signal after the input has remained stable for a specific duration. The key code for this is shown in Figure 2:

<img width="425" height="116" alt="image" src="https://github.com/user-attachments/assets/2b8c4629-7f45-4039-863c-9177fb613dd3" />

The design uses a counter (db_cnt_r) that resets whenever the input is unstable. It only triggers the output pulse when the counter successfully reaches CNT_MAX.