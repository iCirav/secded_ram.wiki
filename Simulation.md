# Simulation

## Testbenches

- `tb_ecc_ram.v` – validates RAM module with random data and error injection  
- `fpga_tb.v` – demonstrates CPU-style read/write with ECC correction

---

## Icarus Verilog

```bash
cd sim
./run_iverilog.sh
```

---

ModelSim
```bash
do sim/run_modelsim.do
```


---

## **6. FPGA Integration (`FPGA_Integration.md`)**

```markdown
# FPGA Integration

- Use `fpga_top.v` wrapper for CPU-style access  
- Signals:

| Signal Name        | Description                  |
|-------------------|------------------------------|
| clk               | Clock input                  |
| rst               | Reset input                  |
| cpu_addr          | Address bus                  |
| cpu_data_in       | Data input bus               |
| cpu_data_out      | Data output bus              |
| cpu_write_en      | Write enable                 |
| cpu_read_en       | Read enable                  |
| ecc_single_error  | Single-bit error flag        |
| ecc_double_error  | Double-bit error flag        |

- Single-bit errors are automatically corrected during reads  
- Double-bit errors are flagged without correction
