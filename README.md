<div align="center">

![EasySweeps banner](https://raw.githubusercontent.com/OliverNyx/auto-wandb-sweeps/main/docs/assets/header.png)

**Create, launch, and manage Weights & Biases sweeps from the terminal** — template-based configs, multi-GPU agents, and simple lifecycle commands.

[`pip install easysweeps`](https://pypi.org/project/easysweeps/) · [Repository](https://github.com/OliverNyx/auto-wandb-sweeps)

</div>

## Demo

<video src="https://res.cloudinary.com/dd8ru7b57/video/upload/v1767370989/ezsweeps_video_final_ijlmgr.mp4" poster="https://res.cloudinary.com/dd8ru7b57/image/upload/v1767300176/ez_thumb_peiopk.jpg" controls playsinline width="100%">
  Your browser does not support embedded video. <a href="https://res.cloudinary.com/dd8ru7b57/video/upload/v1767370989/ezsweeps_video_final_ijlmgr.mp4">Open the demo video</a>.
</video>

[Open demo video](https://res.cloudinary.com/dd8ru7b57/video/upload/v1767370989/ezsweeps_video_final_ijlmgr.mp4)

## Why EasySweeps?

W&B is strong for experiment tracking, but running sweeps at scale tends to involve:

- **Repetitive setup** — Duplicating sweep configs across datasets or environments
- **Limited agent control** — No built-in way to stop agents by GPU or by sweep
- **Manual orchestration** — Multi-GPU coordination often means bespoke scripts

EasySweeps adds a small CLI to **create sweeps, run agents, inspect status, and stop work** in a predictable way.

## Installation

```bash
pip install easysweeps
```

**Requirements:** Python 3.7+, a W&B account, and (optional) CUDA GPUs for local agents.

## Quick start

```bash
# Initialize project structure
ez init

# Create sweeps from the template and variants under your sweep directory
ez sweep

# Launch agents
ez agent <SWEEP_ID> --gpu-list 0 1 2

# Monitor sweeps and agents
ez status

# Stop agents (example: one sweep on one GPU)
ez kill --sweep <SWEEP_ID> --gpu <gpu-number>
```

## Configuration

After `ez init`, the project uses `ez_config.yaml`:

```yaml
sweep_dir: "sweeps"          # Directory for sweep template and variant files
agent_log_dir: "agent_logs"  # Directory for agent logs
entity: "your_entity"        # W&B entity (null = current logged-in user)
project: "your_project"      # W&B project name
```

## Commands

### `ez init`

Scaffolds the config file, sweep templates, and starter examples.

### `ez sweep`

Creates W&B sweeps from a template plus a variants file. The sweep directory is configured in `ez_config.yaml`.

**Templates and variants**

When sweeping across datasets or environments you often want:

- **Separate sweeps per dataset** — Avoid mixing runs that belong to different data distributions
- **Shared hyperparameter definitions** — One search space reused across variants
- **DRY configs** — One template instead of copy-pasted YAML

Example: tuning learning rate and batch size on MNIST and CIFAR-10 without pooling those runs into a single sweep. EasySweeps can emit one sweep per dataset from the same template.

**Template** (`sweeps/sweep_template.yaml`):

```yaml
name: "example_{dataset}" # Will create one sweep per dataset
method: "grid"
metric:
  name: "loss"
  goal: "minimize"
parameters:
  learning_rate:
    values: [0.001, 0.01]
  dataset:
    value: None  # Replaced by variants
program: "train.py"
```

**Variants** (`sweeps/sweep_variants.yaml`):

```yaml
dataset: ['mnist', 'cifar10']  # Creates one sweep configuration per dataset
```

### `ez agent`

Launches sweep agents on chosen GPUs as systemd scope units.

```bash
ez agent                                # List available sweeps
ez agent abc123 --gpu-list 0 1 2        # Launch on GPUs 0,1,2
ez agent abc123 --gpu-list 0 --agents-per-sweep 3  # 3 agents on GPU 0
```

### `ez status`

Lists sweeps and running agents, including GPU assignment and runtime.

### `ez kill`

Stops agents with flexible targeting.

```bash
ez kill                         # List active sweeps
ez kill --force                 # Kill all agents
ez kill --gpu 0                 # Kill agents on GPU 0
ez kill --sweep abc123          # Kill agents for a specific sweep
ez kill --sweep abc123 --gpu 0  # Target a specific sweep and GPU
```

## Examples

```bash
cd example
ez init
ez sweep
ez agent <sweep_id> --gpu-list 0 1 2
```

## License

MIT — see [LICENSE](LICENSE).

---

Maintained by **olivernyx**. If this tool saves you time, consider starring [the repository](https://github.com/OliverNyx/auto-wandb-sweeps).
