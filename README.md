<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Modern Portfolio</title>

<!-- Bootstrap -->
<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">

<!-- Google Font -->
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600&display=swap" rel="stylesheet">

<style>
body {
    font-family: 'Poppins', sans-serif;
    background: #f8fafc; /* light background */
    color: black;
}

.navbar {
    background: rgba(0,0,0,0.7);
    backdrop-filter: blur(10px);
}

/* Hero Section */
.hero {
    height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #667eea, #764ba2); /* NEW gradient */
    text-align: center;
    color: white;
}

.hero h1 {
    font-size: 3rem;
    font-weight: 600;
}

.section-title {
    text-align: center;
    margin-bottom: 40px;
}

/* Cards */
.card {
    background: white; /* changed */
    border: none;
    border-radius: 15px;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-10px);
}

/* Skills */
.skills span {
    display: inline-block;
    background: #e2e8f0;
    padding: 10px 15px;
    margin: 5px;
    border-radius: 20px;
}

/* Footer */
footer {
    text-align: center;
    padding: 20px;
    background: #334155;
    color: white;
}
</style>
</head>

<body>

<!-- Navbar -->
<nav class="navbar navbar-expand-lg navbar-dark fixed-top">
<div class="container">
<a class="navbar-brand" href="#">Portfolio</a>

<button class="navbar-toggler" data-bs-toggle="collapse" data-bs-target="#nav">
<span class="navbar-toggler-icon"></span>
</button>

<div class="collapse navbar-collapse" id="nav">
<ul class="navbar-nav ms-auto">
<li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
<li class="nav-item"><a class="nav-link" href="#skills">Skills</a></li>
<li class="nav-item"><a class="nav-link" href="#projects">Projects</a></li>
<li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
</ul>
</div>
</div>
</nav>

<!-- Hero -->
<section id="home" class="hero">
<div>
<h1>Hi, I'm Your Poojitha👋</h1>
<p>Frontend Developer | Student</p>
</div>
</section>

<!-- Skills -->
<section id="skills" class="container py-5">
<h2 class="section-title">Skills</h2>
<div class="skills text-center">
<span>HTML</span>
<span>CSS</span>
<span>JavaScript</span>
<span>Python</span>
<span>Bootstrap</span>
</div>
</section>

<!-- Projects -->
<section id="projects" class="container py-5">
<h2 class="section-title">Projects</h2>

<div class="row g-4">

<div class="col-md-4">
<div class="card p-3">
<h5>Portfolio Website</h5>
<p>Modern responsive portfolio using Bootstrap</p>
</div>
</div>

<div class="col-md-4">
<div class="card p-3">
<h5>Spam Detection</h5>
<p>ML model to detect scam messages</p>
</div>
</div>

<div class="col-md-4">
<div class="card p-3">
<h5>Car Price Predictor</h5>
<p>Machine learning regression project</p>
</div>
</div>

</div>
</section>

<!-- Contact -->
<section id="contact" class="container py-5">
<h2 class="section-title">Contact</h2>

<form class="mx-auto" style="max-width: 500px;">
<input class="form-control mb-3" placeholder="Name">
<input class="form-control mb-3" placeholder="Email">
<textarea class="form-control mb-3" rows="4" placeholder="Message"></textarea>
<button class="btn btn-primary w-100">Send Message</button>
</form>
</section>

<!-- Footer -->
<footer>
<p>© 2026 Your Poojitha</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
