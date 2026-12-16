# Ender

**An experimental autonomous Minecraft agent built with Python.**

Ender's long-term goal is to perceive Minecraft through its screen, understand the current game situation, make decisions, and carry out actions. The project is being developed incrementally, with an emphasis on learning the engineering and machine-learning concepts behind each component.

> The long-term ambition is to build an agent that can independently plan and complete increasingly complex Minecraft tasks.

## Project vision

Ender is envisioned as a modular agent rather than one monolithic model. Its main components will have clearly separated responsibilities:

- **Capture** — acquire gameplay frames.
- **Perception** — detect and classify entities and other visual elements.
- **Tracking** — associate detections across frames and estimate how entities move.
- **World Model** — maintain a structured representation of the observed game state.
- **Brain** — choose goals, plan, and decide what should happen next.
- **Controller** — translate decisions into validated keyboard and mouse actions.
- **Memory** — retain useful observations, events, goals, and progress.
- **Feedback** — compare the expected result of an action with what the agent observes afterward.

## Proposed architecture

```text
                  MINECRAFT
                      |
                      v
              CAPTURE (DXcam)
                      |
                      v
                 PERCEPTION
              /      |       \\
           YOLO    OCR    Other vision
              \\      |       /
                      |
                      v
                  TRACKING
                      |
                      v
                 WORLD MODEL
                      |
                      v
                    BRAIN
             /                \\
       High-level planning   Learned policy
             \\                /
                      |
                      v
                 CONTROLLER
                      |
                      v
               KEYBOARD / MOUSE
                      |
                      v
                  FEEDBACK
                      |
                      +-------> new observations

       MEMORY (SQLite) supports the agent across these components.
```

This is the target architecture, not a claim that every component is already implemented. Components will be introduced and tested one at a time.

## Current implementation

The project currently has an initial computer-vision prototype:

- Python-based screen capture with **DXcam**.
- A custom-trained **Ultralytics YOLO** model that detects Minecraft mobs (for example, creepers, zombies, and spiders).
- Detection results include class names, confidence scores, and bounding-box coordinates.
- **OpenCV** is used to draw detection boxes and labels and display the processed frame.
- Basic performance timing and FPS measurements are being explored.

The current prototype is an object detector, not yet a complete autonomous agent.

## Planned development roadmap

### 1. Perception foundation
- Improve and expand detection beyond mobs to relevant blocks, items, UI elements, and environmental features.
- Evaluate detection quality and confidence thresholds.
- Explore OCR and segmentation where object detection alone is insufficient.

### 2. Tracking
- Associate detections between consecutive frames.
- Maintain stable entity identities where possible.
- Estimate screen-space movement and distinguish new detections from previously observed entities.

### 3. World Model
- Convert raw detections into structured, timestamped observations.
- Represent entities, player status, environment, and uncertainty.
- Keep screen-space coordinates distinct from actual Minecraft world coordinates.

### 4. Gameplay data collection
- Build a video-processing tool for Minecraft gameplay recordings.
- Detect game entities in the gameplay region.
- Explore a second vision model for keyboard and mouse overlays shown in speedrun videos.
- Synchronize observations and input-overlay states using the source video's timeline.
- Store aligned observations and actions as a dataset.

The initial data-collection idea is to learn from gameplay demonstrations, including speedrun recordings with visible input overlays. Overlay recognition and timing alignment will need validation: displayed inputs may have visual delay, and not every recording exposes every action.

### 5. Decision-making
- Start with a transparent rule-based decision system.
- Define goals, actions, preconditions, and completion checks.
- Separate high-level planning from low-level control.
- Compare a local language-model-based planner with a smaller specialised action policy.

### 6. Learning from demonstrations
Potential experiments include:

- **Behaviour Cloning** — learn action choices from aligned gameplay observations and input demonstrations.
- **Supervised Fine-Tuning (SFT)** — teach a language model to interpret structured game states and produce constrained decisions.
- **Reinforcement Learning** — investigate later, once a reliable environment, action interface, and evaluation loop exist.

These are research directions, not commitments to a particular model or training method. A model's outputs must be evaluated in-game rather than assumed to be correct.

### 7. Controller and feedback loop
- Convert validated decisions into keyboard and mouse actions.
- Add action limits, timeouts, and safe stop conditions.
- Observe the result of each action and update the World Model.
- Detect failed or incomplete actions and re-plan.

### 8. Persistent memory
- Introduce **SQLite** for structured storage of observations, events, goals, actions, and experiment results.
- Keep raw video, large datasets, and model weights outside Git unless there is a specific reason to version them.

## Technology stack

| Area | Tools / candidates |
|---|---|
| Main language | Python |
| Screen capture | DXcam |
| Object detection | Ultralytics YOLO |
| Image and video processing | OpenCV, NumPy |
| Data storage | SQLite |
| Agent control | PyAutoGUI or a suitable Minecraft input interface |
| Model experiments | Local LLMs, Behaviour Cloning, and other ML approaches |

The stack may change as experiments reveal better options.

## Engineering principles

- **Build incrementally:** understand and test each component before adding the next.
- **Keep modules separate:** perception should not directly make low-level control decisions.
- **Preserve provenance:** dataset records should retain source-video identity and timestamps.
- **Represent uncertainty:** a detection confidence is not certainty about the world.
- **Measure performance:** profile capture, inference, processing, planning, and control separately.
- **Validate actions:** check whether the intended outcome actually happened.
- **Document decisions:** record why architectural and model choices were made.

## Repository layout (planned)

```text
Ender/
├── src/
│   └── ender/
│       ├── capture/
│       ├── perception/
│       ├── tracking/
│       ├── world_model/
│       ├── data_collection/
│       ├── brain/
│       ├── controller/
│       └── storage/
├── tests/
├── docs/
├── data/       # local datasets; generally not committed
├── models/     # local model weights; generally not committed
└── README.md
```

The layout is a proposed destination. Directories will be created when the corresponding components are implemented.

## Development status

**Current focus:** turn YOLO detections into structured entity records, then build the foundations for a timestamped gameplay-video dataset collector.

This README is a living project overview. It will be updated as components are implemented, tested, and added to the repository.
