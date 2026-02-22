# IT---Business-website-
IT-services-platform


---
.card {
  position: relative;
  overflow: hidden;
}

.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.card:hover img {
  transform: scale(1.1);
}

.card a {
  text-decoration: none;
  color: inherit;
}

.card h3, .card p {
  transition: color 0.3s ease;
}

.card:hover h3, .card:hover p {
  color: #0d47a1;
}

<!-- Trigger -->
<div class="card" onclick="openModal('project1')">
  <img src="images/project1.jpg" alt="Web Development Project">
  <h3>Government Portal</h3>
  <p>A secure, scalable web platform for government services.</p>
</div>

<!-- Modal -->
<div id="project1" class="modal">
  <div class="modal-content">
    <span class="close" onclick="closeModal('project1')">&times;</span>
    <h2>Government Portal</h2>
    <p>Detailed description of the project, technologies used, and outcomes.</p>
    <img src="images/project1-detail.jpg" alt="Detailed Screenshot">
  </div>
</div>
.modal {
  display: none;
  position: fixed;
  z-index: 1000;
  left: 0; top: 0;
  width: 100%; height: 100%;
  background: rgba(0,0,0,0.7);
}

.modal-content {
  background: white;
  margin: 10% auto;
  padding: 2rem;
  width: 80%;
  max-width: 600px;
  border-radius: 8px;
}

.close {
  float: right;
  font-size: 1.5rem;
  cursor: pointer;
}
<script>
function openModal(id) {
  document.getElementById(id).style.display = 'block';
}
function closeModal(id) {
  document.getElementById(id).style.display = 'none';
}
</script>
<div class="card">
  <a href="project1.html">
    <img src="images/project1.jpg" alt="Web Development Project">
    <h3>Government Portal</h3>
    <p>A secure, scalable web platform for government services.</p>
  </a>
</div>
`html
<header>
  <nav class="navbar">
    <div class="logo">Mala Holding</div>
    <ul class="nav-links">
      <li><a href="#hero">Home</a></li>
      <li><a href="#portfolio">Portfolio</a></li>
      <li><a href="#services">Services</a></li>
      <li><a href="#testimonials">Testimonials</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
  </nav>
</header>
`

---

`html
<section id="hero" class="hero">
  <div class="hero-content">
    <h1>Professional IT Solutions with Global Reach</h1>
    <p>Building trust through innovation, design, and technology.</p>
    <a href="#portfolio" class="btn-primary">View Our Work</a>
  </div>
</section>
`

---


`html
<section id="portfolio" class="portfolio">
  <h2>Our Portfolio</h2>
  <div class="grid">
    <div class="card">Project 1</div>
    <div class="card">Project 2</div>
    <div class="card">Project 3</div>
    <div class="card">Project 4</div>
  </div>
</section>
`

---


`html
<section id="testimonials" class="testimonials">
  <h2>What Clients Say</h2>
  <blockquote>
    "Mala Holding transformed our digital presence with professionalism and creativity."
    <cite>- Client Name</cite>
  </blockquote>
  <blockquote>
    "Reliable, innovative, and always delivering beyond expectations."
    <cite>- Partner Name</cite>
  </blockquote>
</section>
`

---

`html
<footer>
  <p>&copy; 2026 Mala Holding. All rights reserved.</p>
  <p>Contact: info@malaholding.com | +27623250955</p>
  <div class="social-links">
    <a href="#">LinkedIn</a> | <a href="#">Twitter</a> | <a href="#">GitHub</a>
  </div>
</footer>
`

---


Here’s a starter CSS so everything looks clean and modern:

`css
body {
  font-family: Arial, sans-serif;
  margin: 0;
  line-height: 1.6;
  background: #f9f9f9;
  color: #333;
}

.navbar {
  display: flex;
  justify-content: space-between;
  padding: 1rem 2rem;
  background: #0d47a1; / deep blue /
  color: white;
}

.nav-links {
  list-style: none;
  display: flex;
  gap: 1rem;
}

.nav-links a {
  color: white;
  text-decoration: none;
}

.hero {
  background: linear-gradient(to right, #e53935, #0d47a1); / red to blue /
  color: white;
  text-align: center;
  padding: 5rem 2rem;
}

.btn-primary {
  background: white;
  color: #0d47a1;
  padding: 0.7rem 1.5rem;
  border-radius: 5px;
  text-decoration: none;
  font-weight: bold;
}

.portfolio .grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  padding: 2rem;
}

.card {
  background: white;
  padding: 2rem;
  border: 1px solid #ddd;
  text-align: center;
}


<section id="portfolio" class="portfolio">
  <h2>Our Portfolio</h2>
  <div class="grid">
    <div class="card">
      <img src="images/project1.jpg" alt="Web Development Project">
      <h3>Government Portal</h3>
      <p>A secure, scalable web platform for government services, built with modern frameworks and responsive design.</p>
    </div>
    <div class="card">
      <img src="images/project2.jpg" alt="School Management System">
      <h3>School Management System</h3>
      <p>Cloud-based solution for managing student records, attendance, and communication between staff and parents.</p>
    </div>
    <div class="card">
      <img src="images/project3.jpg" alt="Corporate Website">
      <h3>Corporate Website</h3>
      <p>Professional branding and IT consulting site with optimized performance and user-friendly navigation.</p>
    </div>
    <div class="card">
      <img src="images/project4.jpg" alt="Mobile App">
      <h3>Mobile App Integration</h3>
      <p>Cross-platform mobile app integrated with backend APIs, offering seamless user experience and scalability.</p>
    </div>
  </div>
</section>
.testimonials {
  background: #eee;
  padding: 2rem;
}

footer {
  background: #0d47a1;
  color: white;
  text-align: centre;
  padding: 1rem;
{


