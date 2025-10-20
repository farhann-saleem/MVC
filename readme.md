# 🧮 Partial Derivatives & Double Integration in CNNs

### 🔍 Overview
This project bridges **Multivariable Calculus** and **Deep Learning**, showing how **partial derivatives** and **double integrals** form the foundation of **Convolutional Neural Networks (CNNs)**.

---

## 🎯 Objectives
- Visualize a 2D brightness function \( B(x,y) \)
- Compute and interpret **double integration** (total brightness)
- Compute and interpret **partial derivatives** (brightness gradients)
- Connect mathematical concepts to **CNN operations**

---

## 🧩 Case Study 1 — Double Integration
- Function: \( B(x,y) = e^{-(x^2 + y^2)} \)
- Represents brightness intensity over a region.
- The **double integral** of \(B\) gives the *total brightness* (or total activation).

🖼️ *Visualizations:*
- 3D Surface plot of \(B(x,y)\)
- 2D Heatmap (brightness intensity)

📘 Interpretation:
> The highest brightness occurs at the center, decreasing outward — similar to how CNN filters focus on the most activated region of an image.

---

## 🧭 Case Study 2 — Partial Derivatives
- Compute ∂B/∂x and ∂B/∂y
- Show gradient direction and strength — analogous to CNN edge detection.

🖼️ *Visualizations:*
- ∂B/∂x → Detects **vertical edges**
- ∂B/∂y → Detects **horizontal edges**

📘 Interpretation:
> Gradient maps behave like convolution filters. In CNNs, these derivatives are used in backpropagation to adjust weights and detect features.

---

## 🧠 Mathematical Connection to CNNs

| Calculus Concept | CNN Equivalent | Description |
|------------------|----------------|--------------|
| Partial Derivative | Gradient / Backprop | How CNN learns — weight updates |
| Double Integral | Pooling / Summation | Aggregates activation strength |
| Gradient Map | Feature Map | Visual representation of learned patterns |

---

## 🧰 Dependencies
```bash
pip install numpy matplotlib scipy sympy torch seaborn
