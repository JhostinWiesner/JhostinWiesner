# Hi, I'm Jhostin

**Software Developer · Web Development · Data Tools · Databases**

Systems Engineering student at [Universidad Icesi](https://www.icesi.edu.co/), Cali, Colombia. Building web applications and data tools for the university's Library Department.

---

## Stack

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Material UI](https://img.shields.io/badge/Material_UI-007FFF?style=flat&logo=mui&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white)

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_Database-F80000?style=flat&logo=oracle&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black)

---

## Featured Projects

| Project | Stack | Description |
|---|---|---|
| **Squared²** · [API](https://github.com/JhostinWiesner/finanzas-personales-api) · [Web](https://github.com/JhostinWiesner/finanzas-personales-web) · [Live demo](https://squared-3tek.onrender.com/) | Java · Spring Boot · React · MUI | Personal finance app: accounts, transactions, budgets with alerts, debts, and savings plans shared between users. JWT-secured REST API plus a Thymeleaf admin panel for roles and permissions; React SPA with light and dark themes and a mobile-first layout. Started as a 3-person course project, now maintained on my own. Deployed on Render with PostgreSQL on Neon |
| [**Smart Grid AMI**](https://github.com/JhostinWiesner/smartgrid-ami) | Java · Kafka · ZeroC Ice · PostgreSQL · Docker | Team project: real-time grid telemetry and annual energy-loss analytics, built twice — a synchronous monolith baseline and a distributed version using Broker, async queuing, reliable messaging (outbox + idempotent receiver), Observer and Master-Worker. Benchmarked on a 10-machine lab: 153k readings/s with zero data loss, operator alerts under 0.5 s (p95), and ingestion that keeps running when a processing node is killed. Diagnosed a single-threaded RPC adapter that capped throughput at a third |
| [**CineConecta**](https://github.com/AlejandroMurillo1/CineConecta) | Java · Spring Boot · PostgreSQL · MongoDB · Docker | Team project (5): streaming platform with polyglot persistence: accounts, subscriptions and payments in PostgreSQL; catalog, playback and watchlists in MongoDB. Business rules live in the databases (no overlapping subscriptions via an exclusion constraint plus advisory locks, a deferred trigger requiring exactly one payment, `$jsonSchema` validators) and are tested with Testcontainers. I built the admin back office and both reports (revenue through a read-only PostgreSQL role; consumption joining the two databases with read-only users), the database scripts, failure handling (only the pages that need a downed database fail, with a 503 within 5 s) and a reproducible volume seed the team used to benchmark indexes |
| [**ResumeLens**](https://github.com/JhostinWiesner/ResumeLensCV-Analyzer) | Python · Streamlit | Résumé analyzer that extracts and normalizes qualifications with regular expressions, transducers, and automata, then generates validated HTML profiles · [Live demo](https://panchitos-fc.streamlit.app/) |

---

## Contact

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jhostin-wiesner/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:jhostinwiesner@gmail.com)

---

*Open to software development opportunities and collaborating on web applications and data tools.*
