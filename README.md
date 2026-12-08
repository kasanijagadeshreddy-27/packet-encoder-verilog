# Packet Encoder (Verilog)

Verilog HDL implementation of a packet encoder using a Finite State Machine (FSM). The design generates a packet with a header (destination address and payload size), streams the payload bytes, and appends a parity byte at the end. It was verified with a self-written testbench in Vivado behavioral simulation.

## Features

- FSM-based design with 5 states
- Header generation (destination address + payload size)
- Payload transmission gated by an input-valid signal
- Parity calculation over the whole packet
- Active-low asynchronous reset
- Testbench with waveform verification

## Packet Format

| Byte | Content |
|------|---------|
| 1 | Destination address |
| 2 | Payload size (N) |
| 3 to N+2 | Payload bytes |
| N+3 | Parity byte (XOR reduction of all bits, stored in bit 0) |

## FSM States

| State | Description |
|-------|-------------|
| `idle` | Waits for `ip_valid`; latches destination address and payload size |
| `header_addr` | Outputs the destination address |
| `header_size` | Outputs the payload size; goes to `parity` if size is 0 |
| `payload` | Outputs each payload byte while `ip_valid` is high and counts them |
| `parity` | Outputs the parity byte, then returns to `idle` |

## Port Description

| Signal | Direction | Width | Description |
|--------|-----------|-------|-------------|
| `clk` | Input | 1 | Clock |
| `reset_n` | Input | 1 | Active-low asynchronous reset |
| `payload_data_in` | Input | 8 | Payload data byte |
| `ip_valid` | Input | 1 | Input data valid |
| `destination_addr` | Input | 8 | Destination address |
| `payload_size` | Input | 8 | Number of payload bytes |
| `packet_out` | Output | 8 | Encoded packet byte |
| `packet_valid` | Output | 1 | High when `packet_out` is valid |

## Repository Structure

```
packet-encoder-verilog/
├── src/
│   └── packet_encoder.v        # Design (RTL)
├── tb/
│   └── packet_encoder_tb.v     # Testbench
├── packet_encoder_waveform.png # Simulation waveform
└── README.md
```

## Simulation

**Tool:** Xilinx Vivado (Behavioral Simulation)

**Test scenario:**
- Destination address = `0xAA`
- Payload size = `3`
- Payload = `0x11`, `0x22`, `0x33`

**Expected output sequence:** `AA` → `03` → `11` → `22` → `33` → parity

### How to run

1. Create a new Vivado project.
2. Add `src/packet_encoder.v` as a design source.
3. Add `tb/packet_encoder_tb.v` as a simulation source.
4. Click **Run Simulation → Run Behavioral Simulation**.

## Waveform

![Simulation Waveform](packet_encoder_waveform.png)

## Tools Used

- Verilog HDL
- Xilinx Vivado

## Author

**kasanijagadeshreddy-27**

## License

This project is open source and available for learning purposes.
