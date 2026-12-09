NTHMC — Complete Native Windows Neural Training CLI

Transform the existing NTH-Hybrid-Lite V2 Minecraft PvP training project into a polished, fully autonomous command-line training engine called nthmc.

Reuse the existing neural architectures, Rust/Rayon simulator, recurrent PPO trainer and OpenVINO Iris Xe acceleration. Do not rebuild working components unnecessarily.

1. Installation and PATH registration

Create a reliable native Windows CLI named nthmc.

* Automatically install all required dependencies.
* Register the CLI in the Windows user PATH.
* Allow execution from any CMD or PowerShell directory.
* Automatically locate the project, dependencies, configurations and checkpoints.
* Do not require manual virtual environment activation.
* Preserve PATH entries belonging to other applications.
* Verify that the CLI works in a newly opened CMD session.
* Do not require administrator privileges unless absolutely necessary.
* Ensure the CLI remains functional after Windows restarts.

I should be able to open CMD and immediately type:

nthmc train --duration 30m --opponent hard

2. Commands

Implement the following commands:

* nthmc train --duration 30m --opponent hard
* nthmc train --duration 2h --opponent adaptive
* nthmc train --steps 30M
* nthmc train --model speed --device auto
* nthmc train --selfplay
* nthmc train --fresh
* nthmc resume
* nthmc resume --duration 30m
* nthmc resume --opponent hard
* nthmc resume --device hybrid
* nthmc pause
* nthmc stop
* nthmc save
* nthmc status
* nthmc benchmark
* nthmc evaluate --opponent hard --matches 1000
* nthmc replay --latest
* nthmc checkpoints
* nthmc stats
* nthmc config
* nthmc doctor
* nthmc help

Support duration suffixes s, m and h, and step-count suffixes K, M and B.

Validate every argument and provide useful error messages.

3. Neural network selection

Support all three existing architectures:

* Speed: 173,474 parameters.
* Balanced: 390,183 parameters.
* Max: 493,003 parameters.

Default to Speed unless the user selects another architecture.

Preserve genuine attention, recurrent memory, opponent prediction, tactical modulation and the existing learning algorithms.

Never silently change architectures when resuming a checkpoint.

4. Hardware acceleration

Support the following execution modes:

* CPU.
* GPU.
* Hybrid CPU + Iris Xe.
* Auto.

Use the existing OpenVINO acceleration implementation.

For automatic mode, choose the backend with the highest verified complete training throughput, not merely inference throughput.

Support automatic fallback to CPU if GPU execution fails.

Keep policy weights synchronized between the CPU learner and GPU inference engine.

Prevent CPU thread oversubscription, unnecessary synchronization, excessive memory transfers and avoidable allocations.

Clearly report which operations execute on each device.

5. Opponent selection

Support:

* Easy.
* Medium.
* Hard.
* Adaptive.
* Random.
* Self-play.
* Historical neural checkpoints.
* Mixed opponent leagues.

Ensure difficulty levels correspond to genuinely different opponent capabilities.

Adaptive opponents should become increasingly challenging as the trained agent improves.

Keep evaluation opponents separate from training opponents where appropriate.

6. Live terminal dashboard

Create a polished, high-performance terminal dashboard that automatically refreshes every second.

Use a clean black terminal background, compact panels, colored status indicators and smooth progress bars.

Do not continuously print duplicate lines or flood the terminal.

Display the following live statistics:

Training progress

* Current session duration.
* Total training duration across all sessions.
* Elapsed time.
* Remaining time.
* Percentage completion.
* Current training steps/sec.
* Average training steps/sec.
* Peak training steps/sec.
* Current session steps.
* Lifetime accumulated training steps.
* Estimated final step count.
* Estimated completion time.
* Current PPO iteration.
* Number of optimizer updates.

Match statistics

* Currently active matches.
* Number of parallel arenas.
* Total matches started.
* Total matches completed.
* Matches completed per second.
* Total matches won by the neural bot.
* Total matches lost by the neural bot.
* Total draws.
* Current session wins and losses.
* Lifetime wins and losses.
* Overall win rate.
* Recent win rate over the last 100 and 1,000 completed matches.
* Current winning streak.
* Longest winning streak.
* Current losing streak.
* Average match duration.
* Average damage dealt.
* Average damage received.
* Hit accuracy.
* Average remaining HP after victories.
* Elo rating where implemented and statistically meaningful.
* Results against each opponent difficulty.

Only completed matches contribute to win/loss/draw statistics.

Ensure the following invariant:

Completed matches = wins + losses + draws.

In self-play, distinguish learner-perspective results from mirrored opponent results. Do not double-count matches.

Neural network statistics

* Active architecture.
* Parameter count.
* Policy loss.
* Critic loss.
* Entropy.
* Learning rate.
* Gradient norm.
* PPO KL divergence.
* Opponent prediction loss.
* Attention gradient activity.
* Current curriculum stage.

Hardware statistics

* CPU utilization.
* GPU utilization.
* RAM consumption.
* GPU memory usage where available.
* CPU temperature where available.
* GPU temperature where available.
* CPU clock speed.
* Active execution backend.
* Active thread count.

Checkpoint statistics

* Last successful checkpoint.
* Seconds until next autosave.
* Checkpoint file size.
* Checkpoint save duration.
* Number of retained checkpoints.
* Total checkpoint storage usage.
* Recovery status.

All metrics must originate from actual training, simulation or hardware telemetry. Never fabricate unavailable values. Display N/A when a metric cannot be measured.

7. Automatic checkpoint saving every five seconds

Automatically save the complete training state to persistent disk storage every 5 seconds.

Checkpoint contents must include:

