<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,100:7c3aed&height=220&section=header&text=Titanic%20Feature%20Engineering&fontSize=44&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%" alt="Banner" />

<h3>Turning raw passenger records into features a model can learn from</h3>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=38BDF8&center=true&vCenter=true&width=620&lines=Look+at+the+data;Fill+the+gaps;Create+new+features;Prove+they+help" alt="Typing animation" />

<br/>

<img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
<img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" />

</div>

---

## 🎯 About

> *"Not everyone aboard the Titanic had the same chance of survival. The data remembers why."*

This is a beginner-friendly project on **feature engineering** using the Titanic passenger dataset. The goal is to turn raw columns into useful signals and check that each one actually helps.

---

## 🧭 The Pipeline

<table align="center">
  <tr>
    <td align="center">🔍<br/><b>Look</b><br/><sub>Explore types & gaps</sub></td>
    <td align="center">🩹<br/><b>Fill</b><br/><sub>Handle missing values</sub></td>
    <td align="center">🔢<br/><b>Encode</b><br/><sub>Words → numbers</sub></td>
    <td align="center">✨<br/><b>Create</b><br/><sub>Build new features</sub></td>
    <td align="center">🧪<br/><b>Test</b><br/><sub>Prove they help</sub></td>
  </tr>
</table>

---

## ✨ Features Built

| Feature | Source | Idea |
|:--|:--|:--|
| `FamilySize` | `SibSp + Parch + 1` | Travelling alone vs with family |
| `IsAlone` | `FamilySize == 1` | A simple yes/no signal |
| `HasCabin` | `Cabin` is not null | Missing data can carry meaning |
| `Title` | Extracted from `Name` | "Mr", "Mrs", "Master" hint at age and status |
| `LogFare` | `log(1 + Fare)` | Tames extreme ticket prices |
| `AgeGroup` | Binned `Age` | Children and adults behaved differently |

---

## 💡 What I Learned

- **Missing values are clues.** Whether a cabin was recorded says something about the passenger.
- **Text hides features.** A name contains a title, and that title carries information.
- **Measure everything.** A feature only stays if it improves the result.
- **Feature engineering is a loop:** *guess → build → measure → repeat.*

---

<details>
<summary><b>🛠️ How to run it (click to expand)</b></summary>

<br/>

1. Clone the repo:
   ```bash
   git clone https://github.com/YOUR_USERNAME/titanic-feature-engineering.git
   ```
2. Install the requirements:
   ```bash
   pip install pandas numpy scikit-learn jupyter
   ```
3. Open `titanic_feature_engineering.ipynb` in Jupyter.
4. Run the cells from top to bottom.

</details>

<details>
<summary><b>🧩 Challenges to try</b></summary>

<br/>

- [ ] Remove `Title` and see how much the score drops
- [ ] Create `FarePerPerson = Fare / FamilySize` and test it
- [ ] Find the feature that surprised you most

</details>

---

## 📚 Dataset

[Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic) on Kaggle. Each row is one passenger, and the target is `Survived` (1 = yes, 0 = no).

---

<div align="center">
### 🌐 [View the live project page](https://sanyamtyagi229.github.io/titanic-feature-engineering/)

⭐ **If this helped you, give it a star!** ⭐

<sub>Built while learning, one feature at a time.</sub>

</div>
