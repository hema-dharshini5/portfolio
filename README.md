# Ex01 Portfolio
## Name: Hema Dharshini N
## Date:26:07:26

## AIM
To create a Portfolio using HTML and CSS.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for introduction, about, projects, and contact details.

### STEP 5
Define global styles for fonts, colors, and layout.

### STEP 6
Style the header, navigation bar, and sections.

### STEP 7
Use Flexbox or CSS Grid for layout design.

### STEP 8
Add hover effects and transitions for interactivity.

### STEP 9
Add Images and Media.

### STEP 10
Use optimized images for a professional look.

### STEP 11
Open the HTML file in a browser to check layout and functionality.

### STEP 12
Fix styling issues and refine content placement.

### STEP 13
Deploy the Portfolio.

### STEP 14
Upload to GitHub Pages for free hosting.

## PROGRAM
## HtML
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hema Dharshini | Portfolio</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&family=Roboto:wght@300;400&display=swap" rel="stylesheet">
<link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- Navigation Bar -->
  <header class="navbar">
    <div class="logo">Hema<span>.dev</span></div>
    <nav>
      <ul class="nav-links">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#experience">Experience</a></li>
        <li><a href="#projects">Projects</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Introduction / Hero Section -->
  <section id="home" class="hero">
    <div class="hero-content">
      <img src="hema.png" alt="Profile Photo" class="profile-img">
      <h1>Hi, I'm Hema Dharshini</h1>
      <p class="tagline">
        Information Technology student skilled in UI/UX design, MERN stack development,
        and AI-based projects — passionate about digital transformation.
      </p>
      <a href="#contact" class="btn">Get In Touch</a>
    </div>
  </section>

  <!-- About Section -->
  <section id="about" class="about">
    <h2>About Me</h2>
    <div class="about-content">
      <p>
        Enthusiastic Information Technology student with strong analytical, problem-solving,
        and collaboration skills. Experienced in UI/UX design, MERN stack development, and
        AI-based projects, with a demonstrated ability to adapt, lead, and work with
        cross-functional teams. Eager to contribute to digital transformation initiatives and
        learn from global business and technology leaders.
      </p>

      <div class="education">
        <h3>Education</h3>
        <p><strong>Saveetha Engineering College</strong> — B.Tech in Information Technology (Sep 2023 – May 2027), CGPA: 7.98</p>
        <p><strong>Bethel Matric Hr Sec School</strong> — Graduated Sep 2023, Cumulative %: 84</p>
      </div>

      <div class="skills">
        <span>Java</span>
        <span>Python</span>
        <span>HTML5</span>
        <span>CSS3</span>
        <span>JavaScript</span>
        <span>React</span>
        <span>MERN Stack</span>
        <span>Figma</span>
        <span>Git &amp; GitHub</span>
        <span>MySQL</span>
        <span>MongoDB</span>
      </div>
    </div>
  </section>

  <!-- Experience Section -->
  <section id="experience" class="experience">
    <h2>Experience</h2>
    <div class="experience-grid">

      <div class="experience-card">
        <h3>UI/UX Design Intern</h3>
        <span class="exp-meta">Retech Solutions Pvt. Ltd. &nbsp;|&nbsp; 02 Jan 2025 – 31 Jan 2025</span>
        <ul>
          <li>Designed and developed user-friendly layouts for web and mobile applications using Figma.</li>
          <li>Collaborated with developers to ensure pixel-perfect UI implementation and design consistency.</li>
          <li>Improved user experience through usability testing and interactive prototypes.</li>
        </ul>
      </div>

      <div class="experience-card">
        <h3>Inplant Training</h3>
        <span class="exp-meta">Nextskill Technology Pvt. Ltd. &nbsp;|&nbsp; 1 Jul 2024 – 15 Jul 2024</span>
        <ul>
          <li>Gained hands-on experience building websites with HTML, CSS, and JavaScript.</li>
          <li>Strengthened practical web development knowledge and exposure to key industry practices.</li>
        </ul>
      </div>

    </div>
  </section>

  <!-- Projects Section -->
  <section id="projects" class="projects">
    <h2>My Projects</h2>
    <div class="project-grid">

      <div class="project-card">
        <img src="https://via.placeholder.com/300x180?text=E-Commerce+App" alt="E-Commerce Mobile App Design">
        <h3>E-Commerce Mobile App Design</h3>
        <p>Designed a modern e-commerce mobile app for online shopping across various categories, focused on a clean, intuitive, and responsive UI to enhance the shopping experience.</p>
        <p class="tech-used"><strong>Tools:</strong> Figma</p>
      </div>

      <div class="project-card">
        <img src="https://via.placeholder.com/300x180?text=InscribeAI" alt="InscribeAI Blogging Platform">
        <h3>InscribeAI – Intelligent Blogging Platform</h3>
        <p>A full-stack MERN application that generates, optimizes, and personalizes blog content using NLP, with the Gemini API powering AI-driven content creation and a secure Node.js/Express/MongoDB backend.</p>
        <p class="tech-used"><strong>Tools:</strong> MongoDB, Express, React, Node.js, Gemini API</p>
      </div>

    </div>
  </section>

  <!-- Contact Section -->
  <section id="contact" class="contact">
    <h2>Contact Me</h2>
    <p>Have a project in mind? Let's talk.</p>
    <div class="contact-details">
      <p>📧 hemanhemadharshini@gmail.com</p>
      <p>📞 9042789373</p>
      <p>📍 Vellore, Tamil Nadu</p>
    </div>
    <div class="social-links">
      <a href="#" target="_blank" rel="noopener">LinkedIn</a>
      <a href="#" target="_blank" rel="noopener">GitHub</a>
    </div>
  </section>

  <footer>
    <p>&copy; 2026 Hema Dharshini. All rights reserved.</p>
  </footer>

  <script src="script.js"></script>
