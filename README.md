# mujoco-ship-hydro

A minimal, standalone **3-DOF ship maneuvering model for [MuJoCo](https://mujoco.org)** — surge / sway / yaw hydrodynamics applied to a free-floating rigid hull — plus notes on serving an OpenAI-compatible LLM **on AMD Radeon GPUs (ROCm)** for closed-loop control.

Extracted from [NaviSense AI](https://github.com/ziaac/navisenseAI) (AMD AI DevMaster Hackathon, Track 3) and released standalone so others can reuse the physics and the AMD/ROCm serving recipe.

## What this provides

- `ship.xml` — MJCF: a free-floating hull with a water plane and channel buoys.
- `hydro.py` — a tuned 3-DOF maneuvering model (Fossen/Nomoto-style simplification):
  - propeller thrust with first-order engine lag,
  - rudder lift ∝ flow²·δ with a realistic steering-gear rate limit,
  - linear + quadratic damping in surge/sway/yaw,
  - turn-induced added resistance (speed loss in a turn),
  - actuator state (rate-limited rudder, lagged telegraph).
- `loop.py` — a headless 50 Hz stepping loop with a planar constraint (heave/roll/pitch suppressed) and a navigation-convention state readout (heading°, speed kn, ROT°/s).

## Quick start

```bash
pip install mujoco numpy
python -m loop          # CLI smoke test: hard-a-port, ahead dead slow
```

Expected qualitative behavior (verified): ~18.5 kn cruise at full thrust; a stable ~1.2°/s turn under hard rudder with speed bleeding to ~8.6 kn.

## Controlling it

```python
from loop import SimLoop
sim = SimLoop(hz=50); sim.start()
sim.set_action(rudder_angle_deg=-35, engine_thrust_pct=20)  # hard-a-port, dead slow ahead
print(sim.get_state())
```

## Running closed-loop control from an LLM on AMD Radeon (ROCm)

vLLM's PyPI wheels are CUDA-only. To keep an **OpenAI-compatible, JSON-schema-guided** serving layer entirely on ROCm, compile `llama-cpp-python` with the HIP backend:

```bash
export ROCM_PATH=/opt/rocm PATH=/opt/rocm/bin:$PATH
export HIPCXX="$(/opt/rocm/bin/hipconfig -l)/clang" HIP_PATH="$(/opt/rocm/bin/hipconfig -R)"
CMAKE_ARGS="-DGGML_HIP=ON -DAMDGPU_TARGETS=gfx1100" FORCE_CMAKE=1 \
  pip install "llama-cpp-python[server]"
python -m llama_cpp.server --model <qwen2.5-7b-q6_k.gguf> --n_gpu_layers -1 --port 8001
```

Measured on a Radeon PRO W7900 (48 GB, gfx1100, ROCm 7.2.1): ~90 tok/s generation, full GPU offload at ~12 % VRAM for a 7B Q6_K model — ample headroom to run the physics loop and perception alongside inference on one GPU.

## License

MIT.
