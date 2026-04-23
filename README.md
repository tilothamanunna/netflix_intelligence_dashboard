🎬 Netflix Intelligence Dashboard






🚀 Live Application
👉 https://tilothama.shinyapps.io/netflix_intelligence_dashboard/

🧠 Project Summary
A production-style interactive Business Intelligence dashboard built using R Shiny to analyze Netflix’s global content library.
This project demonstrates how data-driven platforms like Netflix can extract strategic insights from content data to guide decision-making in content acquisition, regional expansion, and audience targeting.

📊 Key Capabilities
🌍 Global Content Intelligence


Country-wise distribution of Netflix titles


Regional content dominance analysis


📈 Trend Analysis


Content growth over time


Year-wise production patterns


🎬 Content Breakdown


Movies vs TV Shows comparison


Rating distribution analysis


🎭 Genre Intelligence


Most popular genres globally


Content categorization insights


📅 Temporal Insights


Monthly content addition trends


Seasonal content strategy patterns


🔎 Interactive Exploration


Dynamic search functionality


Multi-filter analytics (country, type, rating, year)


Interactive data table exploration



🛠️ Tech Stack
Frontend / UI


Shiny (R Web Framework)


HTML/CSS (custom UI styling)


Data Processing


tidyverse (dplyr, tidyr, ggplot2)


stringr (text manipulation)


lubridate (date processing)


readr (data ingestion)


Visualization


Plotly (interactive charts)


ggplot2 (static visualization engine)


DT (interactive tables)



📁 Dataset Information
Netflix Movies and TV Shows dataset containing:


Title


Type (Movie / TV Show)


Country


Release Year


Rating


Date Added



📸 Dashboard Preview

Add screenshot here for recruiter impact

![Dashboard Preview](images/dashboard.png)

⚙️ How to Run Locally
# Install required packagesinstall.packages(c(  "shiny", "tidyverse", "plotly",  "DT", "lubridate", "stringr", "readr"))# Run applicationshiny::runApp()

🧩 Project Architecture
Data Source → Cleaning (tidyverse) → Transformation → Visualization (ggplot2/plotly) → Shiny UI → Deployment (shinyapps.io)

💼 Business Value
This dashboard simulates a real-world streaming analytics platform, enabling:


Data-driven content strategy decisions


Regional content optimization


Audience preference analysis


Strategic content acquisition insights



👩‍💻 Author
Tilothama Nunna
Data Analyst | Ex-Mainframe Engineer (Capgemini, ANZ Bank)
M.S. Information Systems – University of Memphis

📌 Key Highlights
✔ Built full-stack interactive analytics application
✔ Applied end-to-end data pipeline (cleaning → visualization → deployment)
✔ Designed BI-style dashboard for real-world business use case
✔ Deployed production-ready Shiny web application

⭐ If you like this project


⭐ Star the repository


🍴 Fork it


🔗 Share feedback or suggestions


