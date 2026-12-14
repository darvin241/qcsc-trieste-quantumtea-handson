# Setup From Scratch (Using Conda)

This guide explains how to prepare a clean Python environment for the QuantumTEA hands-on session, starting completely from scratch.  
Follow these steps if you **do not already have Python 3.11 and pip installed** on your system.

---

## 1. Install Conda (Miniforge recommended)

If you don't have conda installed, download **Miniforge** from:

🔗 https://github.com/conda-forge/miniforge

Miniforge is a minimal conda installer that uses the free, community-maintained `conda-forge` channel, so no license or Terms of Service acceptance is needed.

- **Windows:** download and run the `.exe` installer.
- **macOS / Linux:** run the following in a terminal:

  ```bash
  curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
  bash Miniforge3-$(uname)-$(uname -m).sh
  ```

  When the installer asks whether to initialize conda in your shell, answer **yes**, then close and reopen your terminal.

> **Windows users:** run all commands in this guide in the **Miniforge Prompt** (search for it in the Start menu), not in the regular PowerShell or Command Prompt.

To verify that conda is installed:

```bash
conda --version
```

> **Already have Anaconda or Miniconda?** You can use it instead of installing Miniforge. In step 2, create the environment with  
> `conda create -n quantumtea -c conda-forge --override-channels python=3.11`  
> so that only the free `conda-forge` channel is used.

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

---

## 4. Install the hands-on packages

With the `quantumtea` environment **activated**, go back to the [README](./README.md) and run the `pip install` commands there.

> **Important:** every time you open a new terminal, activate the environment again before starting Jupyter:
>
> ```bash
> conda activate quantumtea
> jupyter notebook
> ```
>
> Otherwise Jupyter will not find the QuantumTEA packages.


