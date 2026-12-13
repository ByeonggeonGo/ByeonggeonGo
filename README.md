# Byeonggeon Go

**AI Engineer · GPU Computing · Inference Optimization**

I develop AI and numerical computing systems, with a focus on identifying computational bottlenecks and improving execution performance.

My work spans GPU-accelerated environmental simulation, LLM inference, industrial diagnostics, and scientific computing. I look at how computation is organized, how data moves through memory, and how to improve performance while validating numerical results.

📧 **Contact:** [rhqudrjs7@gmail.com](mailto:rhqudrjs7@gmail.com)

---

## What I Work On

- **GPU Computing:** CUDA kernels, memory access patterns, parallel work partitioning, and numerical validation
- **Inference Optimization:** LLM decoding, KV-cache compression, and performance–quality trade-offs
- **ML Systems:** JAX-based computation, model training, signal processing, and on-premise execution
- **Applied Modeling:** Environmental simulation, industrial fault detection, and offline reinforcement learning

## Selected Projects

### [Qwen3-0.6B Inference Optimization](https://github.com/ByeonggeonGo/qwen-0.6b-inference-optimization)

Experiments in optimizing LLM inference with CUDA C++.

- Explored CUDA Graphs, kernel fusion, specialized GEMV, and attention implementations
- Measured decoding and prefill performance under a consistent model and GPU setup
- Compared logits and generated tokens against a Hugging Face reference

**CUDA C++ · GPU Kernels · LLM Inference · Benchmarking**

### [vLLM KV Cache Codec](https://github.com/ByeonggeonGo/vllm-custom-kv-codec-k8v4)

Custom KV-cache codecs and Triton kernels for vLLM.

- Implemented 4-bit and 8-bit key/value cache formats
- Compared memory usage, perplexity, decoding speed, and time to first token
- Investigated trade-offs between cache compression, inference quality, and latency

**vLLM · Triton · Quantization · KV Cache**

### [Multi-Agent Offline Reinforcement Learning](https://github.com/ByeonggeonGo/multi_agent_awac)

Offline reinforcement learning experiments for indoor air-quality control using AWAC.

**Offline RL · AWAC · Control Optimization**

---

## Professional Experience

### AI Engineer | Kunhwa Co., Ltd.

*AITF Team · Jan 2026 – Present*

**GPU-Accelerated Environmental Noise Modeling**

- Developed CUDA kernels for environmental noise prediction as an alternative to CPU-based 3D modeling
- Improved memory access patterns through warp-wise indexing of receiver points
- Designed a region-based 3D tiling strategy for matching noise sources and receiver points, improving the CGMA ratio by **15%**
- Compared GPU computation performance and numerical results with a CPU-based engine

**Agentic AI and Retrieval Systems**

- Built an MCP-accessible retrieval system using BGE embeddings and Qdrant for internal documents
- Integrated regulatory information and other tools for agent workflows
- Optimized BGE inference by fusing normalization and subsequent operations and improving memory-loading and execution patterns

**CUDA · GPU Computing · BGE · Qdrant · MCP**

### LLM Benchmark Engineer | Ebit Co., Ltd.

*Freelance · Nov 2025 – Present*

**Scientific and Engineering Coding Benchmarks**

- Designed scientific and engineering computing tasks for evaluating LLM coding agents
- Created numerical precision cases involving GPU reduction and floating-point behavior
- Developed tasks and validation logic for implementations using spatiotemporal tiling and memory-access strategies
- Built automated grading scripts for evaluating code in a sandboxed environment

**LLM Evaluation · Scientific Computing · GPU Reduction · Automated Grading**

### Data Scientist | OnePredict Inc.

*Data Science Team · Aug 2023 – Nov 2024*

**Industrial Equipment Diagnostics**

- Developed motor diagnostic algorithms that identify operating segments in current signals and compare them with reference patterns
- Built automatic selection and update logic for normal operating templates and diagnostic parameters
- Analyzed equipment operating states from current signals and compared them with MES records to validate diagnostic labels
- Developed a Gini-coefficient-based method for distinguishing operating signals from noise

**On-Premise Computation and Performance Optimization**

- Reduced redundant calculations in moving-window signal preprocessing
- Investigated JAX-based correlation and FFT implementations for template matching and compared their outputs and execution times with SciPy
- Applied statistical distribution estimation, including Gaussian processes and block bootstrapping, to identify changes in normal operating patterns
- Analyzed exceptions and adjusted parameters for deployed diagnostic algorithms

**Python · JAX · Numba · FFT · Signal Processing · On-Premise AI**

### Data Scientist | EHR&C Co., Ltd.

*Data Science Team · Dec 2021 – Aug 2023*

**Offline Reinforcement Learning for Indoor Air Quality**

- Developed an AWAC-based control algorithm using historical equipment operation and indoor air-quality data
- Designed a Gaussian-shaped reward function to encourage operation within target air-quality ranges
- Developed sensor correction logic using public weather data and regression-based calibration

