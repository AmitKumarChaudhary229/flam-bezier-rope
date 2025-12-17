# Interactive Bézier Rope Simulation

## Overview
This project is my submission for the **Flam.ai Software Development Intern assignment**.

It simulates a flexible “rope” using a **cubic Bézier curve**, where the two internal control points respond to mouse movement through a custom **spring–damping physics model**.

The entire system is built from scratch:
- Bézier math is computed manually
- Physics is implemented explicitly
- Rendering is done point-by-point using the Canvas API  

No high-level animation, physics, or Bézier libraries are used.

---

## How to Run
This is a lightweight, single-file implementation.

1. Download or clone the repository
2. Open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari)
3. Move the mouse to interact with the rope

The simulation runs in real time using `requestAnimationFrame` (~60 FPS).

---

## Bézier Curve Mathematics
A **cubic Bézier curve** is defined using four control points:

- **P₀, P₃** → Fixed endpoints  
- **P₁, P₂** → Dynamic control points  

The curve equation is implemented explicitly as:

B(t) = (1−t)³P₀ + 3(1−t)²tP₁ + 3(1−t)t²P₂ + t³P₃


The curve is rendered by sampling `t` from `0 → 1` in steps of `0.01`.

---

## Tangent Computation
To visualize the direction of the curve, tangent vectors are computed using the derivative:

B'(t) = 3(1−t)²(P₁−P₀) + 6(1−t)t(P₂−P₁) + 3t²(P₃−P₂)


The vectors are normalized and rendered as short line segments at selected points along the curve.

---

## Spring–Damping Physics
The two control points (**P₁** and **P₂**) follow the mouse using a spring–damper model inspired by Hooke’s Law.

a = -k · (position − target) − c · velocity


- **Stiffness (k = 0.08)** controls rope tension  
- **Damping (c = 0.15)** stabilizes motion  

Physics updates are scaled using **delta time (`dt`)** to ensure frame-rate independent behavior.

---

## Interaction Design
To prevent control points from collapsing onto the cursor:
- **P₁** targets ~80px left of the mouse
- **P₂** targets ~80px right of the mouse  

This produces a balanced, rope-like deformation.

---

## Files Included
- `index.html` – Complete implementation (HTML, CSS, JS)
- `README.md` – Project explanation
- `demo.mp4` – 30-second screen recording of interaction