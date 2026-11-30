# MISAM Design 1 architecture for Nexys A7-100T

INT8 parallel revision • 22 October 2026 • Undergraduate Electrical Engineering final-year project (FYP)

Target: the Digilent Nexys A7-100T field-programmable gate array (FPGA) board.

This revision selects **32×32 matrix capacity, signed 8-bit inputs and two processing element groups with two PEs each**. It replaces the earlier single-PE FP32 proposal. The scope remains architecture only.

## 1. Design 1 in simple words

**Confirmed from the attached [MISAM paper](../misam.pdf), Section 3.2.1, Table 1 and Figure 5 (PDF page 5; printed page 828), plus Figure 6 and the scheduling discussion on PDF pages 5–6:** Design 1 uses sparse A, uncompressed B, host-generated column scheduling, processing element groups (PEGs), input first-in, first-out queues (FIFOs), B buffering and accumulator groups (ACCGs). Each A[i,k] selects B row k and contributes a row product:

**C[i,j] ← C[i,j] + A[i,k] × B[k,j], across all active output columns j.**

The paper specifies sixteen PEGs, four processing elements (PEs) per PEG, sixteen ACCGs and four accumulators (ACCs) per ACCG. B uses block random-access memory (BRAM); accumulated results use UltraRAM. Partial results travel as eight-element vectors. The paper uses 32-bit floating point (FP32) and high-bandwidth memory (HBM) channels.

**Our numerical adaptation:** A and B use signed 8-bit integers (INT8); products use signed 16-bit integers (INT16); sums and C use signed 32-bit integers (INT32). The row-product dataflow and host column scheduling are retained. This does not reproduce the paper's FP32 numerical behavior.

In this document, **Paper** identifies explicit paper statements, **Inference** identifies an interpretation of incomplete detail, and **Recommendation** identifies our engineering choices. All baseline parameters below are recommendations.

## 2. The selected Nexys architecture and its parameters

Use **two PEGs, each with two multiplier PEs**, and **two ACCGs, each with two accumulator lanes**. Each output element has exactly one owner. The groups can run concurrently, including at different A column indices k.

| Parameter | Selected baseline |
|---|---|
| Operation | C = A × B, with C initialized to zero |
| Dimensions | A is M×K, B is K×N, C is M×N; 1 ≤ M,K,N ≤ 32; all three have 32×32 maximum capacity |
| Sparse-A limit | NNZ ≤ min(1,024, M×K); at most 512 records per PEG; NNZ means stored nonzeros |
| Parallelism | PEG0 and PEG1; two PEs per group; four multiplier lanes total |
| Accumulation | ACCG0 and ACCG1; two ACCs per group; four independent C banks |
| Arithmetic | Signed INT8 inputs; exact INT16 products; INT32 sums and output |
| A storage | A_0 and A_1: each 512×32-bit records; total 4 KiB |
| Schedule storage | Two 33×16-bit prefix-pointer lists in one dual-port memory; 132 useful bytes |
| B storage | B_even and B_odd: each 512×8 bits; total 1 KiB; no replication |
| A input FIFOs | One 8×32-bit FIFO per PEG |
| Partial-product FIFOs | One 8×32-bit FIFO per PE/ACC lane; four total |
| C storage | C_0_0, C_0_1, C_1_0, C_1_1: each 256×32 bits; total 4 KiB |
| Dependency rule | One outstanding update per lane; each PEG waits for its active pair's commits before issuing its next pair |
| Clock target | 50 MHz, generated from the board's 100 MHz source |
| External memory | Not needed; load a complete job into BRAM before computing |

KiB means 1,024 bytes; MiB means 1,048,576 bytes. One complete supported multiplication is resident at a time. Larger matrices and cross-job tile accumulation are outside the baseline.

### How four PEs share the work

Let g be the PEG number and l be the lane number, each either 0 or 1.

| Group/lane | Output elements it owns |
|---|---|
| PEG0 / PE_0_0 / ACC_0_0 | Even rows i, even columns j → C_0_0 |
| PEG0 / PE_0_1 / ACC_0_1 | Even rows i, odd columns j → C_0_1 |
| PEG1 / PE_1_0 / ACC_1_0 | Odd rows i, even columns j → C_1_0 |
| PEG1 / PE_1_1 / ACC_1_1 | Odd rows i, odd columns j → C_1_1 |

