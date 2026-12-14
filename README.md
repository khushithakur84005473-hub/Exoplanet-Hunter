# 🪐 Exoplanet Hunter: Transit Light Curve & NASA Data Analysis

An astrophysics data analysis project built in Python using **Pandas** and **Matplotlib** to detect exoplanets via the transit photometry method and identify potentially habitable candidates from live **NASA Exoplanet Archive** data.

## 🔭 Key Features & Workflow
1. **Orbital Period Calculator:** Computes exoplanet orbital periods using Kepler's Third Law ($T^2 \propto a^3$).
2. **Transit Light Curve Modeling:** Visualizes stellar flux dips during planetary transits (modeled on *Kepler-186f*).
3. **Planetary Radius Estimation:** Calculates the planet-to-star radius ratio ($R_p / R_s = \sqrt{\Delta F}$) directly from transit depth.
4. **Live NASA TAP API Integration:** Queries and filters 500+ confirmed exoplanets from the NASA Exoplanet Archive, isolating **92 Earth-sized planets** ($R_p \le 1.5\,R_\oplus$).
5. **Habitable Zone Identification:** Filters and plots potentially habitable exoplanets ($R_p \le 1.6\,R_\oplus$ and equilibrium temperature $200\text{K} - 320\text{K}$), successfully identifying **GJ 1002 b**, **TRAPPIST-1 d**, and **GJ 1061 d**.

## 🛠️ Tools & Libraries Used
* **Python 3** (Google Colab)
* **Pandas** (Data cleaning, API querying, filtering)
* **Matplotlib** (Scientific light curve and scatter plot visualization)
