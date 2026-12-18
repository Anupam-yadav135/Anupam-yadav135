<img src="./night.svg" width="100%" alt="Anupam Yadav · Backend developer · Pune, India · PICT 2028">

<p align="center">
  <a href="https://www.linkedin.com/in/anupam-p-yadav/"><strong>LinkedIn ↗</strong></a> &nbsp; · &nbsp;
  <a href="mailto:anupamprashantyadav123@gmail.com"><strong>Email ↗</strong></a> &nbsp; · &nbsp;
  <a href="https://github.com/Anupam-yadav135?tab=repositories"><strong>Repositories ↗</strong></a>
</p>

I’m Anupam, an Information Technology student at **Pune Institute of Computer Technology** and Tech Head at **PFISOC**, our finance club. I build the software behind campus events, from the leaderboard people watch during a contest to the attendance records we need afterwards.

### Selected work

<details>
<summary><code>01</code> &nbsp; <strong>IEEE Reverse Coding</strong> &nbsp; · &nbsp; 300 concurrent players</summary>

I built and deployed the quiz platform for a 30-minute live contest. Players could use Hint, Flip and Freeze while the leaderboard updated in real time. The platform stayed online throughout the contest.

I deployed it on AWS with Docker, served it through Nginx and used Certbot for HTTPS.

</details>

<details>
<summary><code>02</code> &nbsp; <strong>PFISOC activity portal</strong> &nbsp; · &nbsp; 2–3 hours down to 10 minutes</summary>

Processing attendance for 100+ students used to take most of an afternoon. I built the APIs that bring event scheduling, attendance and student participation into one portal.

![Attendance processing time before and after the portal](./attendance.svg)

I used Node.js, Express and MongoDB for the portal and Cloudinary for event images.

</details>

<details>
<summary><code>03</code> &nbsp; <strong>Life cycle assessment</strong> &nbsp; · &nbsp; Mining and metallurgy</summary>

I built Python services to process assessment data and keep a history of each project in MongoDB. I connected the FastAPI and Flask services to an AI reporting tool that turned the results into PowerPoint presentations.

</details>

### A round of reverse coding

I’ve solved 400+ problems across CodeChef, Codeforces and LeetCode. Here’s one for you. **What does this return for 13?**

```cpp
int mystery(unsigned n) {
    int steps = 0;
    while (n) {
        n &= n - 1;
        ++steps;
    }
    return steps;
}
```

<details>
<summary>Hint</summary>

Write 13 in binary. Compare its bits with those of 12.

</details>

<details>
<summary>Reveal the answer</summary>

**3.** Each iteration clears the lowest set bit. In binary, the path is <code>1101 → 1100 → 1000 → 0000</code>. The function counts the ones in the original number.

</details>

---

<p align="center"><sub>Interested in capital markets and the systems behind them. Always up for a game of badminton.</sub></p>
