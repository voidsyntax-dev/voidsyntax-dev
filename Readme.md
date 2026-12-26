<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,100:22c55e&height=200&section=header&text=Anant%20Mukherjee&fontSize=56&fontColor=ffffff&fontAlignY=38&animation=fadeIn" alt="Anant Mukherjee" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&duration=2400&pause=800&color=2DD4BF&center=true&vCenter=true&width=820&height=60&lines=Chemical+Engineering+%7C+Process+Simulation;Aspen+HYSYS+%26+Aspen+Plus+%7C+Refinery+Plants;Machine+Learning+on+Process+Data" alt="Typing animation" />

<br/><br/>

![](https://img.shields.io/badge/⚗️_Chemical_Engineer-111111?style=for-the-badge&labelColor=0f172a&color=2DD4BF)
![](https://img.shields.io/badge/🛢️_Process_Simulation-111111?style=for-the-badge&labelColor=0f172a&color=0ea5e9)
![](https://img.shields.io/badge/🤖_ML_for_Process_Operations-111111?style=for-the-badge&labelColor=0f172a&color=22c55e)
![](https://img.shields.io/badge/🟢_Open_to_Internships_2027-111111?style=for-the-badge&labelColor=0f172a&color=10B981)

<br/>

![](https://img.shields.io/badge/NIT_Calicut-1E3A8A?style=flat-square&labelColor=0f172a)
![](https://img.shields.io/badge/Class_of_2028-10B981?style=flat-square&labelColor=064E3B)
![](https://img.shields.io/badge/CGPA_8.78%2F10-F59E0B?style=flat-square&labelColor=78350F)
![](https://img.shields.io/badge/anantmukherjee.che%40gmail.com-EA4335?style=flat-square&labelColor=111111)

<br/>

[![Email](https://img.shields.io/badge/Email_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=000)](mailto:anantmukherjee.che@gmail.com)
[![LinkedIn](https://img.shields.io/badge/💼_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=000)](https://www.linkedin.com/in/anant-mukherjee-954b27367/)
[![Portfolio](https://img.shields.io/badge/🌐_ML_Portfolio-000000?style=for-the-badge)](https://voidsyntax-dev.github.io/portfolio/)
[![Process Portfolio](https://img.shields.io/badge/🏭_Process_Portfolio-000000?style=for-the-badge)](https://voidsyntax-dev.github.io/portfolio-process/)
[![Resume](https://img.shields.io/badge/📄_Resume-0ea5e9?style=for-the-badge&labelColor=000)](https://voidsyntax-dev.github.io/portfolio/resume.pdf)

</div>


---

## ⚗️ About Me

```python
class AnantMukherjee:
    def __init__(self):
        self.name       = "Anant Mukherjee"
        self.degree     = "B.Tech, Chemical Engineering · NIT Calicut"
        self.grad_year  = 2028
        self.cgpa       = 8.78
        self.focus      = ["Refinery & Process Simulation", "Heat Integration",
                           "Soft Sensing", "RL Process Control", "Fault Detection"]
        self.internships = ["Reliance Industries (Naphtha Cracker)", "IOCL (Refinery)",
                            "Jubilant Ingrevia (Specialty Chemicals)"]
        self.status     = "🟢 Open to 2027 internships in process engineering and applied ML"

    def mission(self):
        print("Simulate it, measure less, predict more.")
```

I'm a chemical engineering undergraduate at NIT Calicut. I build machine learning for process and plant operations, from soft sensors and reinforcement-learning control to fault detection, backed by refinery simulation and Python-built design tools.

---

## 🏭 Industry Experience

<div align="center">

### 🔥 Intern, Naphtha Cracker Plant · *Reliance Industries Limited*
**VMD Site, Vadodara, Gujarat · Dec 2026**

</div>

- Observed how the **mother NCP plant** sets the operating objectives for the naphtha cracker complex, with each downstream olefins unit depending on its feed rate and product quality.
- Saw how **safety and SOP compliance** are kept central to meeting production targets without compromising plant reliability.

<div align="center">

### 🛢️ Refinery Intern · *Indian Oil Corporation Limited (IOCL)*
**Vadodara, Gujarat · May 2026 – Jul 2026**

</div>

- Studied the configuration and operating objectives of the **Crude (CDU)**, **Vacuum (VDU)**, **Hydrocracker**, **Delayed Coker** and **FCC** units, and mapped the material flows and product routing between them.
- Traced how primary distillation and secondary conversion upgrade crude into fuels, linking each stream to the transportation-fuel and product pools.

<div align="center">

### ⚗️ Production Intern · *Jubilant Ingrevia*
**Savli, Gujarat · Nov 2025 – Dec 2025**

</div>

- Analyzed end-to-end production of aqueous **choline chloride**: raw material handling, concentration-based processing, storage and product routing in a continuous plant.

---

<h2 align="center">🧪 Featured Projects</h2>

<table>
<tr>
<td width="50%" valign="top">

### 🛢️ Crude & Vacuum Refinery Flowsheet

**Tools:** DWSIM, Pinch Analysis, Python

100 kbpd crude and vacuum unit with an 18-exchanger preheat network.

- **US$17.7M** net saving per year vs no heat recovery, **1.3 yr** payback
- Heater duty cut **70%** (150 → 45 MW)

</td>
<td width="50%" valign="top">

### 🛡️ Recover or Warn: Plant Supervision

**Tools:** RL (PPO), MPC, XGBoost

Fault-tolerant supervisor for the Tennessee Eastman benchmark plant.

- Avoids **80–97%** of shutdowns (45% with base control)
- Soft sensor error **1.6–4.9×** lower than the last analyser value

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔍 Which Crudes Need a Full Assay?

**Tools:** scikit-learn, Refinery LP, Conformal Prediction

Estimates crude yields and sulphur from four quick lab tests (182 assays).

- Picks the best of five crudes **74%** of the time (54% on API alone)
- Value lost **$0.27** per barrel, vs $0.80

</td>
<td width="50%" valign="top">

### 📈 Soft Sensor for Ethylbenzene

**Tools:** Aspen Dynamics, scikit-learn

Real-time outlet composition estimates from live plant readings, with a time-ordered split.

- Ethylbenzene **R² = 0.979**, diethylbenzene **R² = 0.892** on held-out data
- **7** models compared, Ridge to MLP

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎛️ RL Control of a Van de Vusse CSTR

**Tools:** PPO, CasADi + IPOPT, PyTorch

MPC-guided PPO controller for a jacketed reactor with dead time and disturbances.

- Matches nonlinear MPC at **0.6 ms** per decision
- **0** temperature-limit breaches across all test sets

</td>
<td width="50%" valign="top">

### 🔧 Shell-and-Tube Exchanger Design Tool

**Tools:** Python, Bell–Delaware, TEMA, pytest

Tested package that sizes heat exchangers, from the command line or in the browser.

- Designed **17** refinery preheat exchangers
- **205** automated tests, including textbook examples

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ☀️ Day-Ahead Solar & Wind Forecasting

**Tools:** LightGBM, pvlib, Quantile Regression

1–24 h forecasts of Belgian solar and wind power from archived ECMWF forecasts.

- Solar error **54%** below clear-sky persistence
- Beats the grid operator on onshore and offshore wind

</td>
<td width="50%" valign="top">

### 🌱 Biodiesel Production Unit

**Tools:** Aspen Plus V15

Alkali-catalysed transesterification plant with methanol recovery.

- **96.4%** one-pass conversion, **94%** methanol recovery
- FAME at **99.7 wt%** (EN 14214)

</td>
</tr>
</table>

---

## 🚀 More Builds

<div align="center">

| Project | Highlights |
|---|---|
| [Predictive Maintenance](https://voidsyntax-dev.github.io/portfolio/#predictive-maintenance) | 11 models on 10,000 records; catches 84% of failures at 95% precision |
| [Tennessee Eastman Fault Detection](https://voidsyntax-dev.github.io/portfolio-process/#tep) | 20 faults, 52 variables; 98.0% of faulty runs detected at 0.20% false alarms |
| [SkillSetu](https://voidsyntax-dev.github.io/portfolio/#skillsetu) | Skill-mastery platform: 36 careers, 262 subskills, 2,000+ questions, AI tutor |
| [MicroLLM](https://voidsyntax-dev.github.io/portfolio/#micro-llm) | 61.5M-parameter GPT-style chat model trained from scratch |
| [Pressure-Gauge Reader](https://voidsyntax-dev.github.io/portfolio/#gauge-reader) | YOLO11 pose model and homography for leak detection |
| [Deep-ML Solutions](https://voidsyntax-dev.github.io/portfolio/#deep-ml) | Hand-written ML and linear-algebra implementations |
| [Lunar Lander](https://github.com/voidsyntax-dev/CSE-Projects/tree/main/Lunar%20Lander) | PPO agent that solves 84% of 200 evaluation seeds |

</div>

---

## 🛠️ Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,cpp,pytorch,sklearn,opencv,ts,nextjs,react,postgres,git,github,vscode,linux,bash&perline=7&theme=dark" alt="Tech Stack"/>

<br/><br/>

![Aspen Plus](https://img.shields.io/badge/Aspen_Plus-0ea5e9?style=for-the-badge&labelColor=111111)
![Aspen HYSYS](https://img.shields.io/badge/Aspen_HYSYS-0ea5e9?style=for-the-badge&labelColor=111111)
![Aspen Dynamics](https://img.shields.io/badge/Aspen_Dynamics-0ea5e9?style=for-the-badge&labelColor=111111)
![DWSIM](https://img.shields.io/badge/DWSIM-0ea5e9?style=for-the-badge&labelColor=111111)
![Pinch Analysis](https://img.shields.io/badge/Pinch_Analysis-0ea5e9?style=for-the-badge&labelColor=111111)
![MATLAB](https://img.shields.io/badge/MATLAB-0076A8?style=for-the-badge&logo=mathworks&logoColor=white&labelColor=111111)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white&labelColor=111111)
![XGBoost](https://img.shields.io/badge/XGBoost-22c55e?style=for-the-badge&labelColor=111111)
![LightGBM](https://img.shields.io/badge/LightGBM-22c55e?style=for-the-badge&labelColor=111111)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white&labelColor=111111)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white&labelColor=111111)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white&labelColor=111111)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white&labelColor=111111)

</div>

---

## 🏅 Credentials & Recognition

- 🎓 **Introduction to OSHA: Safety Standards and Compliance** · Coursera
- 📊 **Excel Basics for Data Analysis** · IBM
- 🏆 **Top 50 Projects Across India** · Atal Innovation Mission (AIM), 2022
- 🥇 **JEE Mains** All India Rank **20,972** · 2024
- 🥇 **JEE Advanced** All India Rank **20,466** · 2024
- 🏅 **International and Zonal Excellence Awards** · SOF Olympiads (Science & Mathematics)

---

<div align="center">

## 📊 GitHub Stats
<div align="center">

<img src="https://streak-stats.demolab.com?user=voidsyntax-dev&theme=transparent&hide_border=true&background=00000000&ring=2DD4BF&fire=0ea5e9&currStreakLabel=ffffff&sideLabels=aaaaaa&border_radius=12" width="65%" alt="GitHub streak" />

<br/><br/>
<img src="https://ghchart.rshah.org/39D353/voidsyntax-dev" alt="Activity graph" />

</div>
<br/><br/>

---

## 🤝 Let's Connect

I'm open to internships in **process engineering, refinery and plant operations, process simulation, and applied ML on plant data.**

[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=000)](mailto:anantmukherjee.che@gmail.com)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/💼_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=000)](https://www.linkedin.com/in/anant-mukherjee-954b27367/)
&nbsp;
[![Portfolio](https://img.shields.io/badge/🌐_Portfolio-000000?style=for-the-badge)](https://voidsyntax-dev.github.io/portfolio/)
&nbsp;
[![Process Portfolio](https://img.shields.io/badge/🏭_Process_Portfolio-000000?style=for-the-badge)](https://voidsyntax-dev.github.io/portfolio-process/)

<br/>

> *"Consistency beats intensity"*

</div>
