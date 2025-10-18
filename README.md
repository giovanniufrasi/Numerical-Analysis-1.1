# Numerical Analysis – Project 1

This repository contains the Jupyter notebook **`NumericalAnalysis1.1.ipynb`**, developed for the *Numerical Analysis* course (A.Y. 2024/2025, University of Florence).  
The notebook gathers four short projects that implement, test and visualize basic numerical methods in Python.

---

## 📘 Contents (Notebook overview)

### 1. Secant Method for Root Finding
Implementation of the **secant method** with mixed stopping criteria (absolute + relative).  
- Approximate the real root of \(f(x)=x-e^{-x}\).  
- Produce a semilog plot of absolute error vs iterations.  
- Compare behavior for different initial guesses.
  
<img width="1063" height="681" alt="Screenshot 2025-10-18 alle 19 09 44" src="https://github.com/user-attachments/assets/69b32393-ab9a-4b5a-b9c2-bff53d97698d" />
<img width="1116" height="99" alt="Screenshot 2025-10-18 alle 19 10 34" src="https://github.com/user-attachments/assets/8b5ec656-1705-4a5a-b458-e5eb909694e3" />

### 2. Reciprocal-Based Iteration (Inverse Method)
Implementation and study of a **reciprocal-based iterative method** for root approximation.  
- Generate and visualize iteration sequences.  
- Compare convergence speed and stability against the secant method.

<img width="690" height="524" alt="Screenshot 2025-10-18 alle 19 10 53" src="https://github.com/user-attachments/assets/a50b31fe-9d41-483b-ae66-35d3b8e969f7" />
<img width="690" height="538" alt="Screenshot 2025-10-18 alle 19 11 00" src="https://github.com/user-attachments/assets/e64df183-8288-48e5-a20b-6ec158b1053e" />
<img width="1116" height="217" alt="Screenshot 2025-10-18 alle 19 11 09" src="https://github.com/user-attachments/assets/bdf597d3-29b5-463e-95e4-edc7b96e4815" />


### 3. Finite Differences for Second Derivative
Numerical approximation of the **second derivative** using finite difference formulas.  
- Investigate truncation and round-off errors as a function of step size \(h\).  
- Produce error vs \(h\) plots (log-log) and compare theoretical slopes.

<img width="1033" height="498" alt="Screenshot 2025-10-18 alle 19 11 27" src="https://github.com/user-attachments/assets/8bf56adc-f77d-415d-9783-a28b9100f9bd" />


### 4. Cubic Splines Interpolation
Construct and evaluate **piecewise cubic splines** (Natural and Not-a-Knot).  
- Compute spline coefficients and evaluate the spline at arbitrary points.  
- Plot interpolation vs original function and compute discrete infinity norm of the error.

<img width="994" height="527" alt="Screenshot 2025-10-18 alle 19 11 45" src="https://github.com/user-attachments/assets/5e0bded4-a55f-40fe-b506-babf9bdc52ef" />


---

## 🧩 Features
- Compact, well-documented code for each mini-project.  
- Visualizations: semilog error plots, convergence sequences, error-vs-step-size plots, and spline comparison plots.  
- Designed for reproducibility (fixed RNG seeds where applicable).  
- Modular structure so individual sections can be reused for assignments or reports.

---

## 📊 Example Outputs
- `secant_error_plot.png` — semilog plot of absolute error per iteration.  
- `reciprocal_iterations.png` — sequences of iteration points.  
- `error_vs_h.png` — finite-difference error vs step size (log-log).  
- `spline_comparison.png` — spline vs original function and error summary.

*(The notebook generates these figures when the cells are executed.)*
