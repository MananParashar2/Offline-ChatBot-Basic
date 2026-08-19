# Offline-ChatBot-Basic

A completely offline, private chatbot setup that runs locally on Windows using **llamafile** and the **Qwen3-1.7B** LLM. No internet connection or complex python environments required!

> 📦 **Note on Installation:** Because the Large Language Model (GGUF file) and executable total over 1.4 GB, the complete project package cannot be stored in the main source tree. Please download it from the **Releases** section.

---

## 🚀 Quick Start Guide

### 1. Download the Project
* Look at the right-hand panel of this GitHub repository.
* Click on **Releases**, then download the **`start.zip`** file (approx. 1.4 GB).
* Extract the ZIP archive anywhere on your local computer.

### 2. Run the Chatbot
* Open the extracted folder.
* Double-click the **`start.bat`** (Windows Batch File) to launch the chatbot server, wait for 5 minutes.
* A command prompt window will open, and a secure local chatbot interface will automatically launch in your default web browser (usually at `http://127.0.0.1:8080`).

---

## 📁 Included Files & Components

* **`llamafile-0.1.0.5`**: The core executable engine that serves the local web interface and model.
* **`qwen3-1.7b-q4_k_m.gguf`**: The Qwen3 1.7 Billion parameter language model, compressed to 4-bit quantization for fast performance on standard consumer hardware.
* **`start.bat`**: The automated automation script that links the llamafile engine directly to the Qwen3 model with a single click.

---

## 🛠️ System Requirements

* **OS:** Windows 10 or Windows 11
* **Architecture:** x86_64 (Standard Intel/AMD processors)
* **RAM:** 4GB minimum (8GB recommended)
* **Storage:** ~2 GB of free disk space