* Neural network weights.
* Optimizer state.
* Learning rate scheduler state.
* Total training steps.
* Completed PPO updates.
* Lifetime match statistics.
* Wins, losses and draws.
* Winning and losing streaks.
* Training history.
* Elo and opponent statistics.
* Observation and reward normalization.
* Recurrent hidden states.
* Tactical attention memory.
* Opponent pool and self-play history.
* Curriculum progression.
* Random number generator states.
* Training configuration.
* Pending rollout data and simulator state where serializable.

Use consistent state snapshots and asynchronous serialization to minimize training overhead.

Do not create inconsistent checkpoints while an optimizer update is modifying the network.

If exact mid-update recovery is unsafe, save the most recent consistent training boundary and explicitly report the recoverable step count.

8. Rolling five-version retention

Retain only the five newest valid automatic checkpoint versions per training run.

When creating checkpoint 6, delete checkpoint 1 only after checkpoint 6 has been successfully written and validated.

Continue this rolling behavior indefinitely.

Requirements:

* Atomic checkpoint writes.
* Temporary files during serialization.
* Flush completed files to disk.
* Checkpoint integrity validation.
* Automatic corrupted-checkpoint detection.
* Automatic fallback to older valid versions.
* Never delete the last known-good checkpoint.
* Never delete manually pinned checkpoints.
* Never delete files outside the designated checkpoint directory.
* Prevent overlapping checkpoint writes.
* Keep storage consumption bounded.

Automatic checkpoint cleanup must not delete historical opponent weights required by the active self-play league.

Manage historical opponent snapshots separately with their own retention policy.

9. Permanent cross-session resume

The following command must continue the previous training session even after closing CMD, restarting the computer or experiencing a Windows crash:

nthmc resume

Automatically locate the most recent valid checkpoint and restore the appropriate architecture, weights, optimizer, normalization, training counters, opponent history and other saved state.

Allow the user to override duration, opponent difficulty or execution backend without resetting learned intelligence.

Persist lifetime training statistics across every session.

Never silently start from zero when checkpoint loading fails.

If all checkpoints are invalid, report the problem clearly and require explicit confirmation before starting fresh.

10. Keyboard controls

Support responsive keyboard shortcuts during training:

* P: Pause training.
* R: Resume training.
* S: Save immediately.
* Q: Save and quit.
* M: Toggle detailed match statistics.
* H: Display help.
* Ctrl+C: Graceful checkpoint save and shutdown whenever possible.

Paused training must not continue consuming unnecessary compute.

Training should also support status and stop commands from a separate CMD window.

Prevent multiple processes from accidentally training against or overwriting the same checkpoint files.

11. Crash protection

This laptop has experienced random Windows blue screens, so reliability is essential.

Implement:

* Persistent crash recovery.
* Automatic checkpoint integrity checks.
* Interrupted-write recovery.
* Safe process termination.
* NaN and infinity detection.
* Invalid gradient detection.
* Memory leak monitoring.
* Backend failure recovery.
* GPU-to-CPU fallback.
* Persistent diagnostic logs.
* Clear and actionable error messages.

Do not disable Windows security features or modify boot settings.

After an unexpected reboot, nthmc resume must recover from the newest valid checkpoint without requiring manual repairs.

12. Match evaluation and replay

Allow the trained bot to be evaluated independently without modifying its weights.

Example:

nthmc evaluate --opponent hard --matches 1000

Report wins, losses, draws, win rate, damage statistics, match duration and confidence intervals.

Support rendering recent evaluation matches through the existing Minecraft replay renderer.

Keep rendering disabled during normal training to maximize throughput.

Do not replace native Minecraft replay footage with simulated mockups.

13. Performance optimization

Prioritize sustained end-to-end learning throughput.

* Reuse the optimized Rust/Rayon simulator.
* Use batched neural inference.
* Preserve genuine attention mechanisms.
* Optimize recurrent-state caching.
* Optimize CPU and Iris Xe cooperation.
* Minimize terminal dashboard overhead.
* Minimize checkpoint overhead.
* Avoid unnecessary file writes outside checkpointing.
* Keep telemetry collection lightweight.

Benchmark the complete CLI with monitoring and five-second checkpointing enabled.

Compare its actual training throughput against the existing CPU-only benchmark of approximately 9,632.70 steps/sec for Speed.

Do not report simulator-only or inference-only speeds as training throughput.

14. Mandatory verification

Before completing the task, verify:

1. nthmc works from a newly opened Windows CMD.
2. PATH registration persists.
3. Duration-based training works.
4. Step-based training works.
5. Opponent selection works.
6. Match counters reflect genuine completed matches.
7. Wins, losses and draws reconcile correctly.
8. The live dashboard refreshes correctly.
9. Automatic checkpoints are saved every five seconds where safe training boundaries permit.
10. Only five rolling automatic checkpoint versions remain.
11. Closing and reopening CMD preserves training progress.
12. nthmc resume restores the trained model and accumulated statistics.
13. Corrupted checkpoints trigger safe fallback.
14. Ctrl+C performs graceful shutdown.
15. CPU and hybrid acceleration remain functional.
16. Attention parameters receive genuine training gradients.
17. Evaluation does not modify model weights.
18. Existing Minecraft replay functionality remains intact.

Run short real tests rather than long training sessions.

Final objective

I should be able to independently train, pause, resume, evaluate and visualize my Minecraft PvP neural network through simple Windows CMD commands without needing any AI agent.

Install everything, register the CLI in PATH, verify functionality and provide a concise command reference.

No websites. No browser dashboards. No cloud services. No unnecessary architectural redesign. Minimize credit consumption.

Deliver a working installed CLI, not merely source code or a theoretical implementation.
