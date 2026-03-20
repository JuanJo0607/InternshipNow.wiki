<html><head></head><body><h1>Deliverable 2 – InternshipNow</h1>
<hr>
<h2>1. Architecture &amp; Data</h2>
<h3>1.1. Deployment Diagram</h3>
<img src="https://github.com/user-attachments/assets/5ca66845-7213-42eb-954e-cf309a8dcbc4" alt="01_Vista_Despliegue">

<h3>1.2. Component Diagram</h3>
<img src="https://github.com/user-attachments/assets/eb38a2f7-c932-4d18-a73a-905d1f441106" alt="02_Diagrama_Componentes">

<h3>1.3. Data Model</h3>
<img src="https://github.com/user-attachments/assets/66255ee8-f876-4bc7-a8ec-310b76dde95e" alt="03_Modelo_Datos">

<hr>
<h2>2. Mockups</h2>
&lt;!-- Inserta aquí las imágenes de los mockups de los requisitos del Sprint 2 --&gt;
&lt;!-- Ejemplo: ![Mockup - Student Offers](url-de-la-imagen) --&gt;
<hr>
<h2>3. Repository</h2>
<ul>
<li><strong>Repository:</strong> <a href="https://github.com/JuanJo0607/InternshipNow">InternshipNow</a></li>
</ul>
<h3>Running the project</h3>
<pre><code class="language-bash">

# 1. Clone the repository
git clone https://github.com/JuanJo0607/InternshipNow.git
cd InternshipNow

# 2. Install dependencies
pip install -r requirements.txt

# 3. Apply migrations
python manage.py migrate

# 4. Load test data (optional)
python manage.py loaddata internshipApp/fixtures/test_users.json
python manage.py loaddata internshipApp/fixtures/job_offers.json

# 5. Run the server
python manage.py runserver
</code></pre>
<hr>
<h2>4. Video</h2>
<ul>
<li><strong>Video:</strong> <a href="https://eafit-my.sharepoint.com/:v:/g/personal/jjrestrepc_eafit_edu_co/IQBaBGWi_fYvQIuw84nx5l8gATpVuN8qaic0wGUldfGI9Ak?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=VgCgwR">InternshipNow Sprint 2</a></li>
</ul>
<hr>
<h2>5. Project Management</h2>

## 1. Architecture & Data

### 1.1. Deployment Diagram

<!-- Inserta aquí la imagen del diagrama de despliegue -->
<!-- Ejemplo: ![Deployment Diagram](url-de-la-imagen) -->

### 1.2. Component Diagram

<!-- Inserta aquí la imagen del diagrama de componentes -->
<!-- Ejemplo: ![Component Diagram](url-de-la-imagen) -->

### 1.3. Data Model

<!-- Inserta aquí la imagen del modelo relacional -->
<!-- Ejemplo: ![Data Model](url-de-la-imagen) -->

---

## 2. Mockups

<!-- Inserta aquí las imágenes de los mockups de los requisitos del Sprint 2 -->
<!-- Ejemplo: ![Mockup - Student Offers](url-de-la-imagen) -->

---

## 3. Repository

- **Repository:** [[InternshipNow](https://github.com/JuanJo0607/InternshipNow)](https://github.com/JuanJo0607/InternshipNow)

### Running the project

```bash
# 1. Clone the repository
git clone https://github.com/JuanJo0607/InternshipNow.git
cd InternshipNow

# 2. Create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate  # Linux/Mac
.venv\Scripts\activate     # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Apply migrations
python manage.py migrate

# 5. Load test data (optional)
python manage.py loaddata internshipApp/fixtures/test_users.json

# 6. Run the server
python manage.py runserver
```

---

## 4. Video

<!-- Inserta aquí el enlace al video -->
- **Video:** [[InternshipNow Sprint 2](https://claude.ai/chat/url-del-video)](url-del-video)

---

## 5. Project Management

### Requirements Status

| ID | Requirement | Status | Sprint | Responsible |
|---|---|---|---|---|
| FR-05 | Student Account Verification | Done | Sprint 2 | |
| FR-06 | Internship Offer Publication | Done | Sprint 2 | |
| FR-07 | Advanced Internship Search | Done | Sprint 2 | |
| FR-08 | Internship Application and Status Tracking | Done | Sprint 2 | |
| FR-10 | Legal Document Upload | Done | Sprint 2 | |
| FR-11 | Skills-Based Matching Calculation | Done | Sprint 2 | |