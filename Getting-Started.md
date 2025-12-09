# Getting Started

## Clone the Repository

```bash
git clone https://github.com/yourusername/secded_ram.git
cd secded_ram
```

Simulate with Icarus Verilog
```bash
cd sim
./run_iverilog.sh
```

Optional: generate waveform with GTKWave:
```bash
vvp tb.vvp -lxt2
gtkwave tb.lxt2
```
Simulate with ModelSim
```bash
do sim/run_modelsim.do
```
---

FPGA Integration

Instantiate the top-level wrapper fpga_top.v:
```bash
fpga_top #(
    .DATA_WIDTH(16),
    .RAM_DEPTH(256)
) my_ram (
    .clk(clk),
    .rst(rst),
    .cpu_data_in(data_in),
    .cpu_addr(addr),
    .cpu_write_en(write_en),
    .cpu_read_en(read_en),
    .cpu_data_out(data_out),
    .ecc_single_error(single_error),
    .ecc_double_error(double_error)
);
```


---

## **3. ECC Algorithm (`ECC_Algorithm.md`)**

```markdown
# ECC Algorithm Documentation

This page explains the **Hamming SECDED (Single Error Correct, Double Error Detect)** algorithm used in `secded_ram`.

---

## Hamming Code Overview

Hamming codes add **parity bits** to data words to detect and correct errors.

- **Data bits**: original data stored in RAM
- **Parity bits**: calculated using XOR across specific data bits
- **Global parity bit**: ensures even parity across the entire word

---

## Parity Bit Calculation

1. Insert parity bits at positions that are powers of 2 (1, 2, 4, 8, ...).  
2. Each parity bit covers positions in the data where the binary representation of the position has a 1 in the parity bit’s position.  
3. The **global parity bit** XORs all data bits and parity bits to detect double-bit errors.

---

## SECDED Operation

- **Single-bit error**:
  - Syndrome calculation identifies the erroneous bit.
  - Bit is flipped to correct the data.

- **Double-bit error**:
  - Syndrome indicates inconsistency.
  - Cannot correct, but is detected and flagged.

---

## Example (8-bit Data Word)
Data: d7 d6 d5 d4 d3 d2 d1 d0
ECC: p4 p3 p2 p1 p0
SECDED: g (global parity)

- `p0..p4` are Hamming parity bits  
- `g` is the global parity bit  
- Upon reading:
  - Syndrome = XOR(stored ECC, computed ECC)
  - Syndrome == 0 and global parity matches → no error
  - Syndrome != 0 and global parity mismatches → single-bit error (corrected)
  - Syndrome == 0 and global parity mismatches → double-bit error (flagged)

