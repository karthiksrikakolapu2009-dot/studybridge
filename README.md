# studybridge_ai_app.py — Complete Flask + SQLite Backend for StudyBridge AI Platform
# Run: pip install flask && python studybridge_ai_app.py

import os, re, sqlite3, uuid
from datetime import datetime
from flask import Flask, request, jsonify, session
from werkzeug.security import generate_password_hash, check_password_hash
from werkzeug.utils import secure_filename

app = Flask(__name__)
app.secret_key = "nikkpartners_studybridge_ai_secret"
UPLOAD_FOLDER = "uploads"
os.makedirs(UPLOAD_FOLDER, exist_ok=True)

DB_PATH = "studybridge_ai.db"

def get_db():
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    return conn

def init_db():
    conn = get_db()
    cur = conn.cursor()
    cur.executescript("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        name TEXT NOT NULL,
        email TEXT UNIQUE NOT NULL,
        password_hash TEXT NOT NULL,
        role TEXT NOT NULL, -- 'student', 'tutor', 'admin'
        photo_path TEXT,
        typing_level INTEGER DEFAULT 1
    );
    CREATE TABLE IF NOT EXISTS faculty_media (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        subject TEXT NOT NULL,
        media_type TEXT NOT NULL, -- 'video' or 'pdf'
        title TEXT NOT NULL,
        file_or_url TEXT NOT NULL,
        uploaded_by TEXT NOT NULL
    );
    CREATE TABLE IF NOT EXISTS live_sessions (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        subject TEXT NOT NULL,
        topic TEXT NOT NULL,
        faculty_name TEXT NOT NULL,
        schedule_time TEXT NOT NULL
    );
    CREATE TABLE IF NOT EXISTS quizzes (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        subject TEXT NOT NULL,
        level INTEGER NOT NULL,
        title TEXT NOT NULL,
        questions_json TEXT NOT NULL,
        created_by TEXT NOT NULL
    );
    CREATE TABLE IF NOT EXISTS typing_grand_tests (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT NOT NULL,
        duration INTEGER NOT NULL, -- 30, 60, 120, 300
        target_wpm INTEGER NOT NULL,
        passage TEXT NOT NULL,
        created_by TEXT NOT NULL
    );
    CREATE TABLE IF NOT EXISTS books (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT NOT NULL,
        author TEXT NOT NULL,
        subject TEXT NOT NULL,
        price_inr INTEGER NOT NULL,
        seller TEXT NOT NULL,
        status TEXT DEFAULT 'Available'
    );
    CREATE TABLE IF NOT EXISTS admin_records (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        student_name TEXT NOT NULL,
        student_email TEXT NOT NULL,
        activity_type TEXT NOT NULL,
        subject_or_test TEXT NOT NULL,
        score_or_wpm TEXT NOT NULL,
        certificate_id TEXT,
        created_at TEXT NOT NULL
    );
    """)
    # Seed default Admin account: admin@nikkpartners.in / admin
    cur.execute("SELECT id FROM users WHERE email = ?", ("admin@nikkpartners.in",))
    if not cur.fetchone():
        cur.execute(
            "INSERT INTO users (name, email, password_hash, role) VALUES (?, ?, ?, ?)",
            ("NikkPartners Admin", "admin@nikkpartners.in", generate_password_hash("admin"), "admin")
        )
    conn.commit()
    conn.close()

def validate_password(password: str) -> bool:
    # At least 10 chars, 1 uppercase letter, contains numbers and alphanumeric chars
    if len(password) < 10:
        return False
    if not re.search(r"[A-Z]", password):
        return False
    if not re.search(r"[0-9]", password):
        return False
    if not re.search(r"[a-zA-Z]", password):
        return False
    return True

@app.route("/api/register", methods=["POST"])
def register():
    name = request.form.get("name", "").strip()
    email = request.form.get("email", "").strip().lower()
    password = request.form.get("password", "")
    role = request.form.get("role", "student")
    if role not in ("student", "tutor"):
        role = "student"

    if not validate_password(password):
        return jsonify({"error": "Password must be 10+ chars with 1 uppercase, numbers & alphanumeric letters."}), 400

    photo = request.files.get("photo")
    photo_path = ""
    if photo and photo.filename:
        fname = secure_filename(f"{uuid.uuid4().hex}_{photo.filename}")
        photo_path = os.path.join(UPLOAD_FOLDER, fname)
        photo.save(photo_path)

    conn = get_db()
    try:
        conn.execute(
            "INSERT INTO users (name, email, password_hash, role, photo_path) VALUES (?, ?, ?, ?, ?)",
            (name, email, generate_password_hash(password), role, photo_path)
        )
        conn.commit()
    except sqlite3.IntegrityError:
        return jsonify({"error": "Email already registered"}), 409
    finally:
        conn.close()
    return jsonify({"message": "Registered successfully"}), 201

@app.route("/api/login", methods=["POST"])
def login():
    data = request.json or {}
    email = data.get("email", "").strip().lower()
    password = data.get("password", "")
    conn = get_db()
    user = conn.execute("SELECT * FROM users WHERE email = ?", (email,)).fetchone()
    conn.close()
    if not user or not check_password_hash(user["password_hash"], password):
        return jsonify({"error": "Invalid email or password"}), 401
    session["user_id"] = user["id"]
    session["role"] = user["role"]
    session["name"] = user["name"]
    session["email"] = user["email"]
    return jsonify({"message": "Logged in", "role": user["role"], "name": user["name"]})

@app.route("/api/media/upload", methods=["POST"])
def upload_faculty_media():
    # Only Faculty (tutor) and Admin can upload Videos & PDFs
    if session.get("role") not in ("tutor", "admin"):
        return jsonify({"error": "Only Faculty and Admins can upload videos or PDFs."}), 403
    subject = request.form.get("subject")
    media_type = request.form.get("media_type") # 'video' or 'pdf'
    title = request.form.get("title")
    url = request.form.get("url", "")
    file = request.files.get("file")
    if file and file.filename:
        fname = secure_filename(f"{uuid.uuid4().hex}_{file.filename}")
        url = os.path.join(UPLOAD_FOLDER, fname)
        file.save(url)
    conn = get_db()
    conn.execute(
        "INSERT INTO faculty_media (subject, media_type, title, file_or_url, uploaded_by) VALUES (?, ?, ?, ?, ?)",
        (subject, media_type, title, url, session.get("name"))
    )
    conn.commit()
    conn.close()
    return jsonify({"message": "Uploaded to student library"})

@app.route("/api/complete-assessment", methods=["POST"])
def complete_assessment():
    data = request.json or {}
    cert_id = f"SB-NP-{uuid.uuid4().hex[:6].upper()}" if data.get("passed") else None
    conn = get_db()
    conn.execute(
        """INSERT INTO admin_records
           (student_name, student_email, activity_type, subject_or_test, score_or_wpm, certificate_id, created_at)
           VALUES (?, ?, ?, ?, ?, ?, ?)""",
        (
            session.get("name", "Student"),
            session.get("email", "student@studybridge.org"),
            data.get("activity_type"),
            data.get("subject_or_test"),
            data.get("metric"),
            cert_id,
            datetime.now().strftime("%Y-%m-%d %H:%M")
        )
    )
    conn.commit()
    conn.close()
    return jsonify({"certificate_id": cert_id, "signed_by": "Owner, NikkPartners"})

@app.route("/api/admin/records", methods=["GET"])
def get_admin_records():
    if session.get("role") != "admin":
        return jsonify({"error": "Admin access only"}), 403
    conn = get_db()
    rows = conn.execute("SELECT * FROM admin_records ORDER BY id DESC").fetchall()
    conn.close()
    return jsonify([dict(r) for r in rows])

if __name__ == "__main__":
    init_db()
    app.run(debug=True, port=5000)
