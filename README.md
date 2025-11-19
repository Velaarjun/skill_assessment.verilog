# Digital compass decoder
## Aim

To design and simulate a digital compass decoder that converts sensor direction signals into readable compass outputs using vivado software.

## Apparatus required 
Vivado 2024.2


## Objective

  1. Read X and Y sensor values.
  2. Calculate the heading angle (0–359°).
  3. Decode the angle into N, E, S, or W.
  4. Implement the logic using Verilog.
  5. Verify direction output through simulation.

## Verilog code  with Test bench(SIMULATION)
```verilog
module compassdecoder(
    input signed [7:0] x,
    input signed [7:0] y,
    output reg [3:0] direction
);
    reg [7:0] heading;
    always @(*) begin
        if (x == 0 && y == 0)
            heading = 0;
        else if (x == 0)
            heading = (y > 0) ? 90 : 270;
        else begin
            if (x > 0 && y >= 0)
                heading = (y * 90) / x;
            else if (x <= 0 && y > 0)
                heading = 180 - ((y * 90) / (-x));
            else if (x < 0 && y <= 0)
                heading = 180 + (((-y) * 90) / (-x));
            else if (x >= 0 && y < 0)
                heading = 360 - (((-y) * 90) / x);
            else
                heading = 0;
        end
    end
    always @(*) begin
        if (heading < 45 || heading >= 315)
            direction = 4'b1000;   // NORTH
        else if (heading >= 45 && heading < 135)
            direction = 4'b0100;   // EAST
        else if (heading >= 135 && heading < 225)
            direction = 4'b0010;   // SOUTH
        else if (heading >= 225 && heading < 315)
            direction = 4'b0001;   // WEST
        else
            direction = 4'b0000;
    end
endmodule

module compassdecoder_tb;
    reg signed [7:0] x_tb;
    reg signed [7:0] y_tb;
    wire [3:0] direction_led_tb;
    compassdecoder uut (
        .x(x_tb),
        .y(y_tb),
        .direction(direction_led_tb)
    );
    initial begin
        $monitor("Time=%0t | x=%0d | y=%0d | direction_led=%b",
                 $time, x_tb, y_tb, direction_led_tb);
        x_tb = 0;    y_tb = 0;      #10;   // origin → NORTH
        x_tb = 100;  y_tb = 0;      #10;   // EAST (0100)
        x_tb = 0;    y_tb = 100;    #10;   // NORTH (1000)
        x_tb = -100; y_tb = 0;      #10;   // WEST (0001)
        x_tb = 0;    y_tb = -100;   #10;   // SOUTH (0010)
        repeat (10) begin
            x_tb = $random % 200 - 100;
            y_tb = $random % 200 - 100;
            #10;
        end
        $finish;
    end
endmodule
```

## Simulation output 

