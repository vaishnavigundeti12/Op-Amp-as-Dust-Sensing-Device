# Op Amp as a Dust Sensing Device (Analog Air Conditioning Monitor)

A purely analog electronic system designed to monitor and detect dust accumulation in Air Conditioning (AC) filters and airflow paths using an automated threshold comparison framework. 

This project was built and validated using **TinkerCad Simulation** to model real-world analog circuit behavior without a microcontroller.

---

## 🔗 Live Simulation Link
* **Tinkercad Circuit:** [👉 Click here to view and interact with the live simulation](https://www.tinkercad.com/things/jl6vPYGhT9c-dust-sensor-using-op-amp/editel?returnTo=https%3A%2F%2Fwww.tinkercad.com%2Fdashboard)

---

## ⚙️ System Architecture & How It Works
The design operates entirely in the analog domain and processes signals through three distinct sequential stages:

1. **Sensing Stage:** Implemented using a Light Dependent Resistor (LDR) to simulate dust blockages in the air stream. 
   * **Clean Air:** Strong light exposure $\rightarrow$ Low LDR resistance.
   * **Dust Build-up:** Obstructed light path $\rightarrow$ High LDR resistance $\rightarrow$ Generates a small analog voltage variation.
2. **Amplification Stage:** Utilizes an Operational Amplifier (Op-Amp) configured as a **Non-Inverting Amplifier** to securely scale the weak sensor voltage while keeping noise low.
3. **Comparison & Output Stage:** A second Op-Amp serves as a hardware comparator. It evaluates the amplified voltage against a reference voltage tuned via a $10\text{ k}\Omega$ potentiometer.
   * **Dust Alert Condition:** When input voltage exceeds the tuned threshold, the output goes HIGH, triggering the **Red LED** and the **Piezo Buzzer**.
   * **Normal Condition:** When input voltage stays below the threshold, the output stays LOW, and indicators remain silent.

---

## 📊 Simulation Results & Validation

### 🔴 Case 1: Dusty Condition (High Dust / Low Light)
![Dusty Simulation Status]
* *Observation:* High resistance forces a high input voltage. The comparator registers a match, driving the output voltage high to sound the alarm and light the LED.

### 🟢 Case 2: Clean Condition (Clear Air / Bright Light)
![Clean Simulation Status]
* *Observation:* Drop in resistance drops the voltage node below the potentiometer reference threshold. Output cleanly switches off.

---

## 📋 Components
* **Operational Amplifier:** Operational Amplifier Integrated Circuit (e.g., 741 or LM358)
* **Sensor Module:** Photoresistor (LDR)
* **Calibration Control:** Potentiometer
* **Indicators:** 1x Red LED & 1x Piezo Element
* **Passive Elements:** Resistors
* **Power Source:** 9V Battery / Breadboard Setup

---

## 🌍 Sustainability Impact (SDG Alignment)
* **SDG 7 (Affordable and Clean Energy):** Lowers total power consumption by helping AC units run cleanly instead of overworking due to blocked filters.
* **SDG 12 (Responsible Consumption and Production):** Prevents resource waste by introducing predictive, condition-based AC maintenance.
* **SDG 3 (Good Health and Well-being):** Ensures better indoor air quality through real-time dust tracking alerts.

---

## 📚 Credits & References
* **Circuit Source & Implementation Idea:** Built using the design layouts shared by the community creator **Ritzy Gaming** on Tinkercad.

