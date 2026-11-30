<h1 align="center">Bonjour, je suis Nathan Talbot 👋</h1>
<h3 align="center">Ingénieur IA @ Infologic · Machine Learning, Deep Learning & Data Engineering</h3>

<p align="center">
  <a href="https://nathan7128.github.io"><img src="https://img.shields.io/badge/Portfolio-nathan7128.github.io-159957?style=flat&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <a href="mailto:nathan.talbot28@gmail.com"><img src="https://img.shields.io/badge/Email-nathan.talbot28%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/nt28"><img src="https://img.shields.io/badge/LinkedIn-nt28-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Lyon-France-555?style=flat&logo=googlemaps&logoColor=white" alt="Lyon, France">
</p>

---

## 🧑‍💻 À propos

Diplômé de **Polytech Clermont** (Ingénierie Mathématique & Data Science, vice-major), je suis **Ingénieur IA chez Infologic** depuis septembre 2026.
Je me définis comme un **profil complet**, capable de mener un projet IA de sa théorie jusqu'à sa mise en service :

- 📐 **La théorie du Machine Learning** : optimisation et descente de gradient, architectures de Deep Learning (CNN, Transformers, RL), méthodes non supervisées comme le clustering ou la PCA
- 🚀 **La mise en production de modèles** : pipelines d'entraînement reproductibles, suivi des expériences avec MLflow, packaging et service des modèles
- 🐳 **Le déploiement logiciel** : API FastAPI, Docker, Kubernetes, CI/CD

Mon parcours m'a fait passer par la recherche en Deep Learning (Université Laval), la data science et le data engineering en entreprise (Michelin), et l'analyse de données dans le sport professionnel (Clermont Foot 63).

---

## 🛠️ Stack technique

**IA & Machine Learning**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat&logo=mlflow&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Agentic%20AI-6E56CF?style=flat)

**Data Engineering**
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat&logo=databricks&logoColor=white)
![Azure Data Factory](https://img.shields.io/badge/Azure%20Data%20Factory-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat&logo=clickhouse&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Polars](https://img.shields.io/badge/Polars-CD792C?style=flat&logo=polars&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

**Dev & MLOps**
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab%20CI-FC6D26?style=flat&logo=gitlab&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++%20%2F%20Qt-00599C?style=flat&logo=cplusplus&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)
![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat&logo=gradio&logoColor=white)

---

## 🚀 Projets phares

### 🗺️ [MobiBERT](https://github.com/Nathan7128/MobiBERT) · Transformers pour données de trajectoires
*Stage de recherche, Université Laval (2025)*
Librairie Python développée de A à Z pour entraîner des Transformers sur des trajectoires GPS, de la préparation des données au déploiement.
- Encodage spatial **GeoHash** + fenêtres glissantes pour transformer les trajectoires en séquences de tokens
- Benchmark **RoBERTa, DeBERTa, ModernBERT** : pré-entraînement MLM puis fine-tuning sur le *Trajectory User Linking*
- Pipeline complète (datasets → tokenizers → modèles) étendant l'écosystème **Hugging Face**, suivi des expériences avec **MLflow**
- Interface d'exploration **Gradio**, conteneurisée avec **Docker Compose**

`PyTorch` `Transformers` `Datasets` `Tokenizers` `MLflow` `Gradio` `Docker`

### 🤖 [mcp-uber-eats-api](https://github.com/Nathan7128/mcp-uber-eats-api) · Chatbot agentique pour restaurateurs
Assistant en langage naturel qui permet à un restaurateur d'interroger ses données Uber Eats (commandes, restaurants, promotions).
- Boucle agentique **LiteLLM** qui choisit les outils à appeler sur un serveur **MCP** (FastMCP)
- Interface **Streamlit**, mode démo avec données fictives, déploiement **Docker**

`MCP` `LiteLLM` `FastMCP` `Streamlit` `Docker`

