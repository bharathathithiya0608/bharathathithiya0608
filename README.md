<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bharath | Developer Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;800&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css">

<style>
*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}

:root{
 --bg:#070914;
 --cyan:#00eaff;
 --purple:#a855f7;
 --glass:rgba(255,255,255,.06);
 --border:rgba(255,255,255,.15);
}

body{
 background:var(--bg);
 color:white;
 font-family:Poppins,sans-serif;
 overflow-x:hidden;
}

body::before,body::after{
 content:"";
 position:fixed;
 width:400px;height:400px;
 border-radius:50%;
 filter:blur(140px);
 opacity:.3;
 z-index:-1;
 pointer-events:none;
}

body::before{
 background:var(--cyan);
 top:-150px;left:-120px;
 animation:glow 9s infinite alternate;
}

body::after{
 background:var(--purple);
 bottom:-150px;right:-120px;
 animation:glow 10s infinite alternate-reverse;
}

@keyframes glow{
 to{transform:translate(100px,80px)}
}

.container{width:88%;max-width:1150px;margin:auto}

nav{
 position:sticky;top:0;z-index:100;
 padding:20px 6%;
 display:flex;align-items:center;justify-content:space-between;
 background:rgba(7,9,20,.85);
 backdrop-filter:blur(20px);
 border-bottom:1px solid var(--border);
}

.logo{
 font-family:Orbitron,sans-serif;
 color:var(--cyan);
 text-shadow:0 0 15px var(--cyan);
 font-size:22px;font-weight:800;
}

nav a{
 color:#ddd;text-decoration:none;
 font-size:13px;margin-left:20px;transition:.3s;
}

nav a:hover{color:var(--cyan)}

.hero{
 min-height:85vh;display:flex;
 align-items:center;justify-content:space-between;
 gap:40px;padding:70px 0;
}

.hero-text{max-width:650px}

.tag{
 display:inline-block;padding:9px 16px;
 border:1px solid #00eaff70;border-radius:30px;
 color:var(--cyan);font-size:12px;margin-bottom:25px;
}

h1{
 font-family:Orbitron,sans-serif;
 font-size:clamp(35px,6vw,65px);
 line-height:1.2;
}

.neon{
 color:var(--cyan);
 text-shadow:0 0 18px #00eaff90;
}

