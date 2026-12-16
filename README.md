# QCSC Trieste QuantumTEA Hands-On 2026

Welcome to the hands-on session!
This repository contains a set of Jupyter notebooks designed to introduce the core features of QuantumTEA for simulating quantum many-body systems with tensor networks.

We expect participants to have the following installed on their system:

- Python 3.11
- pip (the Python package manager)

If you do not already have Python 3.11 and pip available, please go to: [Setup from scratch guide](./setup_from_scratch.md)

For this hands-on session, please install QTeaLeaves via `pip` with the following command:

```bash
pip install qtealeaves==1.14.7
```

If you wish to run quantum circuit simulations, install QMatchaTea and QRedTea as well:

```bash
pip install qmatchatea==1.7.2
```

```bash
pip install qredtea==0.5.6
```

If you wish to train tensor network machine learning models, install QChaiTea as well:

```bash
pip install qchaitea==0.1.2
```

To open and run the notebooks, you also need Jupyter:

```bash
pip install notebook
```

Then start Jupyter from inside this repository's folder:

```bash
jupyter notebook
```

This opens Jupyter in your browser, where you can click on any of the notebooks to open it.
