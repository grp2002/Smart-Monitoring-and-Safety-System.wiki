# Smart Monitoring and Safety System

## 📝 Project Description

**Smart Monitoring and Safety System** is a conceptual design developed in an educational setting. It is a **scalable and modular system**, adaptable to various real-world consumer environments.

In its current scope, this system is demonstrated using a **Raspberry Pi 5**, running **Debian Linux** with software written in **C++**. The system is optimized for real-time performance using an **interrupt-driven flow** and **blocking I/O** design to ensure efficient usage of system resources.

---

## ⚙️ What Does the System Do?

This real-time monitoring system integrates several components to track environmental conditions and alert the user:

### Temperature Monitoring
- Uses **two TMP117 sensors** by Texas Instruments.
- Sensors operate in **continuous conversion mode**, with a **1-second data conversion cycle**.
- On each new reading, the sensor sends an **interrupt signal** to the main program.
- Readings are displayed in a **Qt-based GUI** following an **event-driven callback model**.

### Buzzer Alerts
- An **active 5V buzzer** alerts the user when temperature readings exceed set thresholds (Below Below 15°C & Above 30°C):
  - **Below 15°C** → Cold (🔵 BLUE)
  - **Between 15°C and 30°C** → Normal (🟢 GREEN)
  - **Above 30°C** → Hot (🔴 RED)

### Motion Detection
- Includes a **PIR motion sensor** to detect movement.
- Triggering motion causes the buzzer to beep.
- Motion detection can be **enabled or disabled** via a **manual physical switch**, making it suitable for **security or monitoring applications**.

---

## 🌍 Real-World Applications

This system is well-suited for a variety of use cases:

### Animal Research
- Monitor animal behavior with respect to temperature variations.
- Detect movement to help researchers understand activity patterns.

### Medical Use
- Patient temperature and movement monitoring in hospitals.
- Inspired by **Texas Instruments' TMP117** design considerations for **neonatal care** in U.S. medical settings.

---

## ⏱ Why Real-Time Processing?

The system does **not** rely on stored or pre-processed data. It is designed to:

- Capture environmental data **live**
- Process and present it **immediately** to the user
- Thermo layout is used for conventional view
- Curve graph to visualize the Temperature pattern
- Simple table view to display the time of reading and value
- Use **color-coded feedback** in the GUI for intuitive understanding:
  - 🔴 **Red** → Hot
  - 🟢 **Green** → Normal
  - 🔵 **Blue** → Cold

This ensures the user is always aware of **current conditions**, not past states, which is critical in **medical**, **scientific**, and **security environments**.
