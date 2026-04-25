# Vending Machine Processor

## Overview
This project implements the digital logic and control system for an automated Vending Machine Processor. The core of the system is designed using a Finite State Machine (FSM) that reliably handles coin insertion, tracks user balance, dispenses products, and calculates exact change.

## Features
* **Coin Acceptance & Accumulation:** Synchronizes and debounces coin inputs, maintaining an accurate running balance.
* **State-Driven Logic:** Robust FSM ensuring deterministic transitions between idle, accepting, vending, and change-return states.
* **Automatic Change Calculation:** Subtractor-based datapath that computes exact change when overpayment occurs.
* **Modular Architecture:** Clean separation between the Control Unit (FSM) and the Datapath (Arithmetic/Logic).

## System Architecture
The processor is divided into several interacting modules:
1. **Input Interface:** Handles user inputs (coin insertions, product selections).
2. **Control Unit (FSM):** Tracks transaction states and orchestrates module interactions.
3. **Datapath:** Calculates total inserted amount and computes required change (Balance - Price).
4. **Output Interface:** Drives signals for product dispensing and change return.

## Finite State Machine (FSM) States
* `IDLE`: The machine is on standby, waiting for user interaction. Balance is zero.
* `ACCEPTING`: Coins are being inserted. The internal accumulator updates the running balance.
* `VEND`: A product is selected. If the accumulated balance is greater than or equal to the product price, the product is dispensed.
* `CHANGE`: If the accumulated balance exceeds the product price, the remaining balance is calculated and dispensed as change before returning to the IDLE state.

## Simulation & Verification
The design has been verified using functional simulation. Testbenches cover various edge cases, including:
* Exact payment scenarios.
* Overpayment and subsequent change dispensing.
* Insufficient funds and transaction reset.
