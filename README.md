<div align="center">
      <img src="https://via.placeholder.com/150x150/0f172a/38bdf8?text=I" alt="Inestine OS Core Logo" width="100"/>
      <h1>Inestine OS: Core</h1>
      <p><strong>The Agentic Workspace for Local Hybrid Intelligence.</strong></p>
      <p align="center">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT">
        <img src="https://img.shields.io/badge/Status-In_Development-orange.svg" alt="Status">
      </p>
      <p>
        <a href="#vision">Vision</a> •
        <a href="#architecture">Architecture</a> •
        <a href="#roadmap">Roadmap</a>
      </p>
    </div>
    
    ---
    
    ## ⚡ The Vision: Beyond Chat
    
    The current local AI ecosystem (Ollama, vLLM, LM Studio) provides incredible access to open-source models, but the UI layer remains stuck in the past. We are still interacting with powerful local models through simple, terminal-like chat boxes.
    
    **Inestine OS: Core** is not a chat wrapper. It is a **Contextual Operating System**. 
    
    Instead of a single, generic interface, Inestine OS provides modular **Agentic Workspaces**. Each workspace dynamically loads the optimal local model into VRAM, mounts specific toolchains (like terminal execution or vision scanning), and isolates memory streams to execute complex tasks without context bleed.
    
    ## 🏗️ Core Architecture
    
    Inestine OS is built on two foundational pillars: **Zero-Cost Hybrid Routing** and the **Unified Async Scheduler**.
    
    ### 1. The Zero-Cost Hybrid Router
    Local hardware is powerful but finite. Inestine OS employs a programmatic routing engine that evaluates cognitive load before inference.
    - **Local Fallback:** The system automatically attempts zero-cost local inference first (e.g., using Llama 8B for lightweight diagnostics or Gemma 7B for privacy-sensitive tasks).
    - **Dynamic Escalation:** If the local model fails to generate a coherent response, or if the router detects a prompt requiring massive architectural reasoning, the system dynamically routes the request to a configurable cloud API (e.g., **OpenAI GPT-4o**, Gemini 1.5 Pro, or Claude 3.5 Sonnet).
    
    ### 2. The Unified Async Scheduler
    Local LLMs can bottleneck system resources. Inestine OS implements a non-blocking Async Scheduler. When an agent is tasked with reading a large repository, running a script, or fetching web data, the UI never freezes. 
    - Tasks are pushed to a background queue.
    - Users can continue interacting with other workspaces.
    - Real-time visual feedback of the async queue proves non-blocking system design.
    
    ## 🚀 Roadmap (Phase 2)
    
    We are actively building the foundational workspaces for the Community Edition release.
    
    - [ ] **The Code Room:** An isolated workspace that mounts your local directory, utilizes AST parsing, and integrates `xterm.js` to allow the loaded model to execute code directly.
    - [ ] **The Vision Room:** Automatically captures your screen buffer, downsamples for efficiency, and streams to a local vision model for real-time UI/UX analysis.
    - [ ] **Pinned Memory Graph:** A visual sidebar that builds a node-graph of persistent facts extracted by the LLM across sessions, proving true stateful memory.
    - [ ] **Dynamic VRAM Unloading:** Seamlessly unload 8B models and load 70B models into VRAM as you switch between workspaces.
    
    ## 🛠️ Installation & Setup
    
    *(Installation instructions and core binaries will be provided upon the Alpha release of Phase 2).*
    
    **Want early access?** Hit the 🌟 **Star** button at the top of this repository to be notified the moment the `Inestine-OS-Core` drops.
    
    ---
    
    <div align="center">
      <i>"Inestine provides the Hull; you provide the Brains."</i><br>
      Designed and Architected by Koby Burkett.
    </div>
