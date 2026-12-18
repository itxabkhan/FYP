# MISAM Design 1 with a laptop scheduler

The original `misam_board_test.bit` is a standalone test. A wrapper on the
FPGA loads fixed test data from initialized ROM, and two on-chip
`misam_scheduler` instances traverse the A records and issue column pairs.
Vivado loads the bitstream over JTAG.

Program `misam_host_uart.bit` on the **Nexys A7-100T** to run the schedule on
the laptop. Python reads A and B, skips zero A entries, and picks the nonzero
order, processing element group, and output-column pairs. The FPGA stores B,
executes received commands using four signed INT8 PEs and four INT32
accumulators, and returns C. The FPGA retains UART parsing, memory access
control, and write-completion handshakes. Python replaces the two
`misam_scheduler.sv` instances used by the standalone test.

For example, a command for `A[3,2] = -5` and output pair 1 goes to the odd-row
group. Its two PEs multiply `-5` by `B[2,2]` and `B[2,3]`, respectively,
and add the products to `C[3,2]` and `C[3,3]`.

MISAM Design 1 in the paper prepares per-PEG pointer lists on the host. This
Nexys version uses explicit three-byte column-pair commands over USB-UART.
This makes the laptop's scheduling decisions visible in the command stream.
[MISAM paper, Section 3.2.1](https://sanjaliyadav.github.io/papers/Misam.pdf)

## Program and run on Windows

1. Connect a data-capable micro-USB cable to **J6 USB-JTAG** and power on the
   board. J6 provides both JTAG programming and a separate FTDI USB-UART
   channel. [Digilent Nexys A7 reference manual, Section 6](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf)
2. Open Vivado Hardware Manager, choose **Open Target**, then **Auto Connect**.
   Select the **xc7a100t** device and choose **Program Device** with
   `misam_host_uart.bit`. Leave the probes field empty. Wait for LED0.
3. Open PowerShell in `host_scheduled`. Install pyserial and list the ports.

   ```powershell
   python -m pip install pyserial
   python -m serial.tools.list_ports -v
   ```

4. Replace `COM4` with the board's USB Serial Port. If several ports appear,
   check Device Manager with the board unplugged and plugged in to identify
   the port that appears. Close any serial terminal using it and run the
   bundled sample with this command.

   ```powershell
   python .\misam_host.py --port COM4
   ```

The bundled sample schedules **244** nonzero A entries as **3,904** commands.
The expected run returns **1,024** matching C values and reports **7,808**
committed scalar updates. The result is saved as `misam_result.csv`. LED1
indicates an active transaction, LED2 indicates a completed result transfer,
and LED3 indicates a rejected job. Python checks the sample against the
bundled reference CSV. Press BTNC and wait for LED0 before retrying an
interrupted transaction.

Use headerless signed integer CSVs for a custom job. A is M×K and B is K×N.
Every dimension can be 1 to 32, and each input value must be in −128 to 127.

```powershell
python .\misam_host.py --port COM4 --a A.csv --b B.csv --out C.csv
```

## Serial interface

The board uses 115200 baud, 8-N-1. Its UART receive pin is C4 and its
transmit pin is D4. [Digilent reference manual, Figure 6.1](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf)

| Direction | Bytes |
|---|---|
| Laptop to FPGA | ASCII `MSH1`, M/K/N as one unsigned byte each, then a little-endian uint16 command count |
| FPGA to laptop | `A6` after C banks are cleared |
| Laptop to FPGA | All K×N signed INT8 B values in row-major order, followed by three-byte commands and a little-endian CRC-16 |
| FPGA to laptop | `A7`, a little-endian uint16 committed-update count, M×N little-endian INT32 values in row-major order, then a little-endian CRC-16 |

Each little-endian command holds signed A value in bits 7:0, row i in
12:8, A column k in 17:13, output pair index in 21:18 and zeros in 23:22.
The row parity selects the group. Pair t selects columns 2t and 2t+1. The
odd lane is disabled when 2t+1 is outside N. Input CRC-16/CCITT uses initial
value `FFFF` and covers dimensions, command count, B and commands. The
response CRC covers the committed-update count and C. The sample needs about
1.46 seconds of serial wire time. The Python duration includes transfers.

## Rebuild and verification

Run the build and simulation scripts from `host_scheduled`.

```powershell
.\build_host.ps1
.\simulate_host.ps1
```

Both scripts default to Vivado 2018.2 and accept `-VivadoRoot`.
The build targets `xc7a100tcsg324-1`. Vivado routed all 1,354 routable nets
with worst setup slack +10.670 ns and worst hold slack +0.105 ns at 50 MHz.
It used four DSPs and six RAMB18s, with zero DRC errors and four DSP input
pipelining warnings. Reports are in `build/vivado`.

The Python host matched the bundled result against a separate serial protocol
model and passed tests for signed values, odd output width, an all-zero A,
and the largest supported job. XSim parsed and elaborated the design and
testbench. The installed XSim C compiler could not launch in the current
Windows environment, so the RTL UART testbench still needs a successful run.
A live USB-UART test on the board is also pending.
