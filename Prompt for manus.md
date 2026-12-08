NTH-Hybrid-Lite V2 — Real Hardware Performance Benchmark

Implement a minimal, standalone benchmarking harness for the three neural architectures specified in the attached configs.json and report.md.

Target my actual Windows laptop:

* Intel Core i5-1135G7.
* Intel Iris Xe integrated graphics.
* CPU-first FP32 execution.
* Existing Rust/Rayon combat simulator.

Objective

Determine the actual achievable end-to-end training throughput of:

* NTH-Lite-Speed: 173,474 parameters.
* NTH-Lite-Balanced: 390,183 parameters.
* NTH-Lite-Max: 493,003 parameters.

Do not begin full-scale training.

Benchmark requirements

Implement the specified architectures faithfully, including genuine gated attention, recurrent memory, tactical modulation, opponent prediction and asymmetric critics.

Measure separately:

* Simulator-only steps/sec.
* Actor inference steps/sec.
* Attention processing overhead.
* GRU processing overhead.
* Forward-pass throughput.
* Backward-pass throughput.
* Optimizer update duration.
* Complete recurrent PPO training steps/sec.
* CPU utilization.
* RAM consumption.
* Sustained temperature and clock speeds, where accessible.

Test parallel arena counts of 32, 64, 128, 256 and 512.

Test CPU thread counts of 1, 2, 4 and 8.

Investigate MKL, oneDNN, AVX2, AVX-512 and fused GRU operations wherever supported.

Verify that gradients actually propagate through the attention mechanism and all required trainable modules.

Use real simulator-generated training samples, not exclusively synthetic tensors.

Verification

Validate parameter counts against the supplied configurations. Report and resolve any discrepancies.

Check for numerical instability, incorrect recurrent-state handling, memory leaks, thread oversubscription and invalid PPO updates.

Do not silently simplify any architecture to improve benchmark results.

Final report

Provide measured throughput for all three architectures and estimated training durations for:

* 1 million steps.
* 5 million steps.
* 15 million steps.
* 30 million steps.
* 100 million steps.
* 200 million steps.

Compare measured results against Fable’s analytical projections.

Include a live progress bar, current benchmark stage, elapsed time, steps/sec and actual diagnostic feedback.

Recommend the fastest stable configuration for each architecture.

Keep the benchmark lightweight and minimize Manus credit consumption. Reuse the existing simulator and dependencies wherever possible.

No rendering. No cloud computing. No website. No unnecessary research. No full-scale training.

Execute the benchmarks and return genuine measurements.
