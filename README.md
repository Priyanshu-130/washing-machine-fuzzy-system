# Washing Machine Fuzzy Logic System

## 📌 Objective

To design a fuzzy logic system that determines the washing machine cycle time based on:

* Dirt Level
* Load Size

## ⚙️ Inputs

### 1. Dirt Level (Range: 0–10)

* Low
* Medium
* High

### 2. Load Size (Range: 0–10)

* Small
* Medium
* Large

## 🎯 Output

### Wash Time (Range: 0–60 minutes)

* Short
* Medium
* Long

## 🧠 Methodology

* Mamdani Fuzzy Inference System is used.
* Triangular membership functions (`trimf`) are applied for all inputs and output.
* The system evaluates rules based on input combinations and produces a crisp output using defuzzification.

## 📏 Membership Functions

* Dirt Level → Low, Medium, High
* Load Size → Small, Medium, Large
* Wash Time → Short, Medium, Long

(All implemented using triangular membership functions)

## 📜 Fuzzy Rules

1. If Dirt is Low and Load is Small → Time is Short
2. If Dirt is Low and Load is Medium → Time is Short
3. If Dirt is Low and Load is Large → Time is Medium
4. If Dirt is Medium and Load is Small → Time is Medium
5. If Dirt is Medium and Load is Medium → Time is Medium
6. If Dirt is Medium and Load is Large → Time is Long
7. If Dirt is High and Load is Small → Time is Medium
8. If Dirt is High and Load is Medium → Time is Long
9. If Dirt is High and Load is Large → Time is Long

## 📊 Sample Output

For:

* Dirt Level = 7
* Load Size = 8

👉 Wash Time ≈ **41 minutes**

## 📷 Results

The following outputs are generated:

* Membership Function Graphs
* Surface Plot of Output

(Screenshots included in the repository)

## 🛠️ Tools Used

* MATLAB
* Fuzzy Logic Toolbox

## 📁 Files Included

* `washing_machine.m` → MATLAB implementation
* `washing_machine.fis` → Fuzzy system file
* `screenshots/` → Output images

## 👤 Author

Priyanshu Raj
B.Tech CSE
