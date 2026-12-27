# 5-Stage Pipelined RISC-V Processor SoC with UART Bootloader on Basys 3 FPGA
Design and Implementation of a 5-Stage Pipelined RISC-V Processor SoC with UART Bootloader on Basys 3 FPGA.
## Features
- RV32IMC instruction set (32-bit, Multiply/Divide, Compressed)
- True 5-stage pipeline: IF, ID, EX, MEM, WB
- Data forwarding, load-use stall, branch prediction and flushing
- Complete SoC: Boot ROM, RAM, UART, GPIO LEDs
- UART bootloader for easy program loading
- Implemented on Basys 3 (Artix-7) FPGA using Vivado
## Results
- All 6 simulations passed (Boot result 13, UART result 42)
- 3,079 LUTs (15%), 2,133 registers
- Timing met with 0 failing endpoints
- Estimated power 0.078 W
- Bitstream generated successfully
