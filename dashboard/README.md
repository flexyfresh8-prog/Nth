# NTHMC dashboard

Crimson terminal UI for the existing trainer. This module does not implement or replace PPO, simulation, checkpointing, PATH registration or commands.

Install into the same Python environment used by the trainer:

    python -m pip install "rich>=13,<15"

Copy nthmc_dashboard.py beside the CLI's Python entrypoint. Start the dashboard before device selection or model initialization:

```python
from nthmc_dashboard import Dashboard

with Dashboard() as ui:
    ui.publish(stage="Selecting backend", model="speed", opponent="easy", duration_s=300)
    # Existing initialization and training code here.
    # At each genuine telemetry callback:
    # ui.publish(**actual_metrics)
```

The existing trainer remains responsible for stopping, pausing, checkpointing and keyboard controls. Do not run a second Live display concurrently.

## Telemetry contract

Publish actual values using these keys. Missing values display N/A; counts and steps refer to the same session unless explicitly labeled lifetime.

- stage, model, opponent, backend
- elapsed_s, duration_s, target_steps, progress_pct, eta_s
- session_steps, lifetime_steps, steps_per_second, average_steps_per_second
- active_matches, completed_matches, wins, losses, draws, recent_win_rate_pct, matches_per_second
- policy_loss, critic_loss, entropy, gradient_norm, ppo_updates
- cpu_pct, gpu_pct, ram_pct
- last_checkpoint, next_save_s, checkpoint_count, recoverable_steps

Percent values are 0–100, times are seconds. Publish counters as Python ints. Publish only real measurements; no synthetic values during training. The dashboard refreshes independently once per second and falls back to plain text for non-interactive consoles. Keep existing five-second autosaves and rolling retention of five valid checkpoints.

## Integration checks

Run a fresh five-minute training session from CMD and a second session via SSH. Confirm UI appears before initialization, updates from actual trainer callbacks, and falls back to plain output when redirected. Verify win/loss/draw reconciliation and checkpoint recovery using the existing trainer. The dashboard does not intercept Ctrl+C or alter trainer state.

The installed trainer source was not present in this repository when this module was authored; its actual callback integration and Windows visual verification remain necessary.
