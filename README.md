<img src="./night.svg" width="100%" alt="Anupam Yadav · Backend developer · Pune, India · PICT 2028">

<p align="center">
  <a href="https://www.linkedin.com/in/anupam-p-yadav/"><strong>LinkedIn ↗</strong></a> &nbsp; · &nbsp;
  <a href="mailto:anupamprashantyadav123@gmail.com"><strong>Email ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Anupam-yadav135?tab=repositories"><strong>Repositories ↗</strong></a>
</p>

I’m **Anupam Yadav**, an Information Technology student at **Pune Institute of Computer Technology** and Tech Head at **PFISOC**, our finance club. I built a live quiz platform for IEEE Reverse Coding and an attendance portal for PFISOC. I’ve also worked on Python services that turn environmental assessment data into reports for mining and metallurgy projects.

I’m especially interested in backend engineering and capital markets. I’ve solved **400+ problems** across CodeChef, Codeforces and LeetCode, and mentored first-year students at an IEEE hackathon.

### Selected work

<sub>Open a project for the results, then expand the technical notes to see how it works.</sub>

<details>
<summary><code>01</code> &nbsp; <strong>IEEE Reverse Coding</strong> &nbsp; · &nbsp; 300 concurrent players</summary>

#### A live contest with a real-time leaderboard

I built and deployed the quiz platform for a 30-minute IEEE contest. Players could use Hint, Flip and Freeze while the leaderboard updated live. The platform stayed online for the entire event.

<details>
<summary><strong>How did I deploy the contest?</strong></summary>

| Layer | What I used it for |
| --- | --- |
| Docker | Packaged the quiz app and its dependencies together. |
| AWS | Hosted the application during the contest. |
| Nginx | Routed incoming requests to the application. |
| Certbot | Set up the certificate for HTTPS. |

</details>

</details>

<details>
<summary><code>02</code> &nbsp; <strong>PFISOC activity portal</strong> &nbsp; · &nbsp; 2–3 hours down to 10 minutes</summary>

#### Tracking attendance for 100+ students

I built the APIs that connect our event calendar, attendance records and student participation history. The club can now process attendance in about ten minutes.

![Attendance processing time before and after the portal](./attendance.svg)

<details>
<summary><strong>How does a student’s attendance record work?</strong></summary>

- **Node.js and Express** handle student and admin requests. Admin routes check both the signed-in user and their role.
- **MongoDB and Mongoose** link each attendance record to a student and an event. I use `populate()` to display names in place of database IDs.
- **Multer and Cloudinary** handle event photos. Multer checks the file type and size before the image goes to Cloudinary.

</details>

</details>

<details>
<summary><code>03</code> &nbsp; <strong>Life cycle assessment</strong> &nbsp; · &nbsp; Mining and metallurgy</summary>

#### From assessment data to a presentation

I built Python services that process environmental assessment data, keep a history of each project and pass results to an AI reporting tool.

<details>
<summary><strong>How do the results become a report?</strong></summary>

1. **FastAPI and Flask** expose the services that process assessment data.
2. **MongoDB** stores the results by project so earlier assessments remain available for comparison.
3. I connected those services to the **AI reporting tool** to generate PowerPoint presentations from the results.

</details>

</details>

### Tech stack

<p align="center">
  <img width="388" src="./stack-build.svg" alt="Languages &amp; web — C++ · Python · JavaScript · SQL · HTML · CSS · React · Canvas API">
  <img width="388" src="./stack-api.svg" alt="Backend &amp; data — Node.js · Express · FastAPI · Flask · REST APIs · MongoDB · Mongoose · MySQL">
  <img width="388" src="./stack-ops.svg" alt="Security &amp; deployment — JWT · bcrypt · HttpOnly cookies · RBAC · Docker · AWS · Nginx · Certbot">
  <img width="388" src="./stack-tools.svg" alt="Tools &amp; AI — Git · GitHub · Postman · Multer · Cloudinary · LLMs · RAG · ReportLab">
</p>
