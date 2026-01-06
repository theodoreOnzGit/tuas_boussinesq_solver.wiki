Welcome to the tuas_boussinesq_solver wiki!

# TLDR 
This wiki is intended to provide information on:

1. How to use TUAS to construct your own simulations
2. How to use exisitng TUAS simulations such as the CIET Educational Simulator
3. Explain theory and limitations behind the use of TUAS and the simulators provided
4. Give a walkthrough of source code for advanced developer usage, so as to extend TUAS

# Prerequisites for compiling CIET Educational Simulator from source

From a fresh linux mint install, you will need

1. Rustup for Rust 

```
rustup update stable
```

2. libraries 

These are libraries for compiling ciet educational simualtor
```
sudo apt install libopenblas-dev libssl-dev
```