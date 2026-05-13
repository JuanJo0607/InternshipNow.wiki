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
<!-- Sprint 1 -->
<tr><td>US-01</td><td>User registration with roles</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>US-02</td><td>User authentication</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>US-03</td><td>Student profile management</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>US-04</td><td>Company profile management</td><td>Yes</td><td>Sprint 1</td></tr>
<tr><td>US-19</td><td>System administration via Django Admin</td><td>Yes</td><td>Sprint 1</td></tr>
<!-- Sprint 2 -->
<tr><td>US-05</td><td>Student account verification</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>US-06</td><td>Internship offer publication and management</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>US-07</td><td>Advanced internship search</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>US-08</td><td>Internship application and status tracking</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>US-10</td><td>Legal document upload (PDF)</td><td>Yes</td><td>Sprint 2</td></tr>
<tr><td>US-11</td><td>Skills-based matching calculation</td><td>Yes</td><td>Sprint 2</td></tr>
<!-- Sprint 3 -->
<tr><td>US-09</td><td>Automated preselection notifications</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>US-12</td><td>Personalized internship suggestions</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>US-12-FE</td><td>Suggestions visualization interface</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>US-13</td><td>Candidate recommendation for companies</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>US-13-FE</td><td>Suggested candidates panel</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>US-14</td><td>Incomplete profile alerts</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>US-16</td><td>Application status update by companies</td><td>Yes</td><td>Sprint 3</td></tr>
<tr><td>US-16-FE</td><td>Application status and feedback control</td><td>Yes</td><td>Sprint 3</td></tr>
<!-- Sprint 4 -->
<tr><td>US-15</td><td>Company metrics visualization</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-15-FE</td><td>Analytics dashboard</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-17</td><td>Most demanded skills report</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-17-FE</td><td>Most Demanded Skills Report Interface</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-18</td><td>Internship performance tracking</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-18-FE</td><td>Internship Performance Tracking Interface</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-20</td><td>Data export for audits</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-20-FE</td><td>Data Export Interface</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-21</td><td>Career-based profile and offer filtering</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-21-FE</td><td>Career-Based Profile and Offer Filtering Interface</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-09-FE</td><td>Real-time notifications center</td><td>Yes</td><td>Sprint 4</td></tr>
<tr><td>US-14-FE</td><td>Profile completion progress banner</td><td>Yes</td><td>Sprint 4</td></tr>
</tbody>
</table>
<hr>

<h2>2. System Design</h2>
<h3>2.1. Deployment View</h3>
<img alt="Deployment Diagram" src="https://github.com/user-attachments/assets/af4d1c7a-e9d5-4830-a075-9fa12c5ba762" style="max-width: 100%; height: auto;" />
<h3>2.2. Implementation View</h3>
<img alt="Component Diagram" src="https://github.com/user-attachments/assets/aca90046-3b0e-4883-a0d3-ba37715a2c78" style="max-width: 100%; height: auto;" />
<h3>2.3. Data Model</h3>
<img alt="Data Model" src="https://github.com/user-attachments/assets/b0ddd455-2eeb-4a3a-a035-13d1f233f952" style="max-width: 100%; height: auto;" />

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

