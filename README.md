# 🚀 1D Rocket Retro-Propulsion Deceleration Simulation

A 1D vertical rocket retro-propulsion (reverse-thrust) deceleration simulator written in C++. This project models momentum and pressure thrust, aerodynamic drag, constant gravity, and real-time propellant mass depletion until vertical descent velocity reaches zero (`dt = 0.01s`).

---

## ✨ Key Features

* **Rocket Propulsion (`ThrustEngine`):**
  * Calculates total thrust using momentum thrust (\(\dot{m}v_e\)) and nozzle pressure thrust (\((p_e - p_0)A_e\)).
  * Tracks constant propellant mass flow rate (ṁ) during engine burn.
* **1D Vertical Flight Dynamics (`ThrustEquation`):**
  * Models net vertical deceleration combining gravitational acceleration (g), aerodynamic drag (\(F_d = \frac{1}{2} C_d \rho A v^2\)), and reverse thrust (T / m).
  * Dynamically updates vehicle mass (m) at every time step (`dt = 0.01s`), increasing deceleration as fuel burns off.
* **Burn Summary & Safety Check:**
  * Detects propellant/vehicle mass depletion before full deceleration.
  * Outputs total burn duration, stopping distance, and total fuel consumed upon reaching zero vertical velocity.

---

## 🛠️ Build & Run

### Prerequisites
* A C++11 (or newer) compiler (`g++`, `clang++`, or MSVC / Visual Studio)

### Compilation
```bash
g++ -O2 -std=c++17 main.cpp -o rocket_1d
```

### Execution
Run the executable and enter the engine and vehicle parameters via standard input:
```bash
./rocket_1d
```

---

## 🧪 Example Input

You can copy and paste the following sample parameters into the console to simulate a vertical retro-propulsion burn:

**1. Engine Parameters (5 values):**
```text
280 2820 80000 101325 0.65
```
*(Fuel consumption rate `280 kg/s`, exhaust velocity `2820 m/s`, exit pressure `80000 Pa`, atmospheric pressure `101325 Pa`, exit area `0.65 m²`)*

**2. Vehicle & Environment Parameters (6 values):**
```text
150 30000 9.81 0.8 1.225 10.75
```
*(Initial descent velocity `150 m/s`, initial total mass `30000 kg`, gravity `9.81 m/s²`, drag coefficient `0.8`, air density `1.225 kg/m³`, reference area `10.75 m²`)*

---

## ⚠️ Modeling Assumptions & Limitations

* **1D Vertical Motion:** Considers purely vertical descent (downward velocity is defined as positive) without horizontal translation or attitude pitch dynamics.
* **Constant Atmosphere & Gravity:** Uses constant ambient pressure, air density, and gravitational acceleration throughout the burn.
* **Euler Integration:** Advances velocity and mass using a fixed time step (`dt = 0.01s`) until vertical velocity reaches `0 m/s`.

---

## 📄 License

This project is open-source and available under the [MIT License](https://mit-license.org).
