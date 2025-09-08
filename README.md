# MEMORY Project  

This project implements an **8-bit Memory (RAM) module** in Verilog along with a **testbench**. The design supports **read, write, and reset operations** and has been simulated using **Xilinx Vivado ISE 14.7**.  

---

## 📂 Repository Contents  
- `RTL_code_RAM` → RTL code for the memory module  
- `Tb_code_RAM` → Testbench to verify the functionality  
- `scematic.jpg` → Block diagram / schematic of the memory design  
- `waveform.png` → Simulation output waveform  
- `README.md` → Documentation for the project  

---

## ⚙️ Features  
- 8-bit wide memory  
- 256 memory locations (`mem[255:0]`)  
- Synchronous **reset** clears the memory  
- Write operation using `wr_en`  
- Read operation using `rd_en`  

---

## 🚀 Simulation (Vivado ISE 14.7)  
1. Open Vivado/ISE project and add the RTL + testbench files  
2. Set `Tb_code_RAM` as the top module  
3. Run simulation  
4. Open **waveform viewer** → observe read/write operations  

---

## 🖼️ Results  

### Schematic  
![Schematic](scematic.jpg)  

### Waveform  
![Waveform](waveform.png)  

---

## 📌 How to Run (Open Source Option)  
```bash
# Compile RTL and TB
iverilog -o mem_tb RTL_code_RAM Tb_code_RAM

# Run simulation
vvp mem_tb

# View waveform (GTKWave)
gtkwave dump.vcd


## 👨‍💻 Author
  GHALIB BIN ABDULLAH
