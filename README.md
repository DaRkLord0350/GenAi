🗂️ Gemini SQL Query App

This project is a Streamlit application that uses Google Gemini (Gemini-Pro) to convert natural language questions into SQL queries, run them on a local SQLite database (students.db), and display the results in a table.

🚀 Features

Convert English queries → SQL queries using Gemini.

Execute queries on a local SQLite database (students.db).

View results in a Streamlit web interface.

No need for MySQL/Postgres setup — works entirely with SQLite (file-based database).

🛠️ Setup Instructions
1. Clone the repository
git clone <your-repo-url>
cd <your-repo>

2. Create and activate virtual environment (optional but recommended)
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

3. Install dependencies
pip install -r requirements.txt


Your requirements.txt should include:

streamlit
pandas
python-dotenv
google-generativeai

⚙️ Environment Setup

Create a .env file in the project root.

Add your Google API Key:

GOOGLE_API_KEY=your_api_key_here


Get your key from Google AI Studio
.

📂 Database Setup

Run the following to create students.db with sample data:

python sqlite.py


This will:

Create a STUDENTS table with columns: NAME, CLASS, SECTION.

Insert some sample records.

▶️ Run the App

Start Streamlit:

streamlit run sql.py


Then open the link shown in the terminal (usually http://localhost:8501/) in your browser.

📝 Example Queries

"How many students are in the database?"
→ SELECT COUNT(*) FROM STUDENTS;

"Show all students in Gen AI class"
→ SELECT * FROM STUDENTS WHERE CLASS='Gen AI';

"List all students in Section A"
→ SELECT * FROM STUDENTS WHERE SECTION='A';

📌 Notes

No SQL account/server needed — SQLite stores everything in students.db.

If you delete students.db, just re-run sqlite.py to recreate it.

You can extend the database schema by editing sqlite.py.