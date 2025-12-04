# Setup From Scratch (Using Conda)

This guide explains how to prepare a clean Python environment for the QuantumTEA hands-on session, starting completely from scratch.  
Follow these steps if you **do not already have Python 3.11 and pip installed** on your system.

---

## 1. Install Conda (Miniconda recommended)

If you don't have conda installed, download **Miniconda** from:

🔗 https://docs.conda.io/en/latest/miniconda.html

Choose the installer for your operating system and follow the installation steps.

To verify that conda is installed:

```bash
conda --version
```

---

## 2. Create a new environment with Python 3.11

Create a clean, isolated environment:

```bash
conda create -n quantumtea python=3.11
```

Activate the environment:

```bash
conda activate quantumtea
```

---

## 3. Make sure pip is installed

Conda environments usually include pip by default, but if needed, install it manually:

```bash
conda install pip
```

Check that pip is available:

```bash
pip --version
```

