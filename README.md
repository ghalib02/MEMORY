
## ⚡ Memory Module Description
- **Inputs**
  - `clk` : Clock signal
  - `rst` : Active-high reset
  - `wr_en` : Write enable
  - `rd_en` : Read enable
  - `wr_da [7:0]` : Write data
  - `wr_add [7:0]` : Write address
  - `rd_add [7:0]` : Read address  

- **Output**
  - `rd_da [7:0]` : Read data  

---

## ▶️ Simulation in Vivado ISE 14.7

### 1. Open Vivado ISE 14.7
- Launch **ISE Design Suite 14.7**  
- Create a new project (RTL Project).  
- Select any FPGA device (e.g., pynq-zu, zynq 700).  

### 2. Add RTL and Testbench
- Add `mem.v` as **Design Source**  
- Add `tb.v` as **Simulation Source**  
- Set `tb` as the **Top Module**  

### 3. Run Simulation
- Go to **Simulation → Behavioral Simulation**  
- ISim (Xilinx Simulator) will launch  
- Run the simulation for sufficient time (e.g., 10 µs)  

### 4. View Waveform
- Add signals (`clk`, `rst`, `wr_en`, `rd_en`, `wr_da`, `rd_da`, etc.) to the waveform window  
- Observe memory reset, writes, and read operations  

---

## 📊 Example Results
- Reset clears memory  
- Random data written to memory locations  
- Reads return correct data (verified in waveform or console logs)  

---



---

## 👨‍💻 Author
  
