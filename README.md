<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Govarthanan | Portfolio</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Poppins,sans-serif;
}

body{
background:#0f172a;
color:white;
scroll-behavior:smooth;
}

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px 8%;
position:fixed;
width:100%;
background:#0f172a;
z-index:1000;
}

.logo{
font-size:24px;
font-weight:bold;
color:#38bdf8;
}

nav a{
text-decoration:none;
color:white;
margin-left:25px;
transition:.3s;
}

nav a:hover{
color:#38bdf8;
}

section{
padding:100px 8%;
}

.hero{
height:100vh;
display:flex;
align-items:center;
justify-content:space-between;
flex-wrap:wrap;
}

.hero-text{
max-width:600px;
}

.hero h1{
font-size:55px;
}

.hero h2{
font-size:28px;
color:#38bdf8;
margin:15px 0;
}

.hero p{
line-height:1.8;
color:#cbd5e1;
}

.btn{
display:inline-block;
margin-top:25px;
padding:12px 30px;
background:#38bdf8;
color:white;
border-radius:8px;
text-decoration:none;
transition:.3s;
}

.btn:hover{
background:#0284c7;
}

.hero img{
width:350px;
border-radius:50%;
border:5px solid #38bdf8;
}

.title{
text-align:center;
font-size:38px;
margin-bottom:50px;
color:#38bdf8;
}

.about{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:40px;
}

.card{
background:#1e293b;
padding:30px;
border-radius:15px;
transition:.3s;
}

.card:hover{
transform:translateY(-10px);
}

.skills{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
}

.skill{
background:#1e293b;
padding:20px;
text-align:center;
border-radius:10px;
}

.projects{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
}

.project{
background:#1e293b;
padding:25px;
border-radius:12px;
}

footer{
text-align:center;
padding:30px;
background:#020617;
}

.contact p{
margin:15px 0;
}

@media(max-width:768px){

.hero{
text-align:center;
justify-content:center;
}

.hero img{
margin-top:40px;
width:250px;
}

header{
flex-direction:column;
}

nav{
margin-top:15px;
}

.hero h1{
font-size:40px;
}
}
</style>

</head>
<body>

<header>
<div class="logo">Govarthanan</div>

<nav>
<a href="#about">About</a>
<a href="#skills">Skills</a>
<a href="#projects">Projects</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero">

<div class="hero-text">

<h1>Hello, I'm</h1>

<h1 style="color:#38bdf8;">Govarthanan</h1>

<h2>Data Centre Support Engineer</h2>

<p>

Experienced IT professional with expertise in Data Centre Operations, Server Installation, Network Troubleshooting, Rack & Stack, Hardware Maintenance, Structured Cabling, and Infrastructure Support.

</p>

<a href="#contact" class="btn">Contact Me</a>

</div>

<div>

<img src="https://via.placeholder.com/350" alt="Profile">

</div>

</section>

<section id="about">

<h2 class="title">About Me</h2>

<div class="about">

<div class="card">

<h3>Professional Summary</h3>

<p>

I am a passionate Data Centre Support Engineer with experience in server deployment, network infrastructure, hardware troubleshooting, cable management, asset management, and IT support.

</p>

</div>

<div class="card">

<h3>Experience</h3>

<p>

✔ Data Centre Operations<br>

✔ Rack & Stack<br>

✔ Hardware Installation<br>

✔ Network Support<br>

✔ Server Maintenance

</p>

</div>

</div>

</section>

<section id="skills">

<h2 class="title">Skills</h2>

<div class="skills">

<div class="skill">Windows Server</div>

<div class="skill">Linux</div>

<div class="skill">Networking</div>

<div class="skill">VMware</div>

<div class="skill">Hardware</div>

<div class="skill">Data Centre</div>

<div class="skill">Structured Cabling</div>

<div class="skill">Troubleshooting</div>

</div>

</section>

<section id="projects">

<h2 class="title">Projects</h2>

<div class="projects">

<div class="project">

<h3>Server Deployment</h3>

<p>

Installed and configured enterprise servers inside production data centres.

</p>

</div>

<div class="project">

<h3>Network Infrastructure</h3>

<p>

Managed rack installations, structured cabling and switch connectivity.

</p>

</div>

<div class="project">

<h3>Hardware Maintenance</h3>

<p>

Performed server upgrades, hardware replacement and preventive maintenance.

</p>

</div>

</div>

</section>

<section id="contact">

<h2 class="title">Contact</h2>

<div class="contact">

<p>📧 govarthanan13332@gmail.com</p>

<p>📱 +965 66044277 </p>

<p>📍 Kuwait</p>

</div>

</section>

<footer>

<p>© 2026 Govarthanan. All Rights Reserved.</p>

</footer>

<script>

document.querySelectorAll('nav a').forEach(anchor=>{
anchor.addEventListener('click',function(e){
e.preventDefault();

document.querySelector(this.getAttribute('href')).scrollIntoView({
behavior:'smooth'
});

});
});

</script>

</body>
</html>