![WhatsApp Image 2025-11-19 at 06 46 51_32eb2c0c](https://github.com/user-attachments/assets/02e9bdcf-f75e-4094-9a96-aa22f265d312)


## Verilog code 
```verilog
module top(
    input  [15:0] sw,    // 16 slide switches
    output [3:0] led     // 4 LEDs: [NORTH, EAST, SOUTH, WEST]
);
    wire signed [7:0] x = sw[7:0];
    wire signed [7:0] y = sw[15:8];
    wire [3:0] direction;
    
    compassdecoder uut (
        .x(x),
        .y(y),
        .direction(direction)
    );
    
    assign led = direction;
endmodule

module compassdecoder(
    input  signed [7:0] x,
    input  signed [7:0] y,
    output reg [3:0] direction
);
  
    wire [7:0] abs_x = (x < 0) ? -x : x;
    wire [7:0] abs_y = (y < 0) ? -y : y;
    
    always @(*) begin
       
        if (x == 8'd0 && y == 8'd0) begin
            direction = 4'b1000; // Default to NORTH
        end
        
       
        else if (abs_y < (abs_x >> 1)) begin
            // Near horizontal
            if (x > 0)
                direction = 4'b1000; 
            else
                direction = 4'b0010; 
        end
        else if (abs_x < (abs_y >> 1)) begin
            
            if (y > 0)
                direction = 4'b0100; // NORTH (pointing up)
            else
                direction = 4'b0001; // SOUTH
        end
        else begin
           
            if (x > 0 && y > 0)
                direction = 4'b1000; // NE -> NORTH
            else if (x < 0 && y > 0)
                direction = 4'b0100; // NW -> EAST  
            else if (x < 0 && y < 0)
                direction = 4'b0010; // SW -> SOUTH
            else // (x > 0 && y < 0)
                direction = 4'b0001; // SE -> WEST
        end
    end
endmodule
```
## Constraint file ##
```verilog
# Constraints file for Compass Decoder
# Boolean Board - Zybo Z7-10 compatible

# Set Bank 0 voltage
set_property CFGBVS VCCO [current_design]
set_property CONFIG_VOLTAGE 3.3 [current_design]

## Slide Switches - 16 switches for X and Y coordinates
# sw[7:0] = X coordinate (signed 8-bit)
set_property -dict {PACKAGE_PIN V2 IOSTANDARD LVCMOS33} [get_ports {sw[0]}]
set_property -dict {PACKAGE_PIN U2 IOSTANDARD LVCMOS33} [get_ports {sw[1]}]
set_property -dict {PACKAGE_PIN U1 IOSTANDARD LVCMOS33} [get_ports {sw[2]}]
set_property -dict {PACKAGE_PIN T2 IOSTANDARD LVCMOS33} [get_ports {sw[3]}]
set_property -dict {PACKAGE_PIN T1 IOSTANDARD LVCMOS33} [get_ports {sw[4]}]
set_property -dict {PACKAGE_PIN R2 IOSTANDARD LVCMOS33} [get_ports {sw[5]}]
set_property -dict {PACKAGE_PIN R1 IOSTANDARD LVCMOS33} [get_ports {sw[6]}]
set_property -dict {PACKAGE_PIN P2 IOSTANDARD LVCMOS33} [get_ports {sw[7]}]

# sw[15:8] = Y coordinate (signed 8-bit)
set_property -dict {PACKAGE_PIN P1 IOSTANDARD LVCMOS33} [get_ports {sw[8]}]
set_property -dict {PACKAGE_PIN N2 IOSTANDARD LVCMOS33} [get_ports {sw[9]}]
set_property -dict {PACKAGE_PIN N1 IOSTANDARD LVCMOS33} [get_ports {sw[10]}]
set_property -dict {PACKAGE_PIN M2 IOSTANDARD LVCMOS33} [get_ports {sw[11]}]
set_property -dict {PACKAGE_PIN M1 IOSTANDARD LVCMOS33} [get_ports {sw[12]}]
set_property -dict {PACKAGE_PIN L1 IOSTANDARD LVCMOS33} [get_ports {sw[13]}]
set_property -dict {PACKAGE_PIN K2 IOSTANDARD LVCMOS33} [get_ports {sw[14]}]
set_property -dict {PACKAGE_PIN K1 IOSTANDARD LVCMOS33} [get_ports {sw[15]}]

## LEDs - 4 LEDs for direction output
# led[3] = NORTH
# led[2] = EAST
# led[1] = SOUTH
# led[0] = WEST
set_property -dict {PACKAGE_PIN G1 IOSTANDARD LVCMOS33} [get_ports {led[0]}]
set_property -dict {PACKAGE_PIN G2 IOSTANDARD LVCMOS33} [get_ports {led[1]}]
set_property -dict {PACKAGE_PIN F1 IOSTANDARD LVCMOS33} [get_ports {led[2]}]
set_property -dict {PACKAGE_PIN F2 IOSTANDARD LVCMOS33} [get_ports {led[3]}]
```


## FPGA board simulation

1.  x = 00000000 & y = 00000000
2.  x = 01100100 & y = 00000000 
3.  output is NORTH (1000)

![WhatsApp Image 2025-11-19 at 15 45 56_7210eef5](https://github.com/user-attachments/assets/b6ae8b11-393c-48c0-8ee8-ed6eda538f73)


1.  x = 00000000
2.  Y = 01100100 
3.  output is EAST (0100)

![WhatsApp Image 2025-11-19 at 15 44 42_40ca7c59](https://github.com/user-attachments/assets/2f7e9df9-0c0e-4f9c-ab16-c93c8acd04b2)


1.  x = 10011100
2.  Y = 00000000
3.  output is SOUTH (0010)

![WhatsApp Image 2025-11-19 at 15 45 07_001798b6](https://github.com/user-attachments/assets/980810f7-b226-40be-a984-79a430395ee3)



1.  x = 00000000
2.  Y = 10011100 
3.  output is WEST (0001)

![WhatsApp Image 2025-11-19 at 15 45 37_0693be47](https://github.com/user-attachments/assets/c7b3630a-3d2f-4e94-9dd0-95a9d9ad5432)


## Result 
The digital compass decoder was successfully designed and simulated in Vivado, and it correctly converted the input sensor signals into the corresponding compass directions.
