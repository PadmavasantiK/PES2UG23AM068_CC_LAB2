# Lab 2: Monolithic Architecture - College Fest App

## Project Overview

This project demonstrates a Monolithic Architecture for a College Fest application. All components (Events, Registration, and Checkout) run within a single process. As part of this lab, I identified performance bottlenecks in specific routes and optimized them by removing redundant computational loops.

---

## Optimizations & Theory Answers

### 1. Route: `/events`

* **What was the bottleneck?** The route contained a computational waste loop that executed 3,000,000 iterations (`for i in range(3000000)`). This was a CPU-bound bottleneck that delayed the response for every user trying to view the events list.
* **What change did you make?** I removed the loop logic and the `waste` variable calculation.
* **Why did the performance improve?** By removing the loop, the CPU no longer spends time on useless calculations. This reduces the latency and allows the server to handle more requests per second (RPS) because the event loop is no longer blocked.

### 2. Route: `/my-events`

* **What was the bottleneck?** This route had a "dummy" loop running for 1,500,000 iterations. This created an unnecessary synchronous delay during data retrieval.
* **What change did you make?** I removed the `for _ in range(1500000)` loop and the `dummy` counter.
* **Why did the performance improve?** The "Time to First Byte" (TTFB) was reduced. Removing the loop ensures the application immediately fetches data from the database without waiting for a meaningless counter to finish.

### 3. Checkout Fix

* **The Bug:** A "division by zero" error in the checkout module caused the entire application to crash.
* **The Fix:** Commented out the buggy line in `checkout/__init__.py` to restore functionality.

---

##  How to Run

1. Install dependencies: `pip install -r requirements.txt`
2. Initialize DB: `python insert_events.py`
3. Start Server: `uvicorn main:app --reload`