The host assigns each A entry to PEG **g = i mod 2**, retaining increasing column k order inside each group's stream. A PEG holds one A[i,k] and broadcasts its value to its two PEs. For pair index t, lane 0 handles j=2t and lane 1 handles j=2t+1. Each group independently advances through its A entries and column pairs. For odd N, the nonexistent last odd column is masked and generates no update.

This creates parallelism at two levels: two groups process different output rows, and two PEs within each group process different output columns. All four lanes may have an update in progress. There is **no global single-update lock**.

### Why INT8 inputs and INT32 output

[View Claude Conversation added by Abkhan]([https://claude.ai](https://claude.ai/share/0528a71a-b3a0-4251-9885-b42e7354f932))
INT8 represents −128…127. Each product fits exactly in INT16; for example, (−128)×(−128)=16,384. Each C element sums at most K=32 products, so:

**|C[i,j]| ≤ 32 × 128² = 524,288.**

INT32 safely covers every allowed input combination. Products are sign-extended from 16 to 32 bits before addition. Do not truncate products, partial sums or C back to 8 bits. No saturation or rounding is required for valid integer inputs.

Full-range INT16 inputs would need at least **37 signed bits** for C at K=32: 32×(−32,768)²=2³⁵, which exceeds a signed 36-bit maximum and a signed 32-bit maximum. INT8 plus INT32 C is therefore the selected simpler baseline. A later INT16 revision would require wider sums and memory words or explicit restrictions on operand range.

Integer data is computed exactly. Arbitrary fractional FP32 data cannot be represented directly. Scaling and rounding such data into INT8 changes the problem and introduces quantization error and possible range clipping; it is not an automatic format conversion inside this FPGA architecture. If externally prepared values use scales sA and sB, the integer output corresponds to scale sA×sB. Host conversion software is outside scope.

### Verified target hardware

The target field-programmable gate array (FPGA) is the **Artix-7 XC7A100T-1CSG324C** on Digilent's Nexys A7-100T.

| Resource | Available hardware |
|---|---|
| Logic | 15,850 slices; 63,400 lookup tables (LUTs); 126,800 flip-flops (FFs) |
| BRAM | 135×36 Kb = 4,860 Kb; alternatively 270×18 Kb; 607.5 KiB including parity capacity |
| Digital signal processing | 240 DSP48E1 slices; each supports a signed 25×18 multiplier |
| Clock | One 100 MHz oscillator, usable through a mixed-mode clock manager (MMCM) or phase-locked loop (PLL) |
| External memory | 128 MiB double data rate 2 (DDR2) memory, with a 16-bit interface requiring a controller and physical interface |

Device and board resources: [Digilent product specification](https://digilent.com/shop/nexys-a7-amd-artix-7-fpga-trainer-board-recommended-for-ece-curriculum/); LUT/FF derivation and BRAM organization: [AMD DS180 Table 4, page 3](https://docs.amd.com/api/khub/documents/2LByHkO~nSZXcei2D55fTg/content), with four LUTs and eight FFs per slice; clock and DDR2: [Digilent reference manual, Sections 3 and 5](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf); multiplier capability: [AMD UG479](https://docs.amd.com/v/u/en-US/ug479_7Series_DSP48E1).

The older Digilent manual incorrectly labels 1,188 Kb as block RAM; AMD identifies that figure as maximum distributed RAM, which uses LUT resources. Use 4,860 Kb BRAM, also listed on the current Digilent product page. Artix-7 has no HBM or UltraRAM.

## 3. Main block diagram

![Main architecture](01_main_architecture.png)

[Editable Graphviz source](01_main_architecture.dot) · [SVG](01_main_architecture.svg) · [PNG](01_main_architecture.png)

Solid blue arrows carry data, indices or stored metadata. Dashed orange arrows carry control, handshake or status. Memory blocks use a distinct fill. Collective captions show clock/reset and control fan-out without drawing a wire to every block.

## 4. Explanation of each block

| Block | Purpose, stored/calculated information and connections |
|---|---|
| **Input interface boundary** | Accepts the PC's prepared A_0/A_1 streams, dense B, pointer lists and M/K/N/NNZ counts. Routes accepted writes to the input memories and job registers. Reports readiness and load errors. This is a logical boundary, without a designed communication protocol. |
| **Sparse-A buffers A_0 and A_1** | Each holds 512 records: signed value a:8, global row i:5, column k:5 and reserved:14 bits, totaling 32 bits. Values and indices stay together. Each buffer feeds only its PEG's input FIFO, providing independent A access. |
| **Schedule metadata buffer** | Holds p_g[0…K] for each PEG, with up to 33 pointers per list. Column k occupies A_g addresses p_g[k]…p_g[k+1]−1. Each pointer is stored in 16 bits and has a value 0…512. One true-dual-port BRAM gives PEG0 and PEG1 separate read ports. |
| **Schedule execution/controller** | Contains global job-phase control and two independent PEG sequencers. Stores dimensions, pointer ranges, k/t counters, busy/commit masks, retired-entry counts and status. Controls prefetch, B addressing, pair issue, clearing and output. It executes the prepared host schedule and does not sort or optimize A. |
| **Dense-B buffer B_even / B_odd** | Stores all B entries, including zeros. Bank l stores columns with j mod 2=l at address 16k+floor(j/2). Each bank has two read ports: port A for PEG0 and port B for PEG1. Both PEGs can obtain their own even/odd B values simultaneously, even at different k. No B copies are required. |
| **Two PEG input FIFOs** | Each 8×32-bit FIFO decouples its A buffer from its PEG. A returned BRAM record must have reserved FIFO space. Empty/full conditions pause that group's consumer/producer. |
| **PEG0 and PEG1** | Each holds one A record shared by two PEs. The group selects j=2t and j=2t+1, issues the active pair, and waits for both active lanes to commit. It releases the A record only after all its output columns finish. The other PEG can continue independently. |
| **Four PEs** | PE_g_l multiplies signed A[i,k] by signed B[k,j] to produce an exact 16-bit product. Its destination tag is global (i,j). Each PE feeds its own partial-product FIFO and performs no local reduction. |
| **Four partial-product FIFOs** | Each stores eight 32-bit tokens: product:16, i:5, j:5 and reserved:6. Values and destination tags pass together from a PE to its dedicated ACC. The conservative issue rule means at most one outstanding token per lane in normal operation. |
| **ACCG0 / ACCG1 and four ACCs** | ACC_g_l reads its product token, sign-extends it to INT32, reads its private C bank, performs one signed 32-bit addition and writes the result. Address/data transaction registers retain the destination until the write commits. Each ACC returns commit to its PEG sequencer. |
| **Four partial-sum/output-C banks** | Each C_g_l holds 256 INT32 elements and has one permanent ACC owner during computation. Address is 16floor(i/2)+floor(j/2). The banks store running sums and final C in the same physical memories. No inter-PEG reduction or final C copy is needed. |
| **Output interface boundary** | After both PEGs drain, selects C bank (i mod 2,j mod 2), reads the matching local address and returns INT32 C in normal row order. Its 32-bit holding register retains each value until the PC accepts it. |
| **Clock/reset manager** | Uses the 100 MHz board source and an MMCM/global clock network for the 50 MHz target. All blocks share this clock domain. Reset deassertion is synchronized and operation waits for clock lock. Reset clears control/valid state; an explicit write sweep clears C. |

Input/output transfer occurs only when both source-valid and destination-ready are asserted. Any future transport or clock-domain crossing must present this contract; neither is designed here.

### Prepared schedule and widths

The PC supplies two streams with unique global A coordinates, assigned by row parity and ordered by increasing k. It supplies both prefix lists, NNZ_0 and NNZ_1, and the total NNZ=NNZ_0+NNZ_1. This is data preparation and scheduling outside the FPGA; no host application is supplied.

The controller validates dimensions, capacities, p_g[0]=0, monotonic pointers, p_g[K]=NNZ_g and the sum of group counts. When consuming a record, it checks row/column bounds, its PEG ownership and agreement with the scheduled k. Coordinate uniqueness is an external input requirement; the FPGA does not deduplicate. Empty columns have equal adjacent pointers and are skipped independently by each PEG.

**Inference:** separate column prefix lists are a concrete specialization of the paper's per-PEG consumption-pointer concept. Their bit encoding is our recommendation, not a format explicitly disclosed in MISAM.

Indices, addresses, dimension counts, pointers and counters are unsigned; only matrix values, products and sums are signed. Indices i/k/j need 5 bits; dimension counts M/K/N need 6 bits to include 32. A and B local addresses need 9 bits; C-bank addresses need 8. A per-PEG count or pointer endpoint needs 10 bits to include 512; total NNZ needs 11 bits to include 1,024. The two pointer lists occupy 66 words, requiring a 7-bit shared-memory address. A 16-bit global committed-update count includes the maximum NNZ×N=32,768. It increments by the number of lane commits accepted in that cycle, from zero to four.

### Execution, memory ports and dependencies

1. **Load and validate.** Initialize job status when accepting a new job. Load the complete A, B and metadata; proceed only after successful validation. Input stalls pause loading and only accepted data is counted. No loading overlaps computation.
2. **Clear.** Write INT32 zero to all 256 logical addresses in all four C banks simultaneously. This requires 256 write cycles, about 5.12 microseconds at the proposed 50 MHz, excluding transitions. Clear FIFO occupancy, active tokens and counters. Resetting a BRAM output does not clear its array.
3. **Run two schedules.** Both PEGs start their own k traversal. Each consumes exactly its pointer-defined A records for that column and expands every entry across all N output columns. A prefetch stays within that group's current column and available FIFO capacity. One PEG may advance to a later k while the other continues its earlier work.
4. **Issue a column pair.** A group launches its active lanes only when their operand/result paths can accept the pair. Each lane performs B read → INT8 multiply → product FIFO → C read → sign extension and INT32 add → C write → commit. Invalid j≥N is masked. Tags advance with accepted data and result-valid events, not guessed pipeline delays.
5. **Wait locally.** Each lane allows one update outstanding until its write edge has completed. Latch each lane's commit in the group's completion mask, so commits need not arrive in the same cycle. The group's next pair starts no earlier than the following edge after all active commits. This prevents stale C reads even for repeated updates to the same element. The other PEG remains independent: up to four scalar transactions can be in flight globally.
6. **Complete and read back.** Require both schedules finished, NNZ A records retired, exactly NNZ×N commits, all FIFOs empty, and no pending BRAM response or arithmetic transaction. Then expose C for row-order readback. NNZ=0 still clears C and completes with zero updates. Output stalls hold the current value; a new job waits until results are released.

**Why ports suffice:** each B bank supplies at most two simultaneous reads, one per PEG, matching its two read-capable ports. Simultaneous reads of the same address are harmless. Each C bank serves just one lane and needs one read and one write at different transaction stages. The two schedule-memory ports serve one PEG each; adjacent pointers are read in successive cycles. A memories and FIFOs are private per group. Loading, clearing, computation and result readback own their memories in separate job phases.

**Stalls and errors:** reserve capacity before requesting synchronous BRAM data, retain returned values until accepted, stop producers on full FIFOs and stop consumers on empty FIFOs. A stalled lane delays its PEG's next pair, while the other PEG may continue. Malformed data/metadata sets a job error: stop issue, drain or discard outstanding tokens and publish error status without a successful C result. A released failed job or reset requires a fresh load and clear before the next run. Valid INT8 jobs do not overflow INT32 sums under the stated limits.

## 5. PE and accumulation diagram

![PE and accumulation](02_pe_accumulation.png)

[Editable Graphviz source](02_pe_accumulation.dot) · [SVG](02_pe_accumulation.svg) · [PNG](02_pe_accumulation.png)

The detailed paths use the same ownership rule as the main diagram. A value is reused by both PEs in its PEG. Each lane sends a product and destination tag to its own ACC and C bank. The memory banking supplies parallel access; merely duplicating multipliers without these ports would not create useful parallelism.

## 6. Worked dataflow example

Use M=K=N=4 and NNZ=5. This small example activates both PEGs and both lanes and includes a repeated C update and a negative output.

| A row | k=0 | k=1 | k=2 | k=3 |
|---|---:|---:|---:|---:|
| i=0 | 2 | 0 | 3 | 0 |
| i=1 | 0 | 4 | 0 | 0 |
| i=2 | 5 | 0 | 0 | 0 |
| i=3 | 0 | 0 | 0 | 6 |

| B row | j=0 | j=1 | j=2 | j=3 |
|---|---:|---:|---:|---:|
| k=0 | 1 | 2 | 3 | 4 |
| k=1 | 3 | 4 | 5 | 6 |
| k=2 | 5 | 6 | 7 | 8 |
| k=3 | 2 | 1 | 0 | −1 |

The prepared records use tuple order (i,k,a):

| Group | A-buffer records in order | Prefix pointers p_g[0…4] |
|---|---|---|
| PEG0, even i | q0=(0,0,2), q1=(2,0,5), q2=(0,2,3) | [0,2,2,3,3] |
| PEG1, odd i | r0=(1,1,4), r1=(3,3,6) | [0,0,1,1,2] |

After C clearing, PEG0 can process q0 at k=0 while PEG1 processes r0 at k=1. The B banks' separate PEG read ports permit this concurrency. For pair t=0, four PEs can multiply **2×1, 2×2, 4×3 and 4×4** concurrently, yielding **2,4,12,16** in four different C banks. At t=1 the corresponding products are **6,8,20,24**. Each pair still observes its local write-commit barrier.

| Entry | Complete row-product contribution | Destination |
|---|---|---|
| q0 | 2×[1,2,3,4] = [2,4,6,8] | C row 0 |
| q1 | 5×[1,2,3,4] = [5,10,15,20] | C row 2 |
| q2 | 3×[5,6,7,8] = [15,18,21,24] | Add to existing C row 0 |
| r0 | 4×[3,4,5,6] = [12,16,20,24] | C row 1 |
| r1 | 6×[2,1,0,−1] = [12,6,0,−6] | C row 3 |

For q2,j=0: A_0 and its input FIFO provide a=3,i=0,k=2. B_even address 16×2+0=32 supplies 5. PE_0_0 produces INT16 15; its FIFO carries product 15 with tag (0,0). ACC_0_0 reads C_0_0 address 0 as 2, sign-extends 15, adds 2+15 and commits INT32 17. Simultaneously, lane 1 may update C_0_1 from 4 to 22. Both must commit before PEG0 advances to the next pair.

![Worked dataflow](03_worked_dataflow.png)

[Editable Graphviz source](03_worked_dataflow.dot) · [SVG](03_worked_dataflow.svg) · [PNG](03_worked_dataflow.png)

The final C rows are **[17,22,27,32], [12,16,20,24], [5,10,15,20], [12,6,0,−6]**. Five retired A entries produce **20 committed scalar updates**: twelve for PEG0 and eight for PEG1. Output readback interleaves the four banks into ordinary row order; it does not sum banks together.

## 7. Changes from the paper

| Paper Design 1 | Selected Nexys adaptation and effect |
|---|---|
| FP32 arithmetic | INT8 inputs, INT16 products, INT32 sums; exact for the specified integer problem, with reduced input range and no native fractional representation |
| 16 PEGs×4 PEs; 16 ACCGs×4 ACCs | 2 PEGs×2 PEs; 2 ACCGs×2 ACCs; modest explicit parallelism |
| Host column schedule and per-PEG pointer lists | Retained; host partitions A by row parity and supplies a column list for each PEG |
| Input FIFOs and A registers | Retained; one FIFO and one active A record per PEG |
| B buffering and downstream forwarding | Two shared B banks, each with one read port per PEG; direct distribution allows independent group progress |
| Eight-element partial-result vectors | Tagged scalar products in four lanes; each group handles two output columns per pair |
| PE/ACCG accumulation split | PEs multiply only; dedicated ACCs perform all C reductions |
| UltraRAM and HBM channels | Private BRAM C banks and resident BRAM inputs, with logical input/output boundaries |
| Large tiled matrices | Whole jobs bounded to 32×32 capacity; no external DDR2 or tile-merging machinery |
| Dependency-aware interleaving | A conservative commit barrier per PEG pair; four lanes remain independently owned and groups run concurrently |

**Paper ambiguities:** its statement that eight A elements fit into one 64-bit word cannot include eight FP32 values and their indices. Its pointer encoding, FIFO sizes, exact vector reduction stages, banking and accumulator hazard handling are insufficiently specified for direct implementation. Figure 6's two-cycle dependency distance is illustrative. Our formats, row/lane ownership, memory banking and waiting rules are explicit recommendations rather than invented paper details.

## 8. Resource feasibility and remaining uncertainties

### Memory allocation, banking and replication

AMD documents RAMB18 support for up to 1,024×18 true-dual-port memory and 512×36 simple-dual-port memory in [UG953, RAMB18E1](https://docs.amd.com/r/2023.1-English/ug953-vivado-7series-libraries/RAMB18E1). True dual port lets both PEGs read B; simple dual port provides a read port and a write port for the wider A/C words. The allocation below includes independently accessible banks, rather than counting bytes alone.

| Storage | Useful payload | BRAM allocation and access |
|---|---:|---|
| A_0 and A_1 | 2×512×32 = 32,768 bits = 4 KiB | 2 RAMB18; each uses 512×36 simple-dual-port mode, with 32 useful bits |
| B_even and B_odd | 2×512×8 = 8,192 bits = 1 KiB | 2 RAMB18; each uses 2,048×9 true-dual-port mode, with 512 active addresses and 8 useful bits |
| Four C banks | 4×256×32 = 32,768 bits = 4 KiB | 4 RAMB18; each uses 512×36 simple-dual-port mode, with 256 active addresses and 32 useful bits |
| Two prefix lists | 2×33×16 = 1,056 bits = 132 bytes | 1 RAMB18 in 1,024×18 true-dual-port mode; 66 active words; one read port per PEG |
| A FIFOs and product FIFOs | 2×8×32 + 4×8×32 = 1,536 bits | Register storage; 192 useful bytes; no BRAM allocation |
| Control/transaction storage | Dimensions, counters, tags, commit masks, active A records and output hold | Allow up to 4,096 FFs including FIFO storage, excluding DSP-internal registers; a planning allowance, not a measured total |

Total useful A/B/C/pointer storage is **9,348 bytes**. Nine RAMB18 blocks allocate 9×18×1,024 bits = **20.25 KiB**, or **4.5 RAMB36 equivalents**. This budget conservatively reserves **nine complete 36 Kb sites out of 135, about 6.7%**, allowing each half-block's partner to remain unused. The reservation is **40.5 KiB**. Pairing independent halves may reduce occupied sites later, but feasibility does not depend on that packing. No hidden B replication or second C buffer is assumed.

Smaller input words reduce payload bytes. Parallel memory ports still require multiple physical banks, so BRAM allocation does not fall in direct proportion to input bit width.

### Arithmetic, control and bandwidth

| Item | Assessment / assumption |
|---|---|
| Multipliers | Four signed 8×8 units. Each fits within one DSP48E1's signed 25×18 multiplier capability: plan 4 DSPs; reserve 8/240 = 3.3% for mapping margin. This is not a synthesis result. See [AMD UG479](https://docs.amd.com/v/u/en-US/ug479_7Series_DSP48E1). |
| Adders | Four 32-bit signed adders in LUT/carry logic, plus sign extension; no floating-point arithmetic units |
| Control overhead | One global job controller, two PEG sequencers, FIFO controls, address logic, commit masks and a four-bank output selector. No exact LUT/FF utilization is claimed. |
| B bandwidth | Two reads per bank when both PEGs issue a pair together, exactly matching two ports; no additional read port or replication needed |
| A/schedule bandwidth | One A stream per PEG; one schedule read port per PEG; adjacent pointers may be read sequentially |
| C bandwidth | Each of four private banks serves one read and one write per scalar update, at different stages; no multiwriter arbitration |
| Clock | One MMCM/global clock domain; 50 MHz target, with no achieved timing claim |
| Work | At most 1,024×32 = 32,768 committed scalar updates. For N=32 each A entry needs 16 paired-column transactions in its PEG. |
| External memory | DDR2 is unnecessary because the complete supported job fits comfortably in BRAM |

**Parallelism is not a guaranteed fourfold speedup.** A group with NNZ_g records executes NNZ_g×ceil(N/2) column pairs. The slower group's work determines the compute critical path; arithmetic/memory latency, stalls and control add time. Row-parity partitioning can leave one PEG much busier than the other. Odd or very small N can leave a lane idle. Four concurrent lanes are the architectural capability; measured throughput and speedup require later implementation.

Remaining uncertainties are actual DSP/BRAM inference and packing, LUT/FF use, chosen arithmetic/register latencies, routing and the external transport's eventual throughput. Correctness also depends on unique externally prepared A coordinates and the stated integer range. The paper does not supply a complete interface or schedule format to reproduce unchanged.

**This is an architecture-level feasibility assessment. Final resource fit and timing must be confirmed after RTL implementation in Vivado.**

This folder contains the architecture document and three diagrams, each in editable Graphviz DOT, SVG and PNG. No register-transfer level (RTL) design, testbench, project, constraint or host/protocol implementation is supplied.
