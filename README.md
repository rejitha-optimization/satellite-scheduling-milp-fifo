# Satellite Download Scheduling using MILP and FIFO

## Overview

This project focuses on the **download interval scheduling problem** in satellite operations, discussed in the given research paper.

The overall satellite scheduling problem consists of two subproblems:
1. Download Interval Scheduling  
2. Constellation Mission Scheduling  

This work includes
- Mathematical modeling of the **download interval scheduling problem** as an MILP
- Generate **satellite-ground station visibility windows**
- Solve the optimization problem using **Pyomo + CBC solver**
- Implement a **FIFO-based greedy algorithm**


---

## Implementation Strategy

### 1. Time Window Generation
- Visibility windows are generated for each satellite-ground station pair
- Time progresses in orbit steps (~92 minutes)
- A probability-based approach is used to simulate visibility windows
- Random perturbations are added to the start time 


### 2. MILP Formulation
The optimization model:
- Determines the start time of each download interval
- Determines the processing time (actual time for download)
- Ensures:
  - No overlap between intervals
  - Setup time constraints
  - Resource feasibility

Due to computational complexity, a **time limit of 300 seconds** is imposed on the CBC solver.


### 3. FIFO-Based Scheduling
A FIFO greedy algorithm is implemented to:
- Process optimized intervals in ascending order of start time
- Construct a feasible execution schedule
- Respect:
  - Time constraints
  - Data and energy constraints

Rejected intervals are also tracked for analysis.

#### Limitations of FIFO Scheduling
- Data is assumed to be **already available onboard**
- No explicit modeling of:
  - Data generation from observation tasks
  - Energy replenishment (e.g., solar charging)
- Visibility windows are **synthetically generated**
---

##  Results and Interpretation

- The MILP produces an **optimized subset of candidate intervals**
- These intervals are sorted and passed as input to the FIFO
- FIFO constructs a feasible execution schedule.


## 📁 Project Structure

- **notebook/**  
  Contains all implementation files and outputs:
  - **satellite_scheduling_TSBLP.ipynb**  
    Main Jupyter notebook with MILP formulation and FIFO implementation
  - **download_schedule.csv**  
    Output of the download interval scheduling problem solved using MILP
  - **flow.png**  
    Flowchart illustrating the FIFO greedy algorithm used in the notebook

- **README.md**  
  Project documentation and explanation
  
## Reference

This work is based on the following paper:

- **Optimization-Based Scheduling Method for Agile Earth-Observing Satellite Constellation** [https://arc.aiaa.org/doi/10.2514/1.I010620]