### ⚽ [Stage-CF63](https://github.com/Nathan7128/Stage-CF63) · Application d'analyse football pour le Clermont Foot 63
*Stage Data Scientist (2024)*
Application **Streamlit** utilisée par le staff technique, construite sur 3 saisons de Ligue 1 / Ligue 2.
- Import et traitement des données des API **StatsBomb** et **SkillCorner**, stockage **SQLite**
- Tableaux de bord des métriques qui distinguent les équipes du haut et du bas de tableau
- Heatmaps des zones clés (débuts d'actions menant à un tir, zones de frappe, centres) et analyse des séquences de passes avant un but

`Pandas` `Streamlit` `SQLite` `Plotly`

### 🎮 [sac-ppo-implementation](https://github.com/Nathan7128/sac-ppo-implementation) · Deep Reinforcement Learning
Implémentation from scratch de **PPO** (GAE, politique gaussienne) et **SAC** (double Q-learning, réglage automatique de l'entropie) sur l'environnement MuJoCo **Hopper-v5**, avec grid search des hyperparamètres.

`PyTorch` `Gymnasium` `MuJoCo`

### 🔭 [LoRA-Depth-Anything](https://github.com/Nathan7128/LoRA-Depth-Anything) · Fine-tuning efficace d'un modèle de vision
Fine-tuning de **Depth Anything V2** via **LoRA** (PEFT) pour estimer la profondeur métrique d'images de pneus Michelin : **δ1 = 97,9 %** et RMSE de 0,14 m sur le jeu de test, sous contrainte de VRAM (FP16, accumulation de gradient).

`PyTorch` `Transformers` `PEFT`

### 💬 [game-reviews-sentiment-analysis](https://github.com/Nathan7128/game-reviews-sentiment-analysis) · NLP *(en cours)*
Scraping des avis Steam d'un jeu (BeautifulSoup, Selenium) et classification de sentiment avec un Transformer Keras, entraîné sur le dataset Steam Reviews.

`Selenium` `BeautifulSoup` `TensorFlow` `NLP`

### 🧩 Code & programmation orientée objet
- [**2048-project**](https://github.com/Nathan7128/2048-project) · le jeu 2048 en **C++ / Qt**, hiérarchie de classes abstraites, diagrammes UML
- [**projet-puissance4**](https://github.com/Nathan7128/projet-puissance4) · Puissance 4 en **Java**, construit autour du polymorphisme
- [**projetJavaPostegreSQL**](https://github.com/Nathan7128/projetJavaPostegreSQL) · application **Java Swing + PostgreSQL** de gestion d'un magasin d'instruments (architecture en couches, HikariCP, généricité)

---

## 💼 Expérience

| Période | Poste | Entreprise |
|---|---|---|
| Sept. 2026 – aujourd'hui | Ingénieur en Intelligence Artificielle | **Infologic** · Lyon |
| Sept. 2025 – Sept. 2026 | Data Scientist (alternance) | **Michelin** · Clermont-Ferrand |
| Mars 2025 – Août 2025 | Stagiaire de recherche en Deep Learning | **Université Laval** · Québec |
| Juin 2024 – Août 2024 | Data Scientist (stage) | **Clermont Foot 63** · Clermont-Ferrand |

<details>
<summary><b>En bref</b></summary>

- **Infologic** : Data Hub pour les clients de l'ERP, valorisé par du Deep Learning prédictif, de l'IA agentique et de la BI
- **Michelin** : Machine Learning (clustering, régression), pipelines Azure Data Factory / Databricks, web app Angular + FastAPI déployée via GitLab CI/CD et Kubernetes
- **Université Laval** : recherche sur les Transformers appliqués aux trajectoires GPS, pipeline MLOps complète (Hugging Face, MLflow, Docker)
- **Clermont Foot 63** : analyse statistique de plusieurs saisons de Ligue 1 / Ligue 2 et application Streamlit pour le staff
</details>

---

## 🎓 Formation

- **Polytech Clermont** · Diplôme d'ingénieur, Ingénierie Mathématique & Data Science, spécialité IA, vice-major (2023 – 2026)
- **Polytech Clermont** · Classe préparatoire PEIP (2021 – 2023)

---

<p align="center">📫 Envie d'échanger sur l'IA, la data ou un projet ? Retrouvez mon <a href="https://nathan7128.github.io">portfolio</a>, écrivez-moi à <a href="mailto:nathan.talbot28@gmail.com">nathan.talbot28@gmail.com</a> ou sur <a href="https://www.linkedin.com/in/nt28">LinkedIn</a>.</p>
