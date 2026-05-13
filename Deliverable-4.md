<h1>Deliverable 4 – PMV + Documentation</h1>
<p><strong>Universidad EAFIT – Ingeniería de Sistemas – Proyecto Integrador 1</strong></p>
<hr>

<h2>1. Project Requirements</h2>

<table>
<thead>
<tr>
<th>Requirement Identifier</th>
<th>Requirement Description</th>
<th>Developed (Yes / No)</th>
<th>Sprint</th>
</tr>
</thead>
<tbody>
<tr><td>FR-01</td><td>A user must be able to register in the system as a student or company.</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>FR-02</td><td>A registered user must be able to log in to the system.</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>FR-03</td><td>A student must be able to view and edit their profile (personal information, university, career, skills, bio, CV).</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>FR-04</td><td>A company must be able to view and edit their profile (name, industry, description).</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>FR-05</td><td>An administrator must be able to verify a student's identity.</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>FR-06</td><td>A company must be able to create an internship offer.</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>FR-07</td><td>A student must be able to view available internship offers.</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>FR-08</td><td>A student must be able to apply to an internship offer.</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>FR-09</td><td>The system must send real-time notifications to users via WebSocket.</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>FR-10</td><td>A student must be able to upload their CV in PDF format.</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>FR-11</td><td>The system must match students with offers based on skills.</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>FR-12</td><td>The system must calculate and display a match score between a student and an offer.</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>FR-13</td><td>A company must be able to rank candidates for an offer based on their match score.</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>FR-14</td><td>The system must expose a profile status API endpoint.</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>FR-15</td><td>A company must be able to view metrics about their offers (views, applications, skills demanded).</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>FR-16</td><td> </td><td> </td><td> </td></tr>
<tr><td>FR-17</td><td> </td><td> </td><td> </td></tr>
</tbody>
</table>

<hr>

<h2>2. System Design</h2>

<h3>2.1. Deployment View</h3>
<img src="REEMPLAZAR_URL_DEPLOYMENT" alt="Deployment Diagram" style="max-width: 100%; height: auto;" />

<h3>2.2. Implementation View</h3>
<img src="REEMPLAZAR_URL_COMPONENTS" alt="Component Diagram" style="max-width: 100%; height: auto;" />

<h3>2.3. Data Model</h3>
<img src="REEMPLAZAR_URL_DATAMODEL" alt="Data Model" style="max-width: 100%; height: auto;" />

<hr>

<h2>3. Usability Analysis</h2>

<table>
<thead>
<tr>
<th>Comment / Observation</th>
<th>Possible Improvement Action</th>
<th>Improvement Implementation (Yes / No)</th>
</tr>
</thead>
<tbody>
<tr><td> </td><td> </td><td> </td></tr>
<tr><td> </td><td> </td><td> </td></tr>
<tr><td> </td><td> </td><td> </td></tr>
<tr><td> </td><td> </td><td> </td></tr>
<tr><td> </td><td> </td><td> </td></tr>
</tbody>
</table>

<hr>

<h2>4. Repository</h2>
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

<h2>5. Video</h2>
<p>REEMPLAZAR_URL_VIDEO</p>

<hr>

<h2>6. Project Management</h2>

<h3>6.1. Backlog</h3>
<p><a href="https://github.com/users/JuanJo0607/projects/1">Vínculo al Backlog</a></p>

<h3>6.2. Weekly Meetings</h3>
<p>Las evidencias de las Weekly Meetings se encuentran en la wiki.</p>

