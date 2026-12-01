# logi4CPU

A basic 4-bit CPU built in Logisim-evolution. The main circuit connects two 4-bit registers (R0 and R1), an add/subtract ALU, separate instruction and data RAM, and clock-driven instruction sequencing. The CPU supports load, store, addition, subtraction, and halt. The main circuit exposes Zero, Neg, and Ovflw status probes.

## Run the simulation

1. Install [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution/releases). The circuit file was saved with version 3.5.0.
2. Download [project.circ](project.circ) using GitHub's **Download raw file** button. In Logisim-evolution, choose **File → Open** and select the downloaded file.
3. Open **README** in the circuit list for the original setup notes, then switch to **projectCPU**, the main circuit. Keep automatic ticks off while you enter a program.
4. With the **Poke Tool**, enter the instruction bits directly into the instruction RAM's D flip-flops. To access a nested circuit instance, right-click it and choose **View**. Use the same approach to seed data RAM or registers if your program needs initial values. The input pins beside instruction RAM are test inputs.
5. Set instruction RAM to **Read (1)** and leave the data registers in their default write state before starting the clock.
6. Click the clock with the **Poke Tool** to step manually, or enable automatic ticks from the **Simulate** menu. The instruction address advances every two ticks. Watch R0, R1, and the status probes as the circuit runs.

For a minimal halt check, set the first instruction word to `1111`, then step the clock. The circuit decodes `1111` as HALT and stops advancing the CPU.

See the in-circuit **README** for the behavior of consecutive add/subtract instructions.