**Air-Quality Surrogate Modeling and Training Optimization**

- Developed U-Net and conditional GAN models using SMOKE and CMAQ simulation data to predict air-quality outcomes
- Integrated an air-quality prediction model into a scenario analysis tool
- Reimplemented an MLP training loop with JAX and Flax to improve training performance

**Python · JAX · Flax · U-Net · cDCGAN · Offline RL**

---

## Other Projects

### [law_chat](https://law-chat-424793710669.asia-northeast3.run.app) — AI Legal Assistant

- Developed an LLM-powered legal Q&A application with document retrieval and source references
- Released as a web application and an [Android app](https://play.google.com/store/apps/details?id=com.rhqud.lawchat)

**LLM Applications · RAG · Full-Stack Development**

### More on GitHub

| Project | Description |
|---|---|
| [CmaqProject](https://github.com/ByeonggeonGo/CmaqProject) | Air-quality modeling and CMAQ simulation data processing |
| [GeoVision-AI](https://github.com/ByeonggeonGo/GeoVision-AI) | Geospatial image analysis using YOLO and SAM |
| [geo_sdm](https://github.com/ByeonggeonGo/geo_sdm) | Species distribution modeling and geospatial prediction |
| [AWAC_code_practice](https://github.com/ByeonggeonGo/AWAC_code_practice) | Offline reinforcement learning experiments |
| [hvac_app](https://github.com/ByeonggeonGo/hvac_app) | Indoor air-quality monitoring and HVAC control application |

---

## Education

- **M.S. in Environmental Engineering**, University of Seoul — Mar 2020 to Aug 2021
- **B.S. in Environmental Engineering**, University of Seoul — Mar 2016 to Feb 2020

## Research Highlights

- Applied Bayesian optimization to species distribution models and compared hyperparameter search behavior across models
- Studied model interpretation and spatial prediction using SHAP and environmental monitoring data
- Developed and evaluated machine-learning models for environmental and water-quality applications

---

## Publications & Research Projects

### Journal Articles

- **Go, B.**, Shin, J., & Cha, Y. (2021). Development of benthic macroinvertebrate species distribution models using the Bayesian optimization. *Journal of Korean Society of Water and Wastewater*, 35(4), 259–275.
- Cha, Y., Shin, J., **Go, B.**, Lee, D. S., Kim, Y., Kim, T., & Park, Y. S. (2021). An interpretable machine learning method for supporting ecosystem management: Application to species distribution models of freshwater macroinvertebrates. *Journal of Environmental Management*, 291, 112719.
- Shin, J., Yoon, S., Kim, Y., Kim, T., **Go, B.**, & Cha, Y. (2021). Effects of class imbalance on resampling and ensemble learning for improved prediction of cyanobacteria blooms. *Ecological Informatics*, 61, 101202.
- Kim, Y. W., Kim, T., Shin, J., **Go, B.**, Lee, M., Lee, J., ... & Cha, Y. (2021). Forecasting abrupt depletion of dissolved oxygen in urban streams using discontinuously measured hourly time-series data. *Water Resources Research*, 57(4), e2020WR029188.
- Kim, T., Kim, Y., Shin, J., **Go, B.**, & Cha, Y. (2020). Assessing land-cover effects on stream water quality in metropolitan areas using the water quality index. *Water*, 12(11), 3294.

### Master's Thesis & Conference Presentations

- **Go, B.** (2021). *Development of Species Distribution Models through Bayesian Optimization and Model Interpretation* [Master's thesis, University of Seoul].
- **Go, B.**, Kim, Y., Shin, J., Kim, T., & Cha, Y. (2020). The effect of hyperparameter optimization method and generalization performance estimation method of machine learning model on the performance of river water quality forecasting model. *Korean Society of Environmental Engineers Conference*, Jeju, Korea.

<details>
<summary><strong>Research Projects</strong></summary>

- **Development of Methods for Assessing and Predicting Aquatic Ecosystem Health** — Korea Environmental Industry & Technology Institute, May 2020–Jun 2021
- **Development of a Big Data Management and Analysis Platform and Standardization Technologies for Water and Wastewater** — Ministry of Environment, Apr 2020–Jun 2021
- **Optimization of Seoul's Roadside Air Quality Monitoring Network to Support Fine Particulate Matter Mitigation Policies** — Seoul Green Environment Center, Apr 2020–Dec 2020
- **Development of AI-Based Modular Models for Multiscale Analysis of Multimodal Environmental Data** — Ministry of Science and ICT, Mar 2020–Jun 2021
- **Development and Evaluation of Next-Generation Forecasting Models for Water Quality and Aquatic Ecosystems (II)** — National Institute of Environmental Research, Sep–Oct 2019
- **Development of a Statistical Framework for Assessing Changes in Water Quality (II)** — National Institute of Environmental Research, Jul 2019–Mar 2020

</details>
