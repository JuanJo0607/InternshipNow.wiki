<html><head></head><body><h1>Deliverable 3 – MVP</h1>
<p><strong>Universidad EAFIT – Ingeniería de Sistemas – Proyecto Integrador 1</strong></p>
<hr>
<h2>1. Architecture &amp; Data</h2>
<h3>1.1. Deployment Diagram</h3>
<img src="https://github.com/user-attachments/assets/2eb34726-f96c-4000-badd-1de0172b5cef" alt="Deployment Diagram" style="max-width: 100%; height: auto;" />

<h3>1.2. Component Diagram</h3>
<img src="https://github.com/user-attachments/assets/7634c913-ef00-42bf-8124-ca1e9cc98f72" alt="Deployment Diagram" style="max-width: 100%; height: auto;" />



<h3>1.3. Data Model</h3>
<img src="https://github.com/user-attachments/assets/072f8eed-d93a-4e72-9d1a-8318cb028db9" alt="Deployment Diagram" style="max-width: 100%; height: auto;" />



<hr>
<h2>2. Corporate Image</h2>
# Logo & Slogan
<img width="1024" height="1024" alt="Logo" src="https://github.com/user-attachments/assets/556feb96-5611-42db-a776-79d9dc2ecaf5" />

##  Paleta de colores 

- **Fondo principal (gris claro)**  
  <div style="display:flex; align-items:center; gap:10px;">
    <div style="width:20px; height:20px; background:#F3F4F6; border:1px solid #ccc;"></div>
    <code>#F3F4F6</code>
  </div>

- **Blanco (cards, navbar, contenedores)**  
  <div style="display:flex; align-items:center; gap:10px;">
    <div style="width:20px; height:20px; background:#FFFFFF; border:1px solid #ccc;"></div>
    <code>#FFFFFF</code>
  </div>

- **Negro (texto principal, logo, botones)**  
  <div style="display:flex; align-items:center; gap:10px;">
    <div style="width:20px; height:20px; background:#000000;"></div>
    <code>#000000</code>
  </div>

- **Texto secundario (slogan, descripciones)**  
  <div style="display:flex; align-items:center; gap:10px;">
    <div style="width:20px; height:20px; background:#6B7280;"></div>
    <code>#6B7280</code>
  </div>

- **Gris claro (bordes, inputs, botones secundarios)**  
  <div style="display:flex; align-items:center; gap:10px;">
    <div style="width:20px; height:20px; background:#E5E7EB;"></div>
    <code>#E5E7EB</code>
  </div>

- **Gris medio (texto menos importante)**  
  <div style="display:flex; align-items:center; gap:10px;">
    <div style="width:20px; height:20px; background:#9CA3AF;"></div>
    <code>#9CA3AF</code>
  </div>

- **Gris oscuro (hover, botones activos)**  
  <div style="display:flex; align-items:center; gap:10px;">
    <div style="width:20px; height:20px; background:#374151;"></div>
    <code>#374151</code>
  </div>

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
https://eafit-my.sharepoint.com/:v:/g/personal/jjrestrepc_eafit_edu_co/IQDJyGMvtA2xRYe_e6vZ3QI3AevFoczhLhMHLRdxCjjv5QE?e=TQ0GmK
<hr>
<h2>5. Project Management</h2>
<h3>5.1. Backlog</h3>
[Vínculo al Backlog](https://github.com/users/JuanJo0607/projects/1)
<h3>5.2. Weekly Meetings</h3>
LAs evidencias de las weekly Meeting se encuentran en la wiki.
<h4>Week 1 – [Fecha]</h4>

Member | What did you do last week? | What are you going to do this week? | Any obstacles?
-- | -- | -- | --
Juan Camilo Gómez |   |   |  
Juan Pablo Posso |   |   |  
Juan José Restrepo |   |   |  
Tomas Ospina |   |   |  
Juan Villada |   |   |  


<hr>
