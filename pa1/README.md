# 3-to-8 Decoder using Verilog

## 📌 Project Description

A 3-to-8 Decoder is a combinational digital circuit that converts a 3-bit binary input into one of eight unique output lines.

This project implements a **3-to-8 Decoder using Verilog HDL**. For each input combination, exactly one output line becomes HIGH.

## 🔧 Features

* 3 input lines
* 8 output lines
* Combinational circuit
* One-hot output
* Designed using Verilog HDL
* Includes a simulation testbench

## 📂 Project Structure

```text
3-to-8-decoder/
├── decoder_3to8.v
├── decoder_3to8_tb.v
└── README.md
```

## ⚙️ Inputs and Outputs

| Signal | Direction |  Width | Description            |
| ------ | --------- | -----: | ---------------------- |
| `A`    | Input     | 3 bits | Decoder input          |
| `Y`    | Output    | 8 bits | One-hot decoded output |

## 📊 Truth Table

| A     | Y          |
| ----- | ---------- |
| `000` | `00000001` |
| `001` | `00000010` |
| `010` | `00000100` |
| `011` | `00001000` |
| `100` | `00010000` |
| `101` | `00100000` |
| `110` | `01000000` |
| `111` | `10000000` |

## 🧪 Working Principle

The decoder receives a 3-bit binary input and activates the corresponding output.

For example:

```text
A = 101
```

The decimal value of `101` is 5, so output `Y5` becomes HIGH:

```text
Y = 00100000
```

Similarly:

```text
A = 111
Y = 10000000
```

Therefore, only one output is HIGH for each input combination.

## 💻 Tools Used

* Verilog HDL
* Icarus Verilog
* ModelSim / Vivado
* GTKWave for waveform visualization

## 🚀 Simulation

Using Icarus Verilog:

```bash
iverilog -o decoder_sim decoder_3to8.v decoder_3to8_tb.v
vvp decoder_sim
```

The terminal will display the input and corresponding decoded output.

## 🎯 Applications

3-to-8 decoders are commonly used in:

* Memory address decoding
* Data routing
* Digital control systems
* Microprocessor systems
* Demultiplexing
* Instruction decoding
* Chip-select generation

## 📚 Learning Outcomes

This project demonstrates:

* Combinational circuit design
* Decoder operation
* Verilog `case` statements
* Testbench development
* RTL simulation
* One-hot encoding
👩‍💻 Author

Pallavi

## ⭐ Conclusion

The 3-to-8 Decoder was successfully designed and simulated using Verilog HDL. The circuit correctly activates one of the eight output lines according to the 3-bit input.
