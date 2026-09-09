# MISAM Paper Analysis and Nexys A7-100T FYP Plan

Prepared 8 September 2026 for a three-member Electrical Engineering FYP team.

**Conclusion:** A reduced MISAM-inspired prototype is a practical FYP direction for the Nexys A7-100T. The paper's U55C implementation cannot be ported unchanged. Preserve learned configuration selection and measured switching-cost decisions; redesign memory, parallelism, interfaces, constraints, and the performance model. Feasibility of the proposed RTL remains subject to simulation, synthesis, timing closure, and board testing.

## 1. Reference and evidence boundaries

The primary reference is **Sanjali Yadav, Amirmahdi Namjoo, and Bahar Asgari, “Misam: Machine Learning Assisted Dataflow Selection in Accelerators for Sparse Matrix Multiplication,” MICRO 2025**, DOI [10.1145/3725843.3756126](https://doi.org/10.1145/3725843.3756126). The local source is [misam.pdf](E:/FYP/misam.pdf), 15 PDF pages: technical content on pages 1–12, references on pages 13–15. Page references below use PDF page numbers, not proceedings pages 824–838.

The other PDF, `2109.11081v2.pdf`, is **Sextans: A Streaming Accelerator for General-Purpose Sparse-Matrix Dense-Matrix Multiplication**. Its title was checked; this report analyzes MISAM, not a full second review of Sextans. MISAM cites Sextans as a foundation for Design 1. “Misam” is also identified as a star in Perseus in the paper's page-2 footnote; do not invent an acronym expansion.

Evidence labels used throughout:

- **Paper:** explicitly reported by the authors; not independently reproduced here.
- **Verified hardware/tool fact:** checked against the linked official documentation.
- **Inference:** a reasoned interpretation or calculation, with its assumptions stated.
- **Recommendation:** a proposed choice for your FYP, not an author specification or an already accepted team decision.

No RTL, trained model, simulator, or experimental logs were supplied in the current FYP folder. This analysis does not establish that the authors' artifacts are unavailable elsewhere. No Vivado build, simulation, physical programming, or power measurement was performed for this report.

## 2. Objective and underlying theory

**Paper, §§1–2:** MISAM addresses variability in sparse matrix multiplication. A fixed accelerator can perform well for one sparsity pattern and poorly for another. Supporting every execution strategy simultaneously also consumes resources that can sit idle. MISAM combines specialized implementations with a small learned selector and an engine that decides whether changing implementations will save time.

For A of size M×K and B of size K×N:

`C[i,j] = sum over k of A[i,k] * B[k,j]`

Sparse matrices contain many zero entries. Multiplications involving zeros can be skipped, but finding useful values introduces indices, pointer lookups, irregular memory accesses, and scheduling overhead. Therefore, fewer arithmetic operations do not automatically mean lower latency.

Use precise terminology:

- **SpMM:** sparse A multiplied by dense B.
- **SpGEMM:** sparse matrix–matrix multiplication, with both operands potentially sparse.
- **Density:** `nnz / (rows * columns)`; **sparsity:** `1 - density`.
- **nnz:** number of stored nonzero entries after removing explicit zeros and consolidating duplicates.
- **CSR:** nonzero values, column indices, and row pointers. Row i occupies positions `row_ptr[i]` through `row_ptr[i+1]-1`.
- **CSC:** the corresponding column-oriented organization.
- **COO:** coordinate entries carrying row, column, and value.
- **Tile:** a bounded submatrix or work partition used to fit local storage.
- **PE / PEG / ACCG:** processing element, group of processing elements, and accumulator group.
- **Dataflow:** the order and mapping of operations and data movement. MISAM broadens this term to include supporting hardware configurations.

The paper introduces three mathematical dataflows in Figure 2:

| Dataflow | Operation order | Advantage | Main difficulty |
|---|---|---|---|
| Inner product | A row × B column | Direct accumulation of one C element | Matching sparse indices and repeatedly accessing B columns |
| Outer product | A column × B row | Strong input reuse | Many partial outputs need storage and merging |
| Row-wise product | Each A nonzero scales its corresponding B row | Reuses an output row and avoids inner-product intersection | Irregular B-row access and uneven work |

**Critical distinction:** MISAM's four FPGA designs are not four separate versions of these three mathematical algorithms. Designs 1–3 use uncompressed B with different resource allocations or schedules; Design 4 adds compressed B. Section 3.2 describes Design 1 as row-wise, despite its relationship to the outer-product-like Sextans discussed in §2.2.

For intuition, let an A row be `[0, 2, 0, 3]`. Its output row is `2*B[1,:] + 3*B[3,:]`. A dense-B engine visits all columns of those B rows; a sparse-B engine visits only stored nonzeros. Both must produce the same mathematical output.

## 3. Proposed system and architecture in the paper

**Paper, Figure 7 and §§3.1–3.3:** The host extracts features, selects an implementation, evaluates switching cost, schedules and packs data, and sends it to the FPGA. The FPGA performs arithmetic and returns results. The decision tree runs on the host CPU; FPGA-resident inference is future work.

```mermaid
flowchart LR
    A[Input matrices A and B] --> F[Host feature extraction]
    F --> M[Decision tree selects design]
    M --> R[Latency prediction and switching-cost decision]
    A --> S[Host tiling, scheduling, and packing]
    R --> B[Keep current bitstream or load another]
    B --> X[FPGA streaming computation]
    S --> X
    X --> C[Results returned to host]
```

**Paper, Figure 5:** A entries stream from HBM through FIFOs into PEGs. B tiles are buffered in BRAM and forwarded between PEGs. PEs multiply values, then send partial results to accumulator groups. UltraRAM stores accumulation data and, in Design 4, mapping metadata. Results are written to HBM output channels. Scheduling metadata is generated on the host.

### Four design choices

The following reproduces the parameters of Table 1; PE totals are calculated from four PEs per PEG.

| Property | Design 1 | Design 2 | Design 3 | Design 4 |
|---|---:|---:|---:|---:|
| A channels | 8 | 12 | 12 | 8 |
| B channels | 4 | 4 | 4 | 8 |
| C channels | 8 | 12 | 12 | 4 |
| PEGs / total PEs | 16 / 64 | 24 / 96 | 24 / 96 | 16 / 64 |
| Accumulator groups | 16 | 24 | 24 | 16 |
| A scheduling traversal | Column | Column | Row | Column |
| B representation | Uncompressed | Uncompressed | Uncompressed | Compressed |

- **Design 1:** Fewer PEs can make sparse workloads easier to balance: more independent rows per PE can fill dependency stalls.
- **Design 2:** More channels and PEs favor larger workloads with enough useful work to exploit the extra resources.
- **Design 3:** Shares Design 2's bitstream. Host traversal and PE assignment change; §3.2.3 describes column-index modulo PE-count mapping. It can help irregular workloads.
- **Design 4:** Stores sparse B entries with metadata. Pointer lists and local mappings identify which buffered B entries correspond to each A column index. It trades metadata and decoding cost for avoiding dense B storage and processing.

**Paper, Figure 6:** The illustrative schedules yield totals of 6/8/8 cycles for one matrix, 22/16/18 for another, and 17/18/14 for a third. These are small teaching examples with assumed read/broadcast/dependency costs, not board timing requirements.

**Inference:** D2↔D3 selection requires no FPGA programming, because they share a bitstream. Host schedule preparation and data movement can still cost time. Similarly, the table's HBM channel counts are memory-system allocations, not GPIO counts.

### Learned selection and cost-aware switching

**Paper, §3.1:** Candidate features include operand dimensions and sparsity, row/column nonzero averages and variance, tile density/counts, and maximum-to-average row/column lengths. B's one-dimensional tile density is especially influential; B's row count and A's imbalance also matter.

The authors report a 6 KB decision tree, inverse-frequency class weighting, a 70/30 split, 10-fold cross-validation, and approximately 90% selection accuracy. Section 5.5 describes a final pruned model using four features and custom unrolled host inference. Exact exported thresholds and a complete executable model are not supplied by the PDF.

**Paper, §3.3:** A secondary model predicts latency. The engine considers the currently loaded design and empirically measured reprogramming time. It describes a 20% threshold: switch only when overhead is less than 20% of expected gain. Its wording does not define a complete mathematical policy, so implementation needs an explicit definition.

**Recommended policy, not an equation quoted from the paper:** For a known batch of R jobs, switch from c to d only when:

`R * predicted_job_time(c) > switch_cost(c,d) + R * predicted_job_time(d) + safety_margin`

Include design-dependent formatting, transfer, and initialization in job time; include programming, reset/reconnection, and any state restoration in switch cost without double counting. Evaluate variable batches by summing individual predicted times. Switching within the same bitstream sets only the programming component to zero.

**Illustration only:** If programming takes 5 seconds and the new design saves 1 ms per job, more than 5,000 jobs are required just to recover programming cost. A literal `overhead < 0.2 * compute_gain` rule would require more than 25,000 such jobs. These are arithmetic examples, not measured MISAM-on-Nexys results.

## 4. Experimental methodology and reported results

**Paper, §§4–5:** The authors prototype on Alveo U55C and use TAPA and RapidStream. Their per-design simulators use profiling and HLS synthesis reports to model memory, computation, pipeline, and output costs. Therefore, the evaluation includes hardware-backed modeling; do not describe every dataset entry as a directly measured FPGA execution.

The selection dataset contains 6,219 matrices; latency prediction uses 19,000. Sources include SuiteSparse and deep-learning-derived matrices, including pruned network layers. Comparisons use Intel MKL on Core i9-11980HK with 32 GB RAM, cuSPARSE on RTX A6000 with 48 GB memory, and Trapezoid's cycle-accurate simulator. These comparator systems are not prerequisites for your first prototype.

### Hardware estimates from Table 2

| Design | LUT | FF | BRAM | URAM | DSP | Frequency reported |
|---|---:|---:|---:|---:|---:|---:|
| D1 | 33.20% | 23.61% | 60.71% | 26.67% | 29.00% | 284.02 MHz |
| D2/D3 | 43.03% | 30.35% | 48.02% | 40.00% | 30.68% | 290.3 MHz |
| D4 | 30.53% | 21.15% | 24.21% | 30.00% | 20.49% | 287.4 MHz |

These percentages are relative to the U55C setup. They cannot be applied to the Nexys resource totals to predict fit.

### Main reported outcomes

| Finding | Reported value | Interpretation |
|---|---|---|
| Selector accuracy | About 90% | Workload/design-specific, not guaranteed after porting |
| Latency predictor | MAE 0.344; R² 0.978 | MAE unit/scale is unclear; R² is not classification accuracy |
| Switching benefit | Up to 10.76×; 2.74× geometric mean where switching occurs | Depends on current design, workload size, and switching overhead |
| Host decision inference | 0.002 ms selector + 0.005 ms engine | Custom host inference, averaged over 1,800 cases |
| Feature preprocessing | Approximately 2% | Paper's workloads/platform, not a Nexys budget |
| U55C full reprogramming | Approximately 3–4 seconds | Measured in the authors' environment |
| Small partial regions | Several hundred milliseconds | Exploratory; not developed into the principal approach |
| Trapezoid adaptation, §6.3 | 92% accuracy; up to 15.8× | Separate experiment from the U55C design selector |

The performance gains stated in §5.3 are category-specific averages:

| Workload category | Versus CPU | Versus GPU | Versus Trapezoid |
|---|---:|---:|---:|
| HS×HS | 5.50× | 1.37× | Not stated numerically here |
| HS×MS | 15.33× | 4.48× | 3.23× |
| MS×MS | 20.27× | 11.26× | 1.01× |
| HS×D | Not stated numerically here | Not stated numerically here | 5.84× |

Do not present the headline 15.33×, 4.48×, or 3.23× as universal speedups across every workload or as expected FYP results.

For energy, §5.4 reports CPU-relative gains of 14.94×, 47.24×, 33.96×, 6.08×, and 5.51× for HS×HS, MS×MS, HS×MS, HS×D, and MS×D respectively. GPU-relative ratios are 8.21×, 43.07×, 39.86×, 0.47×, and 0.27×. Ratios below one mean MISAM loses under that definition. Figure 11 conflicts with some of the prose/legend assignments; treat these as the prose's reported figures pending clarification.

Energy is estimated using monitored power and execution time: xbutil for FPGA, RAPL/PowerCap for CPU, and NVML for GPU. Trapezoid energy is unavailable. These measurements do not establish a general rule that every FPGA implementation is more energy-efficient than every GPU.

## 5. Limitations, ambiguities, and verification findings

The central contribution is useful, but the PDF is not a complete reproduction package.

1. **Platform dependence:** Learned winners and latency estimates depend on bandwidth, buffer sizes, arithmetic, and schedules. The Nexys implementation needs new profiling and retraining.
2. **Reprogramming overhead:** The paper itself finds tile-level switching unattractive on U55C. Smaller Nexys matrices can make this problem more severe relative to useful work.
3. **Workload-count inconsistency:** §4 states 116 standalone workloads, but its listed counts sum to `15+38+12+36+12 = 113`. Table 3 lists 16 HS matrices while several category descriptions refer to 12. The evaluated subset needs clarification.
4. **Accuracy accounting:** Table 5 contains 1,244 cases and 1,139 diagonal entries, giving **91.56%** when calculated directly. This may reflect a different subset from the reported approximately 90% cross-validation result; the relation is not fully explained.
5. **Packing ambiguity:** §3.2.1 says eight A elements are packed into a 64-bit word, but §3.2.4 describes 64-bit sparse entries and eight entries per read. **Inference:** eight 64-bit entries in a 512-bit transfer is consistent with sixteen FP32 values, but the actual bus/field definitions must be verified from source before reuse.
6. **Model details:** Exact thresholds, feature formulas/tile conventions, secondary model specification, and latency MAE units are insufficiently specified for exact reconstruction. The stated 97% engine accuracy should not be equated to R²=0.978.
7. **Label inconsistencies:** Figure 8 labels its last case `cg14-cg14`, while the discussion calls it `cg15`. The introduction says 90% for the Trapezoid application, while §6.3 gives 92%. Figure 11's dense-workload curves appear inconsistent with §5.4's CPU/GPU attribution. Preserve these distinctions in a literature review.
8. **Tiling correctness needs explicit treatment:** The paper states that its streaming tiles avoid host partial reduction. This is not true for arbitrary partitions along K. In general, `C_tile = sum_k_tiles A_tile * B_tile`. Your implementation must preserve and sum those partial results.
9. **Generalization and evaluation boundaries:** Dimensions can correlate with dataset origin. Related tiles or layers appearing in both training and test sets could exaggerate generalization; the PDF does not establish a grouping policy. Reconfiguration and all transfers are not separately itemized in every comparison figure.
10. **Future capabilities:** FPGA-resident inference, fine-grained partial reconfiguration, and multi-tenant use are not all fully demonstrated end-to-end systems. Resource-based instance estimates do not prove legal floorplanning, routing, or shared-memory performance. Independently generated full bitstreams cannot simply be loaded side by side.

## 6. Verified Nexys A7-100T differences

Official sources establish the following target characteristics. AMD's device datasheet resolves a memory error in the older Digilent manual.

| Item | Paper's platform | Nexys A7-100T | Required response |
|---|---|---|---|
| Device | Alveo U55C, UltraScale+ XCU55C | Artix-7 XC7A100T-1CSG324C | Rebuild all hardware for the exact target part |
| Logic | Large U55C fabric | 63,400 LUTs; 126,800 FFs | Begin with a small engine and measure fit |
| DSPs | U55C has 9,024 device DSP slices | 240 DSP48E1 slices | Reduce arithmetic parallelism; re-evaluate numeric precision |
| On-chip memory | BRAM and UltraRAM | 135 × 36 Kb BRAM blocks; 4,860 Kb total; no UltraRAM | Replace URAM storage with BRAM and smaller tiles |
| External memory | 16 GB HBM, 32 channels | 128 MiB DDR2, single 16-bit interface | Replace channelized HBM access with staged buffers and, later, MIG |
| Host data path | PCIe/Alveo software stack | Board USB-UART and USB-JTAG | Create a host protocol; use JTAG for bitstream loading |
| Clock | Reported designs around 284–290 MHz | 100 MHz board oscillator | Generate a suitable core clock and establish timing closure |
| Constraints | U55C platform constraints | Nexys-specific pins and electrical standards | Use Digilent's Nexys A7-100T master XDC |

Sources: [Digilent board specifications](https://digilent.com/shop/nexys-a7-amd-artix-7-fpga-trainer-board-recommended-for-ece-curriculum/), [AMD DS180, Table 4](https://docs.amd.com/api/khub/documents/2LByHkO~nSZXcei2D55fTg/content), [AMD U55C features](https://docs.amd.com/r/en-US/ug1469-alveo-u55c/Card-Features), and [AMD U55C specifications](https://www.amd.com/ja/products/accelerators/alveo/u55c/a-u55c-p00g-pq-g.html).

**Verified correction:** The 2019 Digilent manual labels 1,188 Kb as BRAM. AMD DS180 identifies 1,188 Kb as maximum distributed RAM and **4,860 Kb as BRAM**. The latter is 607.5 KiB of raw bit capacity, including parity capacity; usable data storage depends on legal block widths, banking, and replication. LUT RAM and BRAM are distinct resources, not two names for one pool. [Digilent manual](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf), [AMD DS180](https://docs.amd.com/api/khub/documents/2LByHkO~nSZXcei2D55fTg/content).

The manual recommends a 650 Mb/s per-pin DDR2 configuration. **Calculated raw peak:** `650 million transfers/s × 16 bits / 8 = 1.30 GB/s`, before refresh, commands, and arbitration. U55C advertises 460 GB/s HBM bandwidth. These are interface peaks, not application measurements; their ratio must not be used as a direct speedup forecast. [Digilent memory settings](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf), [AMD U55C specifications](https://www.amd.com/ja/products/accelerators/alveo/u55c/a-u55c-p00g-pq-g.html).

**Inference:** The loss of independent memory channels and UltraRAM matters at least as much as the lower PE budget. Copying 64–96 PEs and then lowering the clock does not solve the porting problem.

## 7. Reuse, modification, and redesign decisions

| Component | What can be reused | What must change |
|---|---|---|
| Mathematical operation | C=A×B and sparse skipping | Numeric bounds and output representation must be specified |
| Feature-based selection | Decision-tree approach and feature categories | Recompute features for your tiles; retrain thresholds and labels |
| Reconfiguration policy | Compare benefit against measured cost | Measure Nexys programming/recovery cost and define the policy explicitly |
| Scheduling | Dependency-aware interleaving and load-balance reasoning | Match actual PE count, BRAM ports, and pipeline latency |
| Local buffering | FIFOs, buffering, and tiled accumulation | Replace UltraRAM; introduce target-specific banking and capacities |
| D2/D3 relationship | Different schedules can share hardware | Design and profile schedules for the smaller engine |
| Memory interfaces | Streaming transactions as an abstract interface | Remove HBM channel assumptions and Alveo memory bindings |
| Software | Host preparation, inference, and orchestration roles | Replace XRT/OpenCL device control with a custom host link and Vivado programming |
| Hardware artifacts | Architectural inspiration | U55C bitstreams and physical constraints are incompatible |
| Published results | Literature-review evidence | Every Nexys result needs new measurements |

## 8. Recommended FYP architecture

All choices in this section are **recommendations**, not specifications copied from the paper.

### Minimum useful system

Implement two bounded configurations:

- **N-Dense:** CSR A and dense B, using a row-wise multiply-accumulate traversal.
- **N-Sparse:** CSR A and CSR B, traversing the stored B row selected by each A column index.

These preserve the dense-versus-compressed-B decision behind D1/D4. They are simplified new implementations, not exact replicas. Begin with one PE; explore two or four only after correctness and bandwidth are understood. A row/column scheduling alternative can follow as a third selection candidate if profiling shows a useful difference.

```mermaid
flowchart TB
    subgraph PC[Host PC]
        P[Matrix validation and packing] --> F[Features and trained decision tree]
        F --> R[Measured-cost switching policy]
        R --> H[Job controller and results checker]
    end
    subgraph FPGA[Nexys A7-100T]
        U[UART command and data interface] --> B[A/B BRAM buffers]
        B --> S[Row traversal and address generation]
        S --> E[One PE, later two or four]
        E --> C[BRAM output accumulator]
        C --> U
        S --> T[Cycle and stall counters]
        T --> U
    end
    H <-->|USB-UART| U
    R -->|USB-JTAG via Vivado: selected full bitstream| FPGA
```

In the diagram, JTAG programming happens between completed jobs/batches. It replaces the whole configured FPGA design; it is not concurrent with ordinary operation.

Recommended first capacity: `M,N <= 32`, `K <= 64`, with separate smaller 4×4 and 8×8 directed tests. Support rectangular matrices, empty rows, and fully zero inputs from the start. Define explicit limits for nnz, pointers, and packet lengths, and reject unsupported jobs visibly.

Start with **signed 16-bit integer values and 48-bit accumulators** for exact verification. This deliberately changes the paper's FP32 arithmetic. An input product requires up to 32 signed bits; accumulation requires additional headroom depending on K and value bounds. For the proposed K≤64 contract, 48 bits is conservative. Widen operands/results explicitly in RTL; do not rely on implicit expression sizing. If fixed-point scaling or FP32 is later required, document rounding, overflow, and numerical tolerance, and reprofile all configurations.

Use a dense C tile initially, even for sparse inputs: sparse multiplication can produce a dense output. Host-side compression of C may be added, but must be included in end-to-end timing when used. A dense output changes representation, not C=A×B; document that it omits a fully compressed-output pipeline.

### Memory and datapath feasibility

For the maximum initial shape, a rough logical storage calculation is:

- CSR A, at most 2,048 entries × 4 bytes for 16-bit index + 16-bit value: 8 KiB, plus row pointers.
- CSR B, at most 2,048 entries × 4 bytes: 8 KiB, plus row pointers; dense B needs 4 KiB.
- Dense C, 1,024 × 48 bits: 6 KiB.

That is roughly 22 KiB plus pointers in the sparse mode before FIFOs, duplicate buffers, and BRAM packing losses. It supports a plausible capacity argument, **not a synthesis result**. BRAM port count and accumulation conflicts can limit throughput long before total capacity is exhausted.

Use a simple read/modify/write accumulation sequence first. When pipelining, repeated updates to the same C address need stalling, forwarding, or an explicitly verified interleaving schedule. The paper's illustrative two-cycle dependency gap must not be hard-coded as a property of your new arithmetic pipeline. Add ready/valid flow control so a full FIFO or delayed memory response cannot drop work.

Recommended modules: `uart_rx.sv`, `uart_tx.sv`, `command_decoder.sv`, `matrix_buffer.sv`, `dense_b_engine.sv`, `sparse_b_engine.sv`, `mac_pe.sv`, `accumulator.sv`, `perf_counters.sv`, and `misam_top.sv`. Define shared interfaces before assigning implementation work.

### Clock, constraints, and DDR2

Use the board's 100 MHz input and initially generate a 50 MHz compute clock with Clocking Wizard if needed. Increase the compute target to 100 MHz only after implementation timing closes. These are design targets, not measured attainable frequencies.

The following **clock-only example** matches Digilent's master XDC and assumes the top-level port is named `CLK100MHZ`:

```tcl
set_property -dict { PACKAGE_PIN E3 IOSTANDARD LVCMOS33 } [get_ports CLK100MHZ]
create_clock -name sys_clk_pin -period 10.000 [get_ports CLK100MHZ]
```

It is not a complete project XDC. Use the actual board revision, top-level port directions, and corresponding UART/reset entries from the [official Nexys A7-100T master XDC](https://github.com/Digilent/digilent-xdc/blob/master/Nexys-A7-100T-Master.xdc). Generated clocks must reflect the clock IP, not an arbitrary constraint on a fabric-divided signal. Synchronize asynchronous UART inputs and reset release; avoid casually suppressing timing paths.

Keep DDR2 as a later capacity extension. Replace HBM with a MIG 7-series controller and an arbiter that stages A/B/C transfers through BRAM. Prove memory read/write behavior independently before connecting arithmetic. Wait for calibration completion; use the generated interface clock/reset and supported CDC structures when crossing domains. See [AMD UG586 calibration guidance](https://docs.amd.com/r/en-US/ug586_7Series_MIS/Calibration) and [Digilent's MIG board definition](https://github.com/Digilent/vivado-boards/blob/master/new/board_files/nexys-a7-100t/D.0/1.3/board.xml). Validate the fitted DDR2 component/revision before choosing the preset.

When tiling larger jobs along K, retain C partial sums across all contributing K tiles. Reconfigure only after completing and returning an independent output tile, or explicitly checkpoint and restore state. Never overwrite C for every inner-dimension tile.

### Reconfiguration alternatives

| Approach | Benefit | Limitation | Role in your plan |
|---|---|---|---|
| One bitstream with runtime modes | Quick integration; avoids programming between jobs | Both modes consume resources; does not demonstrate specialization through separate bitstreams | Initial integration baseline |
| Separate N-Dense/N-Sparse full bitstreams | Preserves MISAM's specialized-hardware concept | Whole-design restart; programming overhead | Recommended final experiment across batches |
| Dynamic Function eXchange | Can preserve a static interface and replace a region | Floorplanning, isolation, configuration transport, and verification add substantial work | Stretch goal only |

Artix-7 XC7A100T is listed in AMD's [DFX supported-device documentation](https://docs.amd.com/r/en-US/ug909-vivado-partial-reconfiguration/Supported-Devices). Support does not make it a ready-made board feature. It requires a designed static region, compatible reconfigurable modules, controlled interfaces, and a working programming path.

Digilent reports around five seconds for an uncompressed USB-JTAG configuration in its manual. Measure your own complete switching procedure; do not assume a smaller bitstream means negligible latency. After full reconfiguration, initialize buffers and reload inputs. Do not assume BRAM or external-memory contents remain valid. [Digilent configuration guidance](https://digilent.com/reference/_media/reference/programmable-logic/nexys-a7/nexys-a7_rm.pdf).

## 9. Training and experimental design for your implementation

The model must learn which **your implementations** execute fastest. Importing the paper's class labels would teach it the U55C's behavior.

1. Build a golden model and a reproducible workload generator with saved seeds. Include uniform, banded, block-structured, and deliberately uneven row distributions, plus traceable real-matrix subsets when ready.
2. Validate input shapes, bounds, duplicates, explicit zeros, and CSR pointers. Define whether the host canonicalizes duplicates and sorting; test that contract.
3. Run every feasible configuration on each input, checking results before accepting timing labels. Record arithmetic format, shape, nnz, features, configuration, clock, cycle count, and revision.
4. Start with several hundred valid workload pairs across multiple structures and densities; expand based on class coverage and learning curves. This is a proposed dataset size, not a guarantee of accuracy.
5. Split by original matrix/family before splitting its tiles or derived variants. Keep a final test group untouched. Group-aware splitting is supported by [scikit-learn GroupShuffleSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupShuffleSplit.html).
6. Train a small pruned decision tree; use class balancing where needed. Fix random seeds, tune depth on validation groups, and export a readable model. [scikit-learn DecisionTreeClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.tree.DecisionTreeClassifier.html) documents depth, class weighting, and pruning controls.
7. Build the timing model separately. Begin with measured cycles or a transparent fitted model; upgrade to a learned regressor only if validation justifies it. Feature extraction and inference remain on the PC initially.
8. Benchmark static N-Dense, static N-Sparse, a simple density heuristic, learned selection, learned selection plus switching cost, and an offline oracle that tries all candidates. An oracle is a comparison bound, not a runtime method.

Measure both classification quality and performance consequences:

- Accuracy, per-class recall, and confusion matrix.
- `regret = selected_execution_time / fastest_candidate_execution_time` for the same job and numeric contract.
- Kernel cycles, compute latency, useful products, idle cycles, and memory/accumulator stalls.
- End-to-end time including preparation, inference, transfers, switching, initialization, compute, and result retrieval. If stages overlap, measure wall time rather than blindly summing them.
- Bitstream-specific LUT/FF/BRAM/DSP usage, implemented clock, setup/hold timing, and DRC/CDC findings.
- Repeatability: multiple runs, sample count, median and spread, workload provenance, and exact version identifiers.

Preload inputs and count cycles inside the FPGA when reporting kernel latency. USB-UART is appropriate for loading small experiments but may dominate end-to-end latency. Disclose transfer time, including when deliberately amortized over repeated resident jobs. Avoid claiming superiority over optimized CPU/GPU libraries from a slow Python baseline.

If one design always wins on the tested scope, report that result and examine whether the candidate architectures provide a meaningful trade-off. Do not force artificial class labels or select test examples solely to make ML appear useful.

For power, Vivado reports are **estimates**. Physical energy requires a suitable measurement setup, a stated measurement boundary, and enough repeated execution to resolve the instrument's sampling limits. Do not treat xbutil as a Nexys board power interface or label estimated power as measured energy.

## 10. Tools and reproducible project organization

**Required:** Nexys A7-100T, a USB data cable, PC, Vivado with Artix-7 device support, XSim, Hardware Manager/cable drivers, SystemVerilog sources, and a Python host environment for matrix preparation, checks, ML, and serial communication. NumPy/SciPy, scikit-learn, and pyserial are practical host choices. Pin and record versions after a working environment is established. Use Git for team coordination when the repository is initialized.

**Recommended version policy:** Use the team's existing working lab version if suitable; otherwise Vivado 2025.2 ML Standard is a documented option supporting XC7A100T without a license requirement. AMD changed licensing from 2026.1: BASIC requires a free annual license, and feature availability is tier-dependent. Check the exact edition before committing to XSim/debug/DFX features. This report has not inspected your installed Vivado version. [AMD 2025.2 device support](https://docs.amd.com/r/2025.2-English/ug973-vivado-release-notes-install-license/Supported-Devices?contentId=AQCDGBAgcuPR5llQMp1Hgg), [AMD licensing FAQ](https://www.amd.com/en/products/software/adaptive-socs-and-fpgas/licensing-faq.html), [2026.1 feature tiers](https://docs.amd.com/r/en-US/ug973-vivado-release-notes-install-license/Feature-Availability-by-Subscription-Tier).

**Useful IP/tools:** Clocking Wizard, BRAM/FIFO IP or verified inferred memories, Integrated Logic Analyzer, and Vivado Tcl scripts. Add MIG only for DDR2; add DFX infrastructure only for the stretch milestone. TAPA, RapidStream, HLS, XRT, a GPU, and the paper's CPU are not required for the proposed handwritten RTL prototype.

Proposed directories, not all created by this report:

```text
rtl/           synthesizable SystemVerilog
tb/            self-checking testbenches and assertions
host/          packing, golden model, ML, and board control
constraints/   verified Nexys A7-100T XDC
scripts/       repeatable Vivado and simulation scripts
data/          small vectors and dataset manifests
reports/       measured CSV results and implementation reports
docs/          architecture, interfaces, decisions, and viva notes
```

Use nonblocking assignments for sequential state, explicit signed widths, named parameters for capacities, and consistent reset/handshake conventions. Preserve original papers. Keep generated build directories and large datasets out of ordinary source commits; retain scripts, manifests, and reports needed to reproduce results.

## 11. Three-member responsibilities

These are role proposals; assign names based on skills and interests. Every member owns verification and documentation of their work, and all should be able to explain the full system.

| Member | Primary ownership | Concrete outputs | Cross-review |
|---|---|---|---|
| 1: Arithmetic and memory datapath | N-Dense/N-Sparse RTL, PE, accumulation, BRAM banking, arithmetic bounds | Engine modules, unit tests, pipeline description, utilization improvements | Reviews host numeric model with Member 2 |
| 2: Algorithms and ML | Golden model, CSR packing, workloads/features, profiling dataset, selector and cost model | Python tools, reproducible datasets, trained tree, accuracy/regret analysis | Checks both engines' outputs independently |
| 3: FPGA integration and experiments | Top level, UART protocol, clock/reset/XDC, build scripts, timing, board runs, optional DDR2 | Board communication, bitstreams, timing/DRC reports, automated experiment logs | Reviews handshake/CDC with Member 1 |

During the first week, jointly freeze the job descriptor, numeric format, index widths, CSR rules, output layout, ready/valid behavior, reset behavior, performance counters, and error codes. Member 2 must not build a packet format independently of Members 1 and 3. Hold weekly integration demonstrations, cross-review changes, and keep an evidence-backed decision log.

## 12. Milestones and acceptance criteria

**Planning assumption:** Approximately 14 weeks, with basic digital-logic knowledge and regular access to a working board. This is an estimate, not a deadline inferred from your university calendar. Adjust it when the actual deadline and experience levels are known.

| Weeks | Milestone | Main owners | Gate and deliverable |
|---|---|---|---|
| 1 | Paper/specification and environment | All | Annotated paper, ambiguity log, board/part check, shared interface and numeric contract, tool versions |
| 2 | Golden model and board bring-up | 2 and 3; 1 prepares PE | Directed vectors pass in software; JTAG programming and UART loopback work; clock/reset checked |
| 3–4 | One-PE N-Dense | 1; 2 tests; 3 integrates | Self-checking simulation passes; first synthesis fits; board results match reference |
| 5–6 | N-Sparse | 1 and 2; 3 integrates | Both modes agree with reference across zero, irregular, rectangular, and maximum-capacity jobs |
| 7 | Profile and selectively parallelize | All | Compare 1/2/4 PEs where feasible; save routed utilization/timing; freeze candidate designs |
| 8–9 | Learn and validate selection | 2 leads | Measured-label dataset, grouped split, tree/heuristic/oracle comparison, confusion and regret reports |
| 10 | Separate bitstreams and switching cost | 3 and 2; 1 specializes RTL | Each bitstream passes tests; measured programming/recovery times; keep/switch policy tested |
| 11–12 | Integrated board evaluation | All | Workload-sequence runs with and without cost-aware switching; compute and end-to-end plots; documented failures |
| 13–14 | Final report, demo, and viva | All | Reproducible source/scripts, final bitstreams, measured reports, demonstration video, presentation, contribution record |

**Stretch work:** DDR2-based larger jobs, extra scheduling configurations, FP32 arithmetic, FPGA-resident tree inference, or partial reconfiguration. Choose a stretch item only after the core end-to-end prototype works; none should block the main deliverable.

After every RTL milestone: run directed and randomized simulation, synthesize, inspect inferred memories/latches/utilization, implement, resolve timing/DRC issues, program the board, verify results, and save evidence. A successful simulation alone is not a completed FPGA milestone.

## 13. Required verification cases and deliverables

The test plan should cover zero matrices, identity/diagonal matrices, negative values, empty rows/columns, highly uneven rows, consecutive updates to the same output address, maximum supported shapes/nnz, invalid descriptors, arithmetic extremes, and random inputs. Exercise UART truncation/timeouts, ready/valid backpressure, reset during a job, and repeated jobs. Test K-tiling reductions if introduced. Malformed inputs should yield a defined error rather than silent corruption.

Suggested timing acceptance: all required clocks constrained, setup and hold checks passing, no unresolved critical DRCs, and each intentional CDC documented. Report post-route results, not only synthesis estimates. Do not set a promised LUT count, frequency, ML accuracy, or speedup before evidence exists.

Final expected deliverables are:

1. A sourced literature review separating MISAM's mechanisms from your changes.
2. Architecture, interface, numeric-format, memory-map, and constraint documentation.
3. Synthesizable RTL and repeatable project/build scripts.
4. Self-checking testbenches, golden model, directed vectors, and saved seeds.
5. Correct N-Dense/N-Sparse board implementations and associated bitstreams.
6. Host preparation, selection, programming, transfer, and result-validation software.
7. A traceable profiling dataset and validated ML/cost models.
8. Synthesis, routed timing/utilization, correctness, selection, and end-to-end evaluation reports.
9. A physical demonstration that shows both a useful selection and a justified decision to keep the current configuration.
10. Final report, presentation, demonstration recording, and three-member contribution log.

The defensible research question is: **How effectively can learned selection and measured switching-cost decisions choose among small sparse-multiplication implementations on a resource-limited Artix-7 FPGA?** A finding that programming is usually too expensive for individual jobs is a valid measured result. Performance gains should emerge from the experiments rather than be a condition imposed on them.
