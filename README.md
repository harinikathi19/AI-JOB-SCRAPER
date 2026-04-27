# 🤖 AI Job Tracker

A simple AI-powered job tracking web app built with **Python + Streamlit**.
This project scrapes job listings, stores them in a database, and displays them in a clean UI.

---

## 🚀 Features

* 🔍 Scrape job listings (AI / ML roles)
* 💾 Store jobs in SQLite database
* 📄 View jobs in a Streamlit UI
* ⚡ Simple and fast workflow
* 🧩 Modular project structure

---

## 🗂 Project Structure

```
ai-job-scraper/
│
├── src/
│   ├── db/
│   │   └── database.py
│   ├── scraping/
│   │   └── scrape_all.py
│   ├── ui/
│   │   └── pages/
│   │       ├── jobs.py
│   │       └── scraping.py
│   │   └── main.py
│
├── jobs.db
├── README.md
├── README.llm
└── requirements.txt
```

---

## ⚙️ Installation

1. Clone the repository:

```
git clone <your-repo-url>
cd ai-job-scraper
```

2. Create a virtual environment:

```
python -m venv venv311
```

3. Activate it (Windows PowerShell):

```
venv311\Scripts\activate
```

4. Install dependencies:

```
pip install streamlit
```

---

## ▶️ Run the App

```
streamlit run src/main.py
```

Open your browser:

```
http://localhost:8501
```

---

## 🧪 How It Works

### 🔹 Scraper Page

* Click **"Run Scraper"**
* Jobs are inserted into the SQLite database

### 🔹 Jobs Page

* Displays all stored jobs
* Shows:

  * Title
  * Company
  * Location
  * Link
  * Source

---

## 🗄 Database

* SQLite database: `jobs.db`
* Table: `jobs`

**Fields:**

* id
* title
* company
* location
* link
* source

---

## 🔮 Future Improvements

* 🌐 Real job scraping (LinkedIn / Indeed APIs)
* 🤖 AI job filtering (based on skills)
* 🔔 Notifications for new jobs
* ☁️ Deploy online (Streamlit Cloud)
* 📊 Analytics dashboard

---

## 📌 Notes

* This project currently uses **dummy job data**
* Replace scraper logic in:

```
src/scraping/scrape_all.py
```

to integrate real job scraping

---

##  Acknowledgements

This project is based on work by **Bjorn Melin**.
Modified and extended by **Harini Kathi**.

---

## 👨‍💻 Author

**Harini Kathi**

---



MIT License
(Original author credited as required)
