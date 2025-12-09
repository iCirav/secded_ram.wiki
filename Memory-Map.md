# Memory Map for secded_ram

## RAM Configuration

- Data width: 8-bit or 16-bit  
- RAM depth: configurable (default 256 words)

| Parameter   | Description                 |
|-------------|-----------------------------|
| DATA_WIDTH  | Width of each RAM word      |
| RAM_DEPTH   | Number of words in RAM      |
| ECC_BITS    | 5 bits for 8-bit, 6 bits for 16-bit |

---

## Data and ECC Storage

| Width | Data Bits | ECC Bits | Total Bits |
|-------|-----------|----------|------------|
| 8-bit | 8         | 5        | 13         |
| 16-bit| 16        | 6        | 22         |

- ECC bits:
  - `p0..pN` – Hamming parity bits
  - `g` – global parity bit
