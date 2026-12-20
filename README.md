# ⚛️ Quantum Playground

**Interactive Quantum Physics Virtual Lab.**

Fire wave packets at barriers, build interference patterns one particle at a time, watch quantum states evolve, collapse them with measurements, spin a qubit on the Bloch sphere and break Bell's inequality. Every simulation is computed live in your browser, with no sign-up and no install.

[Modules](#-modules) · [Features](#-features) · [Run it](#-run-it-locally) · [Deploy](#-deploy-for-free) · [Structure](#-project-structure)

---

## 🧪 Modules

### 1. Tunnelling
A Gaussian wave packet meets a potential barrier, solved in real time with the **Crank–Nicolson** method.
- Particle energy and packet width
- Barrier or step potential, with adjustable height, width and ramp gradient for sloped edges
- Live reflected and transmitted percentages
- **T(E) spectrum** from the exact analytic formula, on a linear or log scale
- Views: probability density or real and imaginary parts, with colour showing the local phase of ψ
- Presets and learning tips

### 2. Double Slit
Particles land one by one and build up an interference pattern.
- Wavelength, number of slits, slit separation, slit width and screen distance
- **Which-path detector** to watch the pattern disappear
- Live intensity curve with the single-slit envelope

`I(θ) = sinc²(πa sinθ/λ) × [sin(Nπd sinθ/λ) / (N sin(πd sinθ/λ))]²`

### 3. States
Stationary states and superpositions in an **infinite well** or a **harmonic oscillator**.
- Pick a single quantum number n, or mix up to three states with their own amplitudes
- Animate the time evolution of Ψ(x, t)

### 4. Measure
Measure position on a chosen state once, 100 or 1,000 times and watch the histogram converge to |Ψ|². A single measurement collapses the state near the measured position.

### 5. Qubit
A single qubit on a 3D **Bloch sphere**.
- Set θ and φ, or start from |0⟩, |1⟩ or |+⟩
- Apply **X, Y, Z, H, S and T** gates with animated rotations
- Measure in the Z basis and compare the results with the theoretical probabilities

`|ψ⟩ = cos(θ/2)|0⟩ + e^{iφ} sin(θ/2)|1⟩`

### 6. Bell (Entangle)
A live **CHSH** experiment: a source sends particle pairs to Alice and Bob.
- Switch between an entangled quantum source |Φ+⟩ and a classical hidden-variable source
- Adjust the four detector angles, or jump to the optimal ones
- Watch S climb past the classical limit of 2 toward the Tsirelson bound of 2√2 ≈ 2.828

`S = |E(a,b) − E(a,b′) + E(a′,b) + E(a′,b′)|`

### 7. Learn
Fourteen concept cards, from the wave function and the Schrödinger equation to entanglement, Bell's theorem and the CHSH inequality, with summaries loaded live from Wikipedia and built-in notes as a fallback.

---

## ✨ Features

- **Real physics, computed live:** numerical solvers and exact formulas, with a Physics Data panel for every module
- **Learning tips** that explain what you are seeing
- **Touch and mouse friendly**, on phones, tablets and desktops
- **Respects reduced motion** settings
- **Private:** no accounts, no tracking, no cookies
- **Single file:** the whole app lives in `index.html`

Units: ħ = m = 1 in Tunnelling; well energies in E₁ = π²ħ²/2mL²; oscillator energies in ħω.

---

## 🚀 Run it locally

No build step and no dependencies. Double-click `index.html`, or serve the folder:

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

---

## 🌐 Deploy for free

The app is fully static, so any static host works.

**GitHub Pages**
1. Create a public repository and upload `index.html`.
2. Go to **Settings → Pages**, choose *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. The site goes live at `https://<username>.github.io/<repo-name>/`.

**Netlify or Cloudflare Pages:** drag and drop the folder, no settings needed.

---

## 🗂 Project structure

```
index.html    the whole app: layout, styles and all seven modules
```

**Tech stack:** HTML, CSS and vanilla JavaScript · Canvas 2D. No frameworks and no external libraries.

---

## 📚 Sources

- Concept notes: [Wikipedia](https://www.wikipedia.org) (CC BY-SA)

> ⚠️ Simulations use simplified one-dimensional models for learning.
