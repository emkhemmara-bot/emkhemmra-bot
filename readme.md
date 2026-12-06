<!--
=====================================================================
 SETUP (this comment is invisible on your profile, safe to keep)
=====================================================================
 1. Replace every YOUR_USERNAME / YOUR_LINK / YOUR_EMAIL in this file.
 2. Create a PUBLIC repo named exactly like your GitHub username.
 3. Save this file as README.md in the repo root.
 4. Create the file  .github/workflows/snake.yml  and paste the YAML below.
 5. Settings > Actions > General > Workflow permissions > "Read and write".
 6. Actions tab > "Generate Contribution Snake" > Run workflow (once).

 ---------------- snake.yml (copy everything below) ----------------
name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 */12 * * *"   # refresh every 12 hours
  workflow_dispatch:          # allows manual run
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - name: Generate snake SVGs
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - name: Push to output branch
        uses: crazy-max/ghaction-github-pages@v3.1.0
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
 ---------------- end of snake.yml ----------------
=====================================================================
-->

<!-- ============ HEADER ============ -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=260&section=header&text=KHEMRA&fontSize=84&fontColor=ffffff&animation=twinkling&fontAlignY=38&desc=Data%20Scientist%20%E2%80%A2%20ML%20Engineer%20%E2%80%A2%20Storyteller&descAlignY=60&descSize=20" width="100%" alt="header"/>

  <a href="https://github.com/YOUR_USERNAME">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2800&pause=800&color=00D4FF&center=true&vCenter=true&width=760&height=55&lines=%E1%9E%9F%E1%9E%BD%E1%9E%9F%E1%9F%92%E1%9E%8F%E1%9E%B8!+I'm+KHEMRA+%F0%9F%91%8B;Turning+messy+data+into+clear+decisions+%F0%9F%93%8A;Training+models.+Shipping+insights.+%F0%9F%A4%96;Machine+Learning+%7C+Analytics+%7C+Visualization;Always+learning.+Always+building.+%F0%9F%9A%80" alt="Typing animation"/>
  </a>

  <br/><br/>

  <img src="https://komarev.com/ghpvc/?username=YOUR_USERNAME&label=Profile%20views&color=0e75b6&style=for-the-badge" alt="views"/>
  <a href="https://linkedin.com/in/YOUR_LINK"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://kaggle.com/YOUR_USERNAME"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white" alt="Kaggle"/></a>
  <a href="https://t.me/YOUR_USERNAME"><img src="https://img.shields.io/badge/Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram"/></a>
</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>

<!-- ============ ABOUT ============ -->
## 👨‍💻 About Me

I'm **KHEMRA**, a data scientist from 🇰🇭 **Phnom Penh, Cambodia**. I dig into messy data, find the pattern hiding inside, and turn it into something people can act on.

<table>
<tr>
<td width="55%" valign="top">

```python
class Khemra:
    role      = "Data Scientist"
    location  = "Phnom Penh, Cambodia 🇰🇭"
    languages = ["Khmer", "English"]

    focus = [
        "Machine Learning",
        "Predictive Analytics",
        "Data Visualization",
    ]

    learning = ["LLMs", "MLOps", "Deep Learning"]

    def ask_me_about(self):
        return ["Python", "SQL", "Dashboards"]

    def status(self):
        return "Building something cool 🚀"
```

</td>
<td width="45%" valign="top">

- 🔭 Working on **[your current project]**
- 🌱 Learning **LLMs, MLOps & Deep Learning**
- 💬 Ask me about **Python, SQL & data viz**
- 🤝 Open to **collaboration & freelance**
- ⚡ Fun fact: **[something memorable]**

<br/>

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="random quote" width="100%"/>

</td>
</tr>
</table>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>

## 🛠️ Tech Stack

<div align="center">

**Languages & Data**

<img src="https://skillicons.dev/icons?i=python,r,postgres,mysql,sqlite&perline=10" alt="languages"/>

**ML & Analytics**

<img src="https://skillicons.dev/icons?i=tensorflow,pytorch,sklearn,pandas,numpy,jupyter&perline=10" alt="ml"/>

**Tools & Cloud**

<img src="https://skillicons.dev/icons?i=git,github,docker,aws,linux,vscode&perline=10" alt="tools"/>

</div>

<details>
<summary><b>📚 More tools I use (click to expand)</b></summary>
<br/>

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)

</details>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>

## 📊 Live GitHub Stats

<div align="center">
  <img height="180" src="https://github-readme-stats.vercel.app/api?username=YOUR_USERNAME&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" alt="stats"/>
  <img height="180" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_USERNAME&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" alt="top languages"/>
  <br/>
  <img src="https://streak-stats.demolab.com?user=YOUR_USERNAME&theme=tokyonight&hide_border=true" alt="streak"/>
  <br/>
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=YOUR_USERNAME&theme=tokyo-night&hide_border=true&area=true" width="100%" alt="activity graph"/>
</div>

## 🐍 Contribution Snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_USERNAME/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_USERNAME/output/github-snake.svg"/>
    <img alt="github contribution snake" src="https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_USERNAME/output/github-snake.svg"/>
  </picture>
</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>

## 🚀 Featured Projects

<table>
<tr>
<td width="33%" valign="top">

### 📉 [Customer Churn Predictor](https://github.com/YOUR_USERNAME/churn-predictor)
Predicts which customers are likely to leave with **90% accuracy**, so teams can act early.

`Python` `Scikit-learn` `XGBoost` `SHAP`

</td>
<td width="33%" valign="top">

### 📈 [Sales Dashboard](https://github.com/YOUR_USERNAME/sales-dashboard)
Interactive dashboard tracking revenue, trends, and regional performance in real time.

`SQL` `Power BI` `DAX`

</td>
<td width="33%" valign="top">

### 💬 [Tweet Sentiment Analysis](https://github.com/YOUR_USERNAME/tweet-sentiment)
Transformer-based NLP pipeline that classifies public sentiment at scale.

`PyTorch` `Hugging Face` `NLP`

</td>
</tr>
</table>

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=YOUR_USERNAME&repo=churn-predictor&theme=tokyonight&hide_border=true" alt="pin 1"/>
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=YOUR_USERNAME&repo=sales-dashboard&theme=tokyonight&hide_border=true" alt="pin 2"/>
  <br/>
  <a href="https://github.com/YOUR_USERNAME?tab=repositories">
    <img src="https://img.shields.io/badge/See_all_projects-%E2%86%92-00D4FF?style=for-the-badge" alt="all projects"/>
  </a>
</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>

## 🗺️ Roadmap

| Goal | Progress |
|---|---|
| 🧠 Deep Learning specialization | ![](https://geps.dev/progress/60) |
| ⚙️ MLOps (MLflow, Docker, CI/CD) | ![](https://geps.dev/progress/40) |
| 🤖 LLMs & RAG applications | ![](https://geps.dev/progress/30) |
| ☁️ AWS certification | ![](https://geps.dev/progress/20) |

## 🏆 Achievements

<div align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=YOUR_USERNAME&theme=tokyonight&no-frame=true&no-bg=true&margin-w=8&column=7" alt="trophies"/>
</div>

## 😄 Random Dev Joke

<div align="center">
  <img src="https://readme-jokes.vercel.app/api?theme=tokyonight&hideBorder" alt="joke"/>
</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="divider"/>

## 🤝 Let's Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/YOUR_LINK)
[![Email](https://img.shields.io/badge/-Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR_EMAIL)
[![Telegram](https://img.shields.io/badge/-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/YOUR_USERNAME)
[![Medium](https://img.shields.io/badge/-Medium-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@YOUR_USERNAME)

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=4000&pause=1500&color=9CA3AF&center=true&vCenter=true&width=600&lines=Without+data%2C+you're+just+another+person+with+an+opinion.;Let's+build+something+together+%F0%9F%A4%9D" alt="closing"/>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=120&section=footer" width="100%" alt="footer"/>

</div>