</body>
</html>
```
## CSS
```
/* ---------- Global Styles ---------- */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Roboto', sans-serif;
  color: #2c2c2c;
  line-height: 1.6;
  scroll-behavior: smooth;
}

h1, h2, h3 {
  font-family: 'Poppins', sans-serif;
}

a {
  text-decoration: none;
  color: inherit;
}

ul {
  list-style: none;
}

section {
  padding: 80px 10%;
}

/* ---------- Navigation Bar ---------- */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 10%;
  background-color: #1f2937;
  position: sticky;
  top: 0;
  z-index: 100;
}

.logo {
  font-size: 1.5rem;
  font-weight: 700;
  color: #ffffff;
}

.logo span {
  color: #38bdf8;
}

.nav-links {
  display: flex;
  gap: 30px;
}

.nav-links a {
  color: #e5e7eb;
  font-weight: 400;
  transition: color 0.3s ease;
}

.nav-links a:hover,
.nav-links a.active {
  color: #38bdf8;
}

/* ---------- Hero Section ---------- */
.hero {
  background: linear-gradient(135deg, #1f2937, #374151);
  color: #ffffff;
  text-align: center;
  padding: 100px 10%;
}

.profile-img {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  border: 4px solid #38bdf8;
  margin-bottom: 20px;
  object-fit: cover;
}

.hero h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
}

.tagline {
  font-size: 1.1rem;
  color: #d1d5db;
  margin-bottom: 25px;
}

.btn {
  display: inline-block;
  background-color: #38bdf8;
  color: #1f2937;
  padding: 12px 30px;
  border-radius: 30px;
  font-weight: 600;
  transition: transform 0.3s ease, background-color 0.3s ease;
}

.btn:hover {
  background-color: #0ea5e9;
  transform: translateY(-3px);
}

/* ---------- About Section ---------- */
.about {
  background-color: #f9fafb;
  text-align: center;
}

.about h2 {
  font-size: 2rem;
  margin-bottom: 25px;
  color: #1f2937;
}

.about-content p {
  max-width: 700px;
  margin: 0 auto 25px;
  color: #4b5563;
}

.education {
  max-width: 700px;
  margin: 0 auto 30px;
  text-align: left;
  background-color: #ffffff;
  border-left: 4px solid #38bdf8;
  padding: 18px 22px;
  border-radius: 6px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
}

.education h3 {
  color: #1f2937;
  margin-bottom: 10px;
}

.education p {
  color: #4b5563;
  font-size: 0.95rem;
  margin-bottom: 6px;
}

.skills {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 15px;
}

.skills span {
  background-color: #1f2937;
  color: #ffffff;
  padding: 8px 18px;
  border-radius: 20px;
  font-size: 0.9rem;
  transition: background-color 0.3s ease, transform 0.3s ease;
}

.skills span:hover {
  background-color: #38bdf8;
  color: #1f2937;
  transform: scale(1.05);
}

/* ---------- Experience Section ---------- */
.experience {
  background-color: #f9fafb;
  text-align: center;
}

.experience h2 {
  font-size: 2rem;
  margin-bottom: 40px;
  color: #1f2937;
}

.experience-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
  max-width: 900px;
  margin: 0 auto;
}

.experience-card {
  background-color: #ffffff;
  border-radius: 12px;
  padding: 24px;
  text-align: left;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.experience-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.12);
}

.experience-card h3 {
  color: #1f2937;
  margin-bottom: 6px;
}

