<html><head></head><body><h1>Deliverable 3 – MVP</h1>
<p><strong>Universidad EAFIT – Ingeniería de Sistemas – Proyecto Integrador 1</strong></p>
<hr>
<h2>1. Architecture &amp; Data</h2>
<h3>1.1. Deployment Diagram</h3>
&lt;!-- ![alt](<img width="1381" height="901" alt="01_Vista_Despliegue_S2" src="https://github.com/user-attachments/assets/8a997f71-e1ee-4aa9-8dc7-861e3d0eadb6" />) --&gt;
&lt;!-- Ejemplo: ![Deployment Diagram](url-de-la-imagen) --&gt;
<h3>1.2. Component Diagram</h3>
&lt;!-- Inserta aquí la imagen del diagrama de componentes actualizado --&gt;
&lt;!-- Ejemplo: ![Component Diagram](url-de-la-imagen) --&gt;
<h3>1.3. Data Model</h3>
&lt;!-- Inserta aquí la imagen del modelo relacional actualizado --&gt;
&lt;!-- Ejemplo: ![Data Model](url-de-la-imagen) --&gt;
<hr>
<h2>2. Corporate Image</h2>
<h3>Logo</h3>
&lt;!-- Inserta aquí la imagen del logo --&gt;
<h3>Slogan</h3>
&lt;!-- Escribe aquí el slogan del proyecto --&gt;
<h3>Color Palette</h3>
&lt;!-- Inserta aquí la imagen o descripción de la paleta de colores --&gt;
<h3>Screenshots</h3>
&lt;!-- Inserta aquí capturas de pantalla de las interfaces principales mostrando la identidad de marca --&gt;
<hr>
<h2>3. Repository</h2>
<ul>
<li><strong>Repository:</strong> <a href="https://github.com/JuanJo0607/InternshipNow">InternshipNow</a></li>
</ul>
<h3>Running the project</h3>
<pre><code class="language-bash"># 1. Clone the repository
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
python manage.py loaddata internshipApp/fixtures/job_offers.json

# 6. Run the server
python manage.py runserver
</code></pre>
<hr>
<h2>4. Video</h2>
&lt;!-- Inserta aquí el enlace al video --&gt;
<ul>
<li><strong>Video:</strong> <a href="https://claude.ai/chat/url-del-video">InternshipNow – Deliverable 3</a></li>
</ul>
<hr>
<h2>5. Project Management</h2>
<h3>5.1. Backlog</h3>
&lt;!-- Inserta aquí el enlace al backlog en GitHub Projects o una tabla con los requisitos --&gt;
<h3>5.2. Weekly Meetings</h3>
<h4>Week 1 – [Fecha]</h4>

Member | What did you do last week? | What are you going to do this week? | Any obstacles?
-- | -- | -- | --
Juan Camilo Gómez |   |   |  
Juan Pablo Posso |   |   |  
Juan José Restrepo |   |   |  
Tomas Ospina |   |   |  
Juan Villada |   |   |  


<hr>
<h2>6. Sprint Review</h2>
&lt;!-- El Sprint Review se realiza durante la clase --&gt;</body></html># Deliverable 3 – MVP

**Universidad EAFIT – Ingeniería de Sistemas – Proyecto Integrador 1**

---

## 1. Architecture & Data

### 1.1. Deployment Diagram

<!-- Inserta aquí la imagen del diagrama de despliegue actualizado -->
<!-- Ejemplo: ![Deployment Diagram](url-de-la-imagen) -->

### 1.2. Component Diagram

<!-- Inserta aquí la imagen del diagrama de componentes actualizado -->
<!-- Ejemplo: ![Component Diagram](url-de-la-imagen) -->

### 1.3. Data Model

<!-- Inserta aquí la imagen del modelo relacional actualizado -->
<!-- Ejemplo: ![Data Model](url-de-la-imagen) -->

---

## 2. Corporate Image

### Logo

<!-- Inserta aquí la imagen del logo -->

### Slogan

<!-- Escribe aquí el slogan del proyecto -->

### Color Palette

<!-- Inserta aquí la imagen o descripción de la paleta de colores -->

### Screenshots

<!-- Inserta aquí capturas de pantalla de las interfaces principales mostrando la identidad de marca -->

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
python manage.py loaddata internshipApp/fixtures/job_offers.json

# 6. Run the server
python manage.py runserver
```

---

## 4. Video

<!-- Inserta aquí el enlace al video -->
- **Video:** [[InternshipNow – Deliverable 3](https://claude.ai/chat/url-del-video)](url-del-video)

---

## 5. Project Management

### 5.1. Backlog

<!-- Inserta aquí el enlace al backlog en GitHub Projects o una tabla con los requisitos -->

### 5.2. Weekly Meetings

#### Week 1 – [Fecha]

| Member | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Juan Camilo Gómez | | | |
| Juan Pablo Posso | | | |
| Juan José Restrepo | | | |
| Tomas Ospina | | | |
| Juan Villada | | | |

#### Week 2 – [Fecha]

| Member | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Juan Camilo Gómez | | | |
| Juan Pablo Posso | | | |
| Juan José Restrepo | | | |
| Tomas Ospina | | | |
| Juan Villada | | | |

#### Week 3 – [Fecha]

| Member | What did you do last week? | What are you going to do this week? | Any obstacles? |
|---|---|---|---|
| Juan Camilo Gómez | | | |
| Juan Pablo Posso | | | |
| Juan José Restrepo | | | |
| Tomas Ospina | | | |
| Juan Villada | | | |

### 5.3. Retrospective

| | Answer |
|---|---|
| ✅ What should we **continue** doing? (best practices) | |
| 🚀 What should we **start** doing? (process improvements) | |
| 🛑 What should we **stop** doing? (problems and bottlenecks) | |

---

## 6. Sprint Review

<!-- El Sprint Review se realiza durante la clase -->