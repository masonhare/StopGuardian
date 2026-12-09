<p align="center">
  <img width="440" src="stopguardian-logo.webp" alt="StopGuardian logo showing an overhead view of the simulated SUMO intersection">
</p>

<h1 align="center">StopGuardian</h1>

<p align="center"><strong>Adaptive traffic signal control with deep reinforcement learning</strong></p>

<p align="center">Train and compare traffic signal controllers at a simulated intersection in SUMO.</p>

<p align="center">
  <img alt="Language: Python" src="https://img.shields.io/badge/language-Python-3776AB">
  <img alt="Simulator: SUMO" src="https://img.shields.io/badge/simulator-SUMO-2E7D32">
  <img alt="Framework: PyTorch" src="https://img.shields.io/badge/framework-PyTorch-EE4C2C">
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#rainbow-dqn-architecture">Architecture</a> ·
  <a href="#training-and-analysis">Training and analysis</a> ·
  <a href="#results">Results</a>
</p>


StopGuardian uses SUMO and TraCI to simulate vehicle and pedestrian traffic at a single intersection. The reinforcement learning agents observe queues and the active signal phase, then choose whether to hold or advance the phase. A fixed-time controller provides a baseline.

The project includes standard DQN and Rainbow DQN training, model checkpoints, and tools for comparing reward, queue lengths, and throughput.

## Quick start

Run commands from the project root. For local runs, use Python 3.10, install SUMO, set `SUMO_HOME` to the SUMO installation directory, and add its `bin` directory to your PATH.

```bash
python -m pip install -r requirements.txt
```

Open the fixed-time intersection in SUMO GUI.

```bash
sumo-gui -c simulation/sumo/test.sumocfg
```

### Docker

With Docker running, build the image and run the fixed-time baseline or a headless training run.

```bash
docker build -f dockerfile -t stopguardian .
docker run --rm -it stopguardian
docker run --rm -it stopguardian python3 rl/train.py --model rainbow
```

## Demo

Run the side-by-side GUI demo on the host with SUMO GUI installed. It uses the Rainbow DQN checkpoint for training seed 42 by default and compares it with fixed-time control over three episodes.

```bash
python demo.py
```

Find the generated comparison plots and episode metrics in [results/demo](results/demo).

## Rainbow DQN architecture

The network splits shared state features into value and advantage streams. It combines their outputs into a 51-atom return distribution for each of the two signal actions.

<p align="center">
  <a href="rainbow-dqn-architecture.png">
    <img width="462" src="rainbow-dqn-architecture.png" alt="Rainbow DQN architecture showing shared state layers, dueling value and advantage streams, and the output return distributions">
  </a>
</p>

## Training and analysis

Run the baseline and train both DQN variants using the same set of training seeds.

```bash
python baselines/b1.py
python rl/train.py --model rainbow --episodes 250 --steps_per_episode 1000 --seeds 42,43,44
python rl/train.py --model standard --episodes 250 --steps_per_episode 1000 --seeds 42,43,44
```

Open TensorBoard for a run. Each command below uses the same port, so run one at a time.

```bash
tensorboard --logdir results/rl/rainbow/seed_42/tb --port 6006
tensorboard --logdir results/rl/standard/seed_43/tb --port 6006
tensorboard --logdir results/b1/tb --port 6006
```

Generate the model comparison report and exploratory plots.

```bash
python rstats.py
python rl/eda.py
```

## Results

<p align="center">
  <a href="results/demo/combined/demo_combined_summary.png">
    <img width="900" src="results/demo/combined/demo_combined_summary.png" alt="Three charts comparing cumulative reward, throughput, and average queue length for fixed-time and Rainbow DQN signal control">
  </a>
</p>

<p align="center"><sub>Fixed-time control and Rainbow DQN compared across three SUMO demo episodes.</sub></p>

The [three-episode demo](results/demo/combined) shows shorter average vehicle and pedestrian queues for Rainbow DQN than for fixed-time control in those runs. The [training experiment report](performance_report.txt) compares the two learned controllers across 150 evaluation episodes each. Standard DQN recorded a higher mean cumulative reward (−248.98) than Rainbow DQN (−328.74) in that experiment.
