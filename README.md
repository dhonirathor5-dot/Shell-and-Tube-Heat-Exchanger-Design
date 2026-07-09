# Shell-and-Tube Heat Exchanger Design

Course project for **CHE212 (Prof. Anurag Tripathi)**, IIT Kanpur, done with Group 17. Designs and experimentally validates a **two-shell, four-tube multi-pass shell-and-tube heat exchanger** used to cool hot air with cold water.

## Objective
Design the heat exchanger theoretically, then validate the design by comparing the theoretical and experimentally measured overall heat transfer coefficients (U₀).

## Approach
- **Theoretical design**: derived U₀ using laminar-flow Nusselt correlations for both the tube-side (air) and shell-side (water) heat transfer coefficients, using tube geometry (Dᵢ = 0.006 m, D₀ = 0.0095 m, L = 2 m, aluminium tubes, k = 237 W/m·K).
- **Experiment**: passed hot air (Tₕ,in = 80–82°C) through the tubes and cold water (T꜀,in = 31°C) through the shell at a low, controlled flow rate (water has a much higher specific heat than air, so its flow rate must stay low to get a measurable ΔT), running the setup to steady state.
- **Validation**: computed the experimental U₀ using the **LMTD counter-flow method** from measured inlet/outlet temperatures and compared it against the theoretical prediction.

## Key Results
- Achieved steady-state cooling of air from **82°C → 39.9°C** at a water flow rate of just **3.5 LPH**.
- Measured an **experimental U₀ of 20.79 W/m²K**, validating the theoretical design methodology.

## Repository Contents
- `Heat_Exchanger_Calculations_Group17.docx` — full theoretical + experimental calculations and comparison
- `Heat_Exchanger_Presentation_Group17.pptx` — final presentation slides

## Tools Used
Heat transfer correlations (Nusselt/Dittus-Boelter type), LMTD method, experimental data analysis.

## Author
**Bhavishay** — B.Tech, Chemical Engineering, IIT Kanpur
[LinkedIn](https://www.linkedin.com/in/bhavishay-rathor-a68157338) · [GitHub](https://github.com/dhonirathor5-dot)