.hero h2{color:#c4a5fd;font-size:21px;margin:18px 0}

p{color:#a5b4cc;line-height:1.9;font-size:14px}

.buttons{display:flex;gap:15px;flex-wrap:wrap;margin-top:30px}

.btn{
 display:inline-block;padding:12px 24px;
 border:1px solid var(--cyan);border-radius:9px;
 text-decoration:none;color:var(--cyan);
 font-size:13px;transition:.3s;
}

.btn.primary{
 background:var(--cyan);color:#070914;
 font-weight:700;box-shadow:0 0 20px #00eaff50;
}

.btn:hover{transform:translateY(-5px);box-shadow:0 0 25px #00eaff90}

.profile{
 width:270px;height:270px;border-radius:50%;
 border:2px solid var(--cyan);
 display:flex;align-items:center;justify-content:center;
 box-shadow:0 0 30px #00eaff70,inset 0 0 25px #00eaff30;
 animation:float 4s infinite ease-in-out;
 flex-shrink:0;
}

.profile i{color:var(--cyan);font-size:100px}

@keyframes float{
 50%{transform:translateY(-15px)}
}

section{padding:75px 0}

.heading{
 font-family:Orbitron,sans-serif;
 font-size:27px;text-align:center;margin-bottom:40px;
}

.heading span{color:var(--cyan)}

.glass,.card{
 background:var(--glass);
 border:1px solid var(--border);
 border-radius:18px;
 backdrop-filter:blur(18px);
 -webkit-backdrop-filter:blur(18px);
 box-shadow:0 8px 32px #00000030;
 transition:.4s;
}

.about{padding:35px;text-align:center}

.grid{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(170px,1fr));
 gap:20px;
}

.card{padding:25px 18px;text-align:center}

.card:hover{
 transform:translateY(-9px);
 border-color:var(--cyan);
 box-shadow:0 0 25px #00eaff30;
}

.card i{
 font-size:32px;color:var(--cyan);
 margin-bottom:16px;
 text-shadow:0 0 12px #00eaff80;
}

.card h3{font-size:16px;margin-bottom:10px}

.project{text-align:left;min-height:220px;position:relative;overflow:hidden}

.project h3{color:var(--cyan)}

.project .tech{
 display:inline-block;margin-top:15px;margin-right:7px;
 color:#c4b5fd;font-size:11px;
 border:1px solid #a855f755;
 border-radius:20px;padding:5px 10px;
}

.education{padding:35px;text-align:center}

.education i{color:var(--cyan);font-size:35px;margin-bottom:15px}

.contact{text-align:center}

.socials{margin-top:25px}

.socials a{
 display:inline-flex;width:48px;height:48px;
 align-items:center;justify-content:center;
 border:1px solid var(--cyan);border-radius:50%;
 color:var(--cyan);font-size:21px;margin:8px;
 text-decoration:none;transition:.3s;
}

.socials a:hover{
 background:var(--cyan);color:#070914;
 box-shadow:0 0 25px var(--cyan);
 transform:translateY(-5px);
}

footer{
 padding:25px;text-align:center;
 border-top:1px solid var(--border);
 color:#8491aa;font-size:12px;
}

.reveal{
 opacity:0;transform:translateY(35px);
 transition:.8s ease;
}

.reveal.show{opacity:1;transform:translateY(0)}

@media(max-width:750px){
 nav{padding:18px 5%}
 nav a{font-size:10px;margin-left:8px}
 .hero{flex-direction:column-reverse;text-align:center;padding:60px 0}
 .profile{width:190px;height:190px}
 .profile i{font-size:70px}
 .buttons{justify-content:center}
 section{padding:55px 0}
 .container{width:90%}
}

@media(prefers-reduced-motion:reduce){
 *,*::before,*::after{animation:none!important;transition:none!important}
 .reveal{opacity:1;transform:none}
}
</style>
</head>

<body>

<nav>
 <div class="logo">BHARATH.</div>
 <div>
  <a href="#home">Home</a>
  <a href="#about">About</a>
  <a href="#skills">Skills</a>
  <a href="#projects">Projects</a>
  <a href="#contact">Contact</a>
 </div>
</nav>

<main class="container">

<section class="hero" id="home">
 <div class="hero-text">
  <span class="tag">● FUTURE DEVELOPER</span>
  <h1>Hi, I'm <span class="neon">Bharath</span></h1>
  <h2>Python Developer | Aspiring Data Analyst</h2>
  <p>Passionate about programming, data analytics and technology. I enjoy building practical projects and transforming ideas into meaningful digital solutions.</p>
  <div class="buttons">
   <a href="#projects" class="btn primary">Explore Projects ↗</a>
   <a href="#contact" class="btn">Contact Me</a>
  </div>
 </div>

 <div class="profile">
  <i class="fa-solid fa-user-astronaut"></i>
 </div>
</section>

<section id="about" class="reveal">
 <h2 class="heading">ABOUT <span>ME</span></h2>
 <div class="glass about">
  <p>I'm an Electronics and Communication Engineering student interested in Python development and data analytics. Currently learning Python, SQL, Data Science and web technologies. My goal is to build useful projects and grow as a technology professional.</p>
 </div>
</section>

<section id="skills" class="reveal">
 <h2 class="heading">TECH <span>STACK</span></h2>
 <div class="grid">
  <div class="card"><i class="fa-brands fa-python"></i><h3>Python</h3><p>Programming</p></div>
  <div class="card"><i class="fa-solid fa-database"></i><h3>SQL</h3><p>Database</p></div>
  <div class="card"><i class="fa-solid fa-chart-line"></i><h3>Pandas</h3><p>Data Analysis</p></div>
  <div class="card"><i class="fa-solid fa-calculator"></i><h3>NumPy</h3><p>Data Processing</p></div>
  <div class="card"><i class="fa-solid fa-chart-pie"></i><h3>Matplotlib</h3><p>Visualization</p></div>
  <div class="card"><i class="fa-brands fa-html5"></i><h3>HTML & CSS</h3><p>Web Design</p></div>
 </div>
</section>

<section id="projects" class="reveal">
 <h2 class="heading">FEATURED <span>PROJECTS</span></h2>
 <div class="grid">
  <div class="card project">
   <i class="fa-solid fa-wallet"></i>
   <h3>SplitMate</h3>
   <p>Smart Expense Sharing System to manage group expenses and calculate balances.</p>
   <span class="tech">Python</span>
   <span class="tech">Streamlit</span>
   <span class="tech">SQLite</span>
  </div>

  <div class="card project">
   <i class="fa-solid fa-chart-column"></i>
   <h3>Data Analytics</h3>
   <p>Exploring datasets, identifying patterns and creating meaningful visualizations.</p>
   <span class="tech">Python</span>
   <span class="tech">Pandas</span>
   <span class="tech">NumPy</span>
  </div>
 </div>
</section>

<section class="reveal">
 <h2 class="heading">MY <span>EDUCATION</span></h2>
 <div class="glass education">
  <i class="fa-solid fa-graduation-cap"></i>
  <h3>B.E. Electronics and Communication Engineering</h3>
  <p>M. Kumarasamy College of Engineering</p>
  <p>Expected Graduation: 2028</p>
 </div>
</section>

<section id="contact" class="reveal contact">
 <h2 class="heading">LET'S <span>CONNECT</span></h2>
 <p>Interested in technology, collaboration and learning opportunities?</p>
 <div class="socials">
  <a href="https://github.com/bharathathithiya0608" target="_blank"><i class="fa-brands fa-github"></i></a>
  <a href="https://www.linkedin.com/" target="_blank"><i class="fa-brands fa-linkedin"></i></a>
  <a href="mailto:YOUR_EMAIL@gmail.com"><i class="fa-solid fa-envelope"></i></a>
 </div>
</section>

</main>

<footer>
 © 2026 Bharath | Designed with passion and code.
</footer>

<script>
const observer = new IntersectionObserver(entries => {
 entries.forEach(entry => {
  if(entry.isIntersecting) {
   entry.target.classList.add('show');
  }
 });
}, {threshold:0.15});

document.querySelectorAll('.reveal').forEach(element => {
 observer.observe(element);
});
</script>

</body>
</html>
<div align="center">  <img src="https://github.com/bharathathithiya0608.png" width="160" alt="Bharath Athithiya Profile Photo" />  <h1>Hi, I'm Bharath Athithiya 👋</h1>  <h3>Python Developer | Aspiring Data Analyst</h3>  <p>
    🎓 B.E. Electronics and Communication Engineering Student<br/>
    💻 Interested in Python, Data Science and Data Analytics
  </p>  <a href="https://github.com/bharathathithiya0608">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/bharathathithiya-saravanan-0ba059378">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"/>
  </a>
  <a href="mailto:bharathathithiya31@gmail.com">
    <img src="https://img.shields.io/badge/Gmail-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>---

👨‍💻 About Me

I'm Bharath Athithiya, an Engineering student passionate about programming, data analysis, and emerging technologies.

I enjoy learning new technologies, solving problems, and building practical projects. I'm continuously improving my technical knowledge and exploring ways to apply programming and data-driven solutions to real-world problems.

- 🎓 Pursuing B.E. in Electronics and Communication Engineering.
- 🐍 Interested in Python Development.
- 📊 Exploring Data Analytics and Data Science.
- 🗄️ Interested in Database Management and SQL.
- 🤖 Learning Machine Learning fundamentals.
- 🚀 Building practical projects to improve my technical skills.
- 🌱 Always learning and exploring new technologies.


---

🚀 Technical Skills

Programming Languages

- Python
- SQL

Python Libraries

- Pandas
- NumPy
- Matplotlib
- Seaborn

Data Analytics

- Data Cleaning
- Data Manipulation
- Data Visualization
- Exploratory Data Analysis (EDA)

Web Development

- Streamlit

Database

- SQLite
- MySQL (Learning)

---

📚 Currently Learning

- Advanced Python Programming
- SQL and MySQL
- Machine Learning
- Data Science Fundamentals
- Database Management Systems
- Statistics for Data Analytics
- Data Structures and Algorithms

---

🛠️ Tools & Technologies

- Git
- GitHub
- Visual Studio Code (VS Code)
- Jupyter Notebook
- Anaconda
- Streamlit
- SQLite

---

🎓 Education


- Degree-Bachelor of Engineering (B.E.)
- Department-Electronics and Communication Engineering (ECE)
- College-M.Kumarasamy College of Engineering
- Graduation Year-2028

---

📌 My Projects

1. SplitMate – Smart Expense Sharing System

Technologies: Python · Streamlit · SQLite · Pandas

A web-based expense-sharing application designed to simplify group expense management.

Key Features

- Add and manage group members.
- Record shared expenses.
- Track individual contributions.
- Calculate expense balances.
- Store information using an SQLite database.
- Interactive dashboard for expense management.

Project Goal: To develop a practical application using Python programming, database management, and web application development.

Status: Under Development 🚧

2. Data Analytics Projects

Technologies: Python · Pandas · NumPy · Matplotlib

- Data cleaning and preprocessing.
- Exploratory Data Analysis.
- Data manipulation.
- Statistical analysis fundamentals.
- Data visualization.

🚀 More projects coming soon!

---

🎯 Career Goals

My goal is to become a skilled technology professional by continuously learning, building real-world projects, and improving my technical and analytical abilities.

Areas of Interest

- Python Development
- Data Analytics
- Data Science
- Machine Learning
- Database Management
- Software Development



---

📫 Connect With Me

- GitHub:https://github.com/bharathathithiya0608
- LinkedIn:https://www.linkedin.com/in/bharathathithiya-saravanan-0ba059378
- Email: bharathathithiya31@gmail.com

---

<div align="center">⭐ Thanks for visiting my GitHub profile!

"Learn. Build. Analyze. Innovate. Repeat." 🚀
