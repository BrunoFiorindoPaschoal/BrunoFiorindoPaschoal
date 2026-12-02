# Hi, I'm Bruno 👋

M.Sc. student in **Mechatronics, Robotics and Biomechanical Engineering** at the Technical University of Munich (TUM), with a B.Sc. in Mechatronics Engineering from the University of São Paulo (USP) through the TUM–USP Double Degree.

I work where **optimization**, **machine learning** and **robotics** meet. Right now I'm a student research assistant at TUM's Laboratory for Product Development and Lightweight Design, building surrogate models and Solution Space methods for multidisciplinary design optimization.

## ⭐ Featured project: [Mars Rover Navigation](https://github.com/BrunoFiorindoPaschoal/Mars_Rover_Navigation)

<a href="https://github.com/BrunoFiorindoPaschoal/Mars_Rover_Navigation"><img src="https://github.com/BrunoFiorindoPaschoal/Mars_Rover_Navigation/raw/main/media/hero.gif" alt="Rover driving around two boulders on Jezero crater terrain" width="600"></a>

A skid-steer rover driving autonomously across **real Mars terrain** (a HiRISE DTM of Jezero crater) in **MuJoCo**, controlled by **ROS 2 Jazzy Nav2**:

- C++ MuJoCo plugins: a ray-cast 2D/3D lidar and an in-sim teleport reset (1.4 s per run instead of 16.7 s per relaunch)
- `ros2_control` diff-drive, an EKF (wheel odometry + gyro) and a 3D-lidar step-height hazard mapper feeding the Nav2 costmaps
- a 20-scenario benchmark (flat / slope / rocks / sand) of planners (NavFn, Smac Hybrid-A\*) × controllers (DWB, MPPI, RPP), scored against MuJoCo ground truth, plus domain randomization (friction, mass, motor gain, sensor noise, latency)
- Docker image and GitHub Actions CI; the hero video is a recorded run rendered in Blender

## Also featured: [German Voice Tutor](https://github.com/BrunoFiorindoPaschoal/german-voice-tutor)

A real-time **voice tutor for German (B2 → C1)** that I built and use for my own practice:

- speech-to-speech conversation over the **Gemini Live API** with **Pipecat**, with voice activity detection for natural turn-taking
- **long-term memory in SQLite**: an end-of-lesson LLM step stores summaries, mistakes and a versioned learner profile, which SQL loads into the next lesson's prompt (no vector RAG)
- **targeted corrections** on a fixed list of error types, role-play "missions" with a debrief, and an evaluation pipeline (Whisper + LanguageTool + LLM judge)
- model fallback routing under free-tier rate limits, a local web GUI and 800+ tests

## Other projects

- [**AWS_Whisper_Fine_Tunning**](https://github.com/BrunoFiorindoPaschoal/AWS_Whisper_Fine_Tunning): LoRA fine-tuning of Whisper-small for German speech recognition on a 6 GB GPU, traced a failed first run to the training-label style, and deployed the model on AWS SageMaker Serverless
- [**cv-website**](https://github.com/BrunoFiorindoPaschoal/cv-website): my resume website in English, German and Portuguese (Hugo)
- [**django-movie-reviews**](https://github.com/BrunoFiorindoPaschoal/django-movie-reviews): a Django web app with CRUD, categories, search, auth and reviews (USP Information Systems course)

## Skills

- **Programming:** Python, C/C++, MATLAB/Simulink, SQL, Git, Linux, Docker, GitHub Actions, AWS (SageMaker, S3, IAM)
- **Robotics:** ROS 2 (Nav2, ros2_control, robot_localization), MuJoCo, sensor fusion (EKF), motion planning and control
- **ML & AI:** LoRA / PEFT fine-tuning (Hugging Face), LLM pipelines, AI agents (smolagents, LangGraph, LlamaIndex), MCP, deep reinforcement learning (Stable-Baselines3)
- **Simulation & optimization:** gradient-based and topology optimization, surrogate modeling, MDO / Solution Spaces, FEM (FEniCS, COMSOL)
- **Languages:** Portuguese (native), English (C1), German (B2)

📄 Full resume: [my website](https://site-curriculo-sisinfo-bhfpaschoal-2fc8d5249990d3d82c5dfbd4cb72.e.usp.br/)
