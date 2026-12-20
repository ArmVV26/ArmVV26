<p align="center">
  <img src="./img/banner.svg" alt="Armando Vaquero · Data Engineer @ Cívica" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/armandovaquero/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://armandovaquero.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
</p>

## 🧑🏽 About me

- 💼 Data Engineer at **Cívica** · Granada, Spain
- 🔄 Started out in Full Stack web development; now I work on the data side: SQL, Python, Snowflake and dbt.
- 📚 Currently preparing the **SnowPro Core** and **dbt** certifications.
- ⛰️ Traveling and hiking are still what I love most.

## 🧬 `armando.yml`

```yaml
version: 2

models:
  - name: armando_vaquero
    description: "Data Engineer @ Cívica · Granada, Spain"
    config:
      materialized: incremental   # a bit more every day
    columns:
      - name: role
        description: "Data Engineer (formerly Full Stack Developer)"
        data_tests:
          - not_null
      - name: stack
        description: "SQL · Python · Snowflake · dbt"
      - name: currently_learning
        description: "SnowPro Core · dbt certification"
      - name: gives_up
        data_tests:
          - accepted_values:
              values: [false]
```

## 🚀 Featured project

**[Redata-Project](https://github.com/ArmVV26/Redata-Project)**: ingests Spanish electricity data from Red Eléctrica de España into **Snowflake** and models it with **dbt** in a Bronze → Silver → Gold architecture.

## 🛠️ Tech stack

**Data**

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/-MongoDB-13aa52?style=for-the-badge&logo=mongodb&logoColor=white)

**Backend**

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Django REST Framework](https://img.shields.io/badge/DRF-FF1709?style=for-the-badge)
![NodeJS](https://img.shields.io/badge/node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white)

**Frontend**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Vue.js](https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/css-%23663399.svg?style=for-the-badge&logo=css&logoColor=white)

**Tools**

![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=for-the-badge&logo=figma&logoColor=white)

## 🐍 Contributions

<!-- Needs .github/workflows/snake.yml in this repo (it generates the "output" branch) -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ArmVV26/ArmVV26/output/github-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ArmVV26/ArmVV26/output/github-snake.svg">
  <img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/ArmVV26/ArmVV26/output/github-snake.svg">
</picture>