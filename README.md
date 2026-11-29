<div align="center">

<img src="assets/banner.png" alt="Shahd Waleed — Data Engineer" width="100%"/>

<br/>

<img src="https://img.shields.io/badge/Role-Data%20Engineer-6252b8?style=flat-square&labelColor=1a1230" alt="Role"/>
<img src="https://img.shields.io/badge/Focus-Pipelines%20%26%20Warehousing-6252b8?style=flat-square&labelColor=1a1230" alt="Focus"/>
<img src="https://img.shields.io/badge/Mindset-Extract%20%E2%96%B8%20Transform%20%E2%96%B8%20Load-f5a35c?style=flat-square&labelColor=1a1230" alt="Mindset"/>

<a href="https://linkedin.com/in/shahd-elazab"><img src="https://img.shields.io/badge/LinkedIn-Connect-6252b8?style=flat-square&logo=linkedin&logoColor=white&labelColor=1a1230" alt="LinkedIn"/></a>
<a href="https://github.com/Shahdwaleed19?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Repositories-6252b8?style=flat-square&logo=github&logoColor=white&labelColor=1a1230" alt="GitHub"/></a>
<a href="mailto:A145shahd@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-f5a35c?style=flat-square&logo=gmail&logoColor=white&labelColor=1a1230" alt="Email"/></a>
<a href="https://shahdwaleed19.github.io/Portfolio-/"><img src="https://img.shields.io/badge/Portfolio-Visit-f5a35c?style=flat-square&logo=githubpages&logoColor=white&labelColor=1a1230" alt="Portfolio"/></a>

</div>

---

## ✦ About Me

I'm **Shahd Waleed Elazab**, a **Data Engineer** and **Computer Science graduate from Suez Canal University**, based in Cairo, Egypt. 🌙

I build **reliable data pipelines** that turn raw, messy data into clean, analytics-ready information. My work covers **ETL/ELT, data ingestion, transformation, data modeling and data warehousing**, using **Python, SQL and PySpark** on **Microsoft Azure**.

On the **DataOps** side, I care about what keeps pipelines healthy in production: automated testing, schema validation, CI/CD, monitoring and alerting.

```sql
SELECT skill, passion_level
FROM   shahd.interests
WHERE  category IN ('Data Engineering', 'DataOps', 'Cloud')
ORDER  BY passion_level DESC;   -- spoiler: they're all MAX
```

---

## 🛠️ Tech Stack

### Languages & Data
<p>
  <img src="https://skillicons.dev/icons?i=python&theme=dark" alt="Python"/>
</p>

<img src="https://img.shields.io/badge/Python-1a1230?style=for-the-badge&logo=python&logoColor=f5a35c"/>
<img src="https://img.shields.io/badge/SQL%20%2F%20T--SQL-1a1230?style=for-the-badge&logo=microsoftsqlserver&logoColor=f5a35c"/>
<img src="https://img.shields.io/badge/PySpark-1a1230?style=for-the-badge&logo=apachespark&logoColor=f5a35c"/>
<img src="https://img.shields.io/badge/Pandas-1a1230?style=for-the-badge&logo=pandas&logoColor=f5a35c"/>

### Big Data & Cloud
<p>
  <img src="https://skillicons.dev/icons?i=azure,linux&theme=dark" alt="Azure, Linux"/>
</p>

<img src="https://img.shields.io/badge/Microsoft%20Azure-1a1230?style=for-the-badge&logo=microsoftazure&logoColor=c9b8ff"/>
<img src="https://img.shields.io/badge/Apache%20Hadoop-1a1230?style=for-the-badge&logo=apachehadoop&logoColor=c9b8ff"/>
<img src="https://img.shields.io/badge/Apache%20Hive-1a1230?style=for-the-badge&logo=apachehive&logoColor=c9b8ff"/>
<img src="https://img.shields.io/badge/HDFS-1a1230?style=for-the-badge&logo=apache&logoColor=c9b8ff"/>

### Tools
<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode&theme=dark" alt="Git, GitHub, VS Code"/>
</p>

### Core Concepts
`ETL / ELT` · `Data Warehousing` · `Star Schema` · `Medallion Architecture` · `Data Quality` · `CI/CD` · `Monitoring` · `Workflow Orchestration`

---

## 💼 Experience

<table>
<tr>
<td width="30%" valign="top"><b>🌙 Jul – Oct 2026</b></td>
<td>
<b>DataOps Engineer Intern</b> · National Telecommunication Institute (NTI), HireReady · Smart Village<br/>
<sub>
▸ Designed and maintained automated DataOps pipelines for ingestion, transformation and delivery<br/>
▸ Integrated automated testing, schema validation and CI/CD for data reliability<br/>
▸ Implemented monitoring and alerting to track pipeline health and bottlenecks<br/>
▸ Managed Microsoft Azure cloud configurations and database connections
</sub>
</td>
</tr>
<tr>
<td width="30%" valign="top"><b>🌙 Apr – Oct 2024</b></td>
<td>
<b>Data Engineer Intern</b> · Digital Egypt Pioneers Initiative (DEPI)<br/>
<sub>
▸ Designed and implemented ETL/ELT workflows for automated ingestion, transformation and storage<br/>
▸ Optimized complex SQL queries for cleaning and structuring relational datasets<br/>
▸ Applied parallel processing and distributed computing concepts to improve efficiency
</sub>
</td>
</tr>
</table>

---

## 📂 Featured Projects

<table>
<tr>
<td width="50%"><a href="https://github.com/Ahmedalihasaballah/sentinel-dq-telecom"><img src="assets/card_sentinel.png" alt="Sentinel DQ Telecom" width="100%"/></a></td>
<td width="50%"><a href="https://github.com/Shahdwaleed19/sql-datawarehouse-project"><img src="assets/card_dw.png" alt="SQL Data Warehouse" width="100%"/></a></td>
</tr>
<tr>
<td width="50%"><a href="https://github.com/Shahdwaleed19/BankingProject"><img src="assets/card_bank.png" alt="Bank Marketing Pipeline" width="100%"/></a></td>
<td width="50%"><a href="https://github.com/Shahdwaleed19/DEPI-project"><img src="assets/card_depi.png" alt="DEPI Data Project" width="100%"/></a></td>
</tr>
</table>

<details>
<summary><b>✦ Sentinel DQ Telecom — Features & technical highlights</b></summary>
<br/>

- **Change data capture**: Postgres (CRM + Billing) streamed with **Debezium** into **Kafka**
- **Databricks lakehouse**: Bronze → quality gate → Silver, with bad rows sent to **quarantine**
- **Data contracts** (YAML) define the quality rules, plus **SCD Type 2** history tracking
- **dbt** models, **Airflow** orchestration and a **Power BI** dashboard
- Duplicate-customer detection with a human **review app**, plus automated tests and runbooks

</details>

<details>
<summary><b>✦ SQL Data Warehouse — Features & technical highlights</b></summary>
<br/>

- **Medallion architecture** in SQL Server: Bronze (raw) → Silver (clean) → Gold (business-ready)
- Loads CRM & ERP CSV files with `BULK INSERT` via stored procedures
- Cleans duplicates, spaces, invalid dates, inconsistent codes and broken sales amounts
- Integrates both systems into a **star schema** (`dim_customers`, `dim_products`, `fact_sales`)
- Data quality test scripts plus a full data catalog and architecture diagrams

</details>

<details>
<summary><b>✦ Bank Marketing Pipeline — Features & technical highlights</b></summary>
<br/>

- End-to-end **big data** pipeline on the Bank Marketing dataset
- Raw data stored in **HDFS**, cleaned and transformed with **PySpark**
- Loaded into a **Hive** staging table, then a Hive data warehouse modeled as a **star schema**
- SQL analytics on marketing campaign performance

</details>

---

## 🎓 Education & Certifications

| | |
|---|---|
| 🎓 **B.Sc. Computer Science** | Faculty of Computers and Informatics, Suez Canal University · 2026 |
| 📜 **Google Data Analytics Professional Certificate** | Google via Coursera · 9-course specialization |

## 🏆 Achievements

| | |
|---|---|
| 🚀 **Galactic Problem Solver** | NASA International Space Apps Challenge · 2023 |
| 🏎️ **Autonomous Track** | Electric Vehicle Rally (EVER Egypt) · 2024 |
| 🏛️ **Graduation Project, A+** | *EXPERIENCE*: interactive 3D reconstruction of the Giza Pyramids · 2026 |

---

## 📊 GitHub Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=Shahdwaleed19&show_icons=true&hide_border=true&bg_color=140e26&title_color=f5a35c&icon_color=c9b8ff&text_color=e8dcff&ring_color=f5a35c" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Shahdwaleed19&layout=compact&hide_border=true&bg_color=140e26&title_color=f5a35c&text_color=e8dcff" alt="Top languages"/>

<img src="https://streak-stats.demolab.com?user=Shahdwaleed19&hide_border=true&background=140e26&ring=f5a35c&fire=f5a35c&currStreakLabel=f5a35c&sideLabels=c9b8ff&dates=8d7ae0&currStreakNum=e8dcff&sideNums=e8dcff&stroke=6252b8" alt="GitHub streak"/>

</div>

---

<div align="center">
<img src="assets/footer.png" alt="Thanks for visiting" width="100%"/>
</div>
