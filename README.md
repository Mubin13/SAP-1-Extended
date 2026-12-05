# Extended SAP-1 Computer (Proteus Simulation)

**Developed by:** Team Boole

**Simulation Environment:** Proteus Design Suite

An 8-bit **SAP-1 (Simple-As-Possible)** computer architecture designed and simulated in **Proteus**. Building upon the classic SAP-1 design, this project introduces extended control and memory capabilities—including RAM write support (`STA`), unconditional branching (`JMP`), and conditional branching (`JZ`) using a Zero Flag—allowing the computer to run loops and more complex programs.

## Circuit Schematic..

![SAP-1 Computer Schematic](images/sap1-schematic.png)

## Architecture Highlights

* **8-Bit Common Bus:** Shared 8-bit data bus (Bits `7` down to `0`) connecting all major modules.

* **Programmable RAM:** Supports both reading (`RO`) and writing (`RL`) data during runtime.

* **ALU & Flag Logic:** Performs 8-bit addition and subtraction (`SU`) with Zero Flag checking (`FC`) for conditional jumps.

* **Branching Support:** Program Counter supports parallel loading (`J`) for `JMP` and `JZ` instructions.

* **Output Display:** 3-digit 7-segment display module driven by the Output Register (`OI`).

* **Modular Design:** Organized into clean hierarchical subcircuits in Proteus.

## Instruction Set Architecture (ISA)

Each instruction is 8 bits wide: the upper 4 bits represent the **Opcode**, and the lower 4 bits represent the **Operand Address**.

| Mnemonic | Opcode (Binary) | Operation | Description | 
| ----- | ----- | ----- | ----- | 
| **LDA** | `0000` | Load Accumulator | Loads the value from the specified RAM address into the Accumulator. | 
| **ADD** | `0001` | Addition | Adds the value at the specified RAM address to the Accumulator. | 
| **SUB** | `0010` | Subtraction | Subtracts the value at the specified RAM address from the Accumulator. | 
| **OUT** | `0011` | Output | Sends the Accumulator value to the 7-segment Output Display Register. | 
| **STA** | `1010` | Store Accumulator | Stores the current Accumulator value into the specified RAM address. | 
| **JMP** | `1100` | Unconditional Jump | Jumps to the specified RAM address by loading it into the Program Counter. | 
| **JZ** | `1000` | Jump if Zero | Jumps to the specified RAM address only if the Zero Flag is set (`1`). | 
| **HLT** | `1111` | Halt | Stops the master clock pulse and halts program execution. | 

## Control Signals Reference

| Signal | Name / Function | 
| ----- | ----- | 
| **IO** | Instruction Register Out (places 4-bit operand address on the bus) | 
| **MI** | Memory Address Register (MAR) In | 
| **RO** | RAM Out (reads data from RAM onto the bus) | 
| **RL** | RAM Load / Write (records bus data into RAM) | 
| **AI** | Accumulator In | 
| **AO** | Accumulator Out | 
| **BI** | B-Register In | 
| **EO** | ALU (Sum/Diff) Out | 
| **SU** | ALU Subtract Mode | 
| **OI** | Output Register In | 
| **J** | Jump (loads bus address into the Program Counter) | 
| **FC** | Flag Check (evaluates Zero Flag for conditional branching) | 
| **HLT** | Halt (disables the master clock) | 

## The Execution Cycle (Instruction Specific)

After the Fetch Cycle ($T_1$ and $T_2$), the Instruction Decoder reads the 4-bit opcode and executes one of the following routines.

> **Note:** *"Reset"* means the Controller sends a pulse to the Ring Counter to clear it back to $T_1$, saving clock cycles.

### 1. `LDA` — Load Accumulator (`0000`)

* T_3: `IO`, `MI` — Send the operand address from the IR to the MAR.

* T_4: `RO`, `AI` — Output the data from RAM and load it into the Accumulator.

* T_5: *Idle / Reset*

### 2. `ADD` — Addition (`0001`)

* T_3: `IO`, `MI` — Send the operand address from the IR to the MAR.

* T_4: `RO`, `BI` — Output the data from RAM and load it into the B-Register.

* T_5: `EO`, `AI` — The ALU calculates the sum, outputs it to the bus, and the Accumulator grabs the new total.

### 3. `SUB` — Subtraction (`0010`)

* T_3: `IO`, `MI` — Send the operand address from the IR to the MAR.

* T_4: `RO`, `BI` — Output the data from RAM and load it into the B-Register.

* T_5: `EO`, `SU`, `AI` — Configure the ALU to subtract, output the difference to the bus, and load it into the Accumulator.

### 4. `OUT` — Output (`0011`)

* T_3: `AO`, `OI` — Output the Accumulator to the bus, and the Output Display Register grabs it.

* T_4: *Idle / Reset*

* T_5: *Idle / Reset*

### 5. `STA` — Store Accumulator (`1010`)

* T_3: `IO`, `MI` — Send the target address from the IR to the MAR.

* T_4: `AO`, `RL` — Output the Accumulator to the bus; the `RL` pin goes active to force the RAM to record this data.

* T_5: *Idle / Reset*

### 6. `JMP` — Unconditional Jump (`1100`)

* T_3: `IO`, `J` — Send the target address from the IR to the bus; the Jump pin forces the Program Counter to load this address.

* T_4: *Idle / Reset*

* T_5: *Idle / Reset*

### 7. `JZ` — Jump if Zero (`1000`)

* T_3: `FC` — Check the Zero Flag.

* T_4: `IO`, `J` *(Conditioned)*

  * **If Zero Flag = `1`:** `IO` and `J` activate. The computer jumps to the target address.

  * **If Zero Flag = `0`:** No control pins activate. Execution continues normally.

* T_5: *Idle / Reset*

### 8. `HLT` — Halt (`1111`)

* T_3: `HLT` — Stops the master clock pulse.

* T_4: None

* T_5: None

## How to Run the Simulation

1. Open **Proteus Design Suite**.

2. Load the project file (`.pdsprj`).

3. Program the desired instructions and data into the RAM module using the input switches/logic states.

4. Click **Play (Run Simulation)** to start the clock and observe the execution on the bus probes and 7-segment displays.

## Contributors

Developed by **Team Boole** using **Proteus Design Suite**.

- **[Masukur Rahman Mubin](https://github.com/Mubin13)**
- **[Raofur Rahman Uday](https://github.com/uday21220)**