.exp-meta {
  display: block;
  font-size: 0.85rem;
  color: #38bdf8;
  font-weight: 600;
  margin-bottom: 12px;
}

.experience-card ul {
  padding-left: 18px;
  list-style: disc;
}

.experience-card li {
  color: #6b7280;
  font-size: 0.92rem;
  margin-bottom: 8px;
}

/* ---------- Projects Section ---------- */
.projects {
  text-align: center;
}

.projects h2 {
  font-size: 2rem;
  margin-bottom: 40px;
  color: #1f2937;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 30px;
}

.project-card {
  background-color: #ffffff;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  text-align: left;
}

.project-card img {
  width: 100%;
  display: block;
}

.project-card h3,
.project-card p {
  padding: 0 18px;
}

.project-card h3 {
  margin-top: 15px;
  color: #1f2937;
}

.project-card p {
  margin: 8px 0 18px;
  color: #6b7280;
  font-size: 0.95rem;
}

.tech-used {
  font-size: 0.85rem !important;
  color: #38bdf8 !important;
}

.project-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 12px 24px rgba(0, 0, 0, 0.15);
}

.project-card.hidden,
.experience-card.hidden {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}

.project-card.show,
.experience-card.show {
  opacity: 1;
  transform: translateY(0);
}

/* ---------- Contact Section ---------- */
.contact {
  background-color: #1f2937;
  color: #ffffff;
  text-align: center;
}

.contact h2 {
  font-size: 2rem;
  margin-bottom: 10px;
}

.contact-details {
  margin: 25px 0;
  color: #d1d5db;
}

.social-links {
  display: flex;
  justify-content: center;
  gap: 20px;
}

.social-links a {
  background-color: #38bdf8;
  color: #1f2937;
  padding: 10px 22px;
  border-radius: 25px;
  font-weight: 600;
  transition: background-color 0.3s ease, transform 0.3s ease;
}

.social-links a:hover {
  background-color: #0ea5e9;
  transform: translateY(-3px);
}

/* ---------- Footer ---------- */
footer {
  text-align: center;
  padding: 20px;
  background-color: #111827;
  color: #9ca3af;
  font-size: 0.9rem;
}

/* ---------- Responsive Design ---------- */
@media (max-width: 768px) {
  .navbar {
    flex-direction: column;
    gap: 15px;
  }

  .nav-links {
    gap: 15px;
    flex-wrap: wrap;
    justify-content: center;
  }

  .hero h1 {
    font-size: 2rem;
  }

  section {
    padding: 60px 6%;
  }
}
```
## Javascript
```
// ---------- Highlight active nav link on scroll ----------
const sections = document.querySelectorAll('section');
const navLinks = document.querySelectorAll('.nav-links a');

window.addEventListener('scroll', () => {
  let current = '';

  sections.forEach(section => {
    const sectionTop = section.offsetTop - 90;
    if (window.scrollY >= sectionTop) {
      current = section.getAttribute('id');
    }
  });

  navLinks.forEach(link => {
    link.classList.remove('active');
    if (link.getAttribute('href') === `#${current}`) {
      link.classList.add('active');
    }
  });
});

// ---------- Fade-in animation for project & experience cards on scroll ----------
const revealCards = document.querySelectorAll('.project-card, .experience-card');

const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('show');
    }
  });
}, { threshold: 0.2 });

revealCards.forEach(card => {
  card.classList.add('hidden');
  observer.observe(card);
});

// ---------- Reminder alert for placeholder social links ----------
const socialLinks = document.querySelectorAll('.social-links a');

socialLinks.forEach(link => {
  link.addEventListener('click', (e) => {
    if (link.getAttribute('href') === '#') {
      e.preventDefault();
      alert(`Add your real ${link.textContent} profile URL to this link.`);
    }
  });
});
```


## OUTPUT

<img width="1920" height="1080" alt="Screenshot 2026-07-28 140842" src="https://github.com/user-attachments/assets/c666be2b-e00d-4857-b2d3-a61b8a20de6a" />

<img width="1920" height="1080" alt="Screenshot 2026-07-28 140848" src="https://github.com/user-attachments/assets/71ac67a0-fdf7-4b45-8948-5f6360d3030f" />

<img width="1920" height="1080" alt="Screenshot 2026-07-28 140918" src="https://github.com/user-attachments/assets/a2586025-b049-426c-8344-70934bf54429" />

<img width="1920" height="1080" alt="Screenshot 2026-07-28 140923" src="https://github.com/user-attachments/assets/5cc54b26-9dfc-4946-95dc-dbeded88fae1" />


## RESULT
The program for creating Portfolio using HTML and CSS is executed successfully.
