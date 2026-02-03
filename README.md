<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bubulle & Co - Robot de Nettoyage des Fonds Aquatiques</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700&family=Montserrat:wght@300;400;600&display=swap" rel="stylesheet">

<style>
/* --- COULEURS --- */
:root{
--ocean-deep:#003d5c;
--ocean-mid:#006994;
--water-light:#4da6c4;
--wave-blue:#6bb6d6;
--seafoam:#b8e6f0;
--white:#ffffff;
}

/* RESET */
*{margin:0;padding:0;box-sizing:border-box;}

body{
font-family:'Montserrat',sans-serif;
background:var(--ocean-deep);
color:var(--white);
line-height:1.8;
overflow-x:hidden;
}

/* BACKGROUND */
.ocean-bg{
position:fixed;
top:0;left:0;
width:100%;height:100%;
z-index:-1;
background:linear-gradient(180deg,#87ceeb 0%,var(--water-light) 30%,var(--ocean-mid) 60%,var(--ocean-deep) 100%);
}

.bubbles{position:absolute;width:100%;height:100%;overflow:hidden;}

.wave{
position:absolute;
width:200%;
height:200px;
background:rgba(255,255,255,0.1);
bottom:0;
left:-50%;
border-radius:40%;
animation:wave-motion 20s infinite linear;
}

.wave:nth-child(2){
opacity:.2;
bottom:20px;
animation-duration:18s;
}

@keyframes wave-motion{
0%{transform:translateX(0)}
100%{transform:translateX(-50%)}
}

.bubble{
position:absolute;
bottom:-100px;
width:40px;height:40px;
border-radius:50%;
background:rgba(255,255,255,.6);
animation:rise 12s infinite;
opacity:.5;
}

.bubble:nth-child(3){left:20%;animation-delay:2s;}
.bubble:nth-child(4){left:40%;animation-delay:4s;}
.bubble:nth-child(5){left:60%;animation-delay:1s;}
.bubble:nth-child(6){left:80%;animation-delay:3s;}

@keyframes rise{
to{bottom:110%;transform:translateX(80px);}
}

/* HEADER */
header{
display:flex;
justify-content:space-between;
align-items:center;
padding:2rem 5%;
background:rgba(0,61,92,.7);
}


nav a{
color:white;
text-decoration:none;
margin-left:1.5rem;
transition:.3s;
}

nav a:hover{color:var(--seafoam);}

/* HERO */
.hero{
min-height:90vh;
display:flex;
justify-content:center;
align-items:center;
text-align:center;
padding:2rem;
}

h1{
font-family:'Playfair Display',serif;
font-size:4rem;
margin-bottom:1rem;
}

.tagline{
font-size:1.4rem;
color:var(--seafoam);
margin-bottom:3rem;
}

.cta-button{
padding:1.1rem 3rem;
background:linear-gradient(135deg,var(--water-light),var(--wave-blue));
border-radius:50px;
color:white;
text-decoration:none;
font-weight:600;
display:inline-block;
transition:.3s;
}

.cta-button:hover{transform:translateY(-4px);}

/* SECTIONS */
section{padding:6rem 5%;}

.section-title{
font-family:'Playfair Display',serif;
font-size:3rem;
text-align:center;
margin-bottom:3rem;
}

/* ABOUT */
.about-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:2rem;
max-width:1100px;
margin:auto;
}

.about-card{
background:rgba(255,255,255,.15);
padding:2rem;
border-radius:20px;
transition:.3s;
}

.about-card:hover{transform:translateY(-8px);}

.card-icon{font-size:3rem;margin-bottom:1rem;}

/* FEATURES */
.features-list{
max-width:900px;
margin:auto;
display:grid;
gap:2rem;
}

.feature-item{
background:rgba(255,255,255,.12);
padding:2rem;
border-left:4px solid var(--seafoam);
border-radius:10px;
display:flex;
gap:1.5rem;
}

.feature-number{
font-size:2.5rem;
font-family:'Playfair Display',serif;
color:var(--seafoam);
}

/* MISSION */
.mission{
max-width:900px;
margin:auto;
text-align:center;
}

.mission-text{
font-size:1.3rem;
margin-bottom:2rem;
}

.highlight{color:var(--seafoam);font-weight:600;}

/* CONTACT */
#contact{
background:rgba(255,255,255,.05);
text-align:center;
}

#contact p{margin-bottom:2rem;}

/* FOOTER */
footer{
background:rgba(0,61,92,.8);
padding:3rem;
text-align:center;
}

/* RESPONSIVE */
@media(max-width:768px){
h1{font-size:2.5rem;}
.section-title{font-size:2rem;}
.feature-item{flex-direction:column;}
}
</style>
</head>

<body>

<div class="ocean-bg">
<div class="bubbles">
<div class="wave"></div>
<div class="wave"></div>
<div class="bubble"></div>
<div class="bubble"></div>
<div class="bubble"></div>
<div class="bubble"></div>
</div>
</div>

<header>

<nav>
<a href="#projet">Projet</a>
<a href="#equipements">Équipements</a>
<a href="#mission">Mission</a>
<a href="https://instagram.com/bubulle.and.co" target="_blank">Instagram</a>
<a href="#contact">Contact</a>
</nav>
</header>

<section class="hero">
<div>
<h1>Bubulle & Co</h1>
<p class="tagline">Avec Bubulle, pour des fonds aquatiques plus propres</p>
<a href="#projet" class="cta-button">Découvrir notre mission</a>
</div>
</section>

<section id="projet">
<h2 class="section-title">Notre Engagement</h2>
<div class="about-grid">
<div class="about-card">
<div class="card-icon">🌊</div>
<h3>La description de notre projet :</h3>
<p>Le robot bubulle est un robot qui permet de nettoyer les fonds aquatiques à l’aide de différents  équipements intégrés, il répond à la problématique “Numérique responsable à l’ère de l’intelligence artificielle.</p>
</div>

<div class="about-card">
<div class="card-icon">🐠</div>
<h3>But du projet :</h3>
<p>-Freiner la pollution marine<br>
-Protéger les espèces marines<br>
-Protéger les baigneurs des déchets coupants/dangereux</p>
</div>

<div class="about-card">
<div class="card-icon">🤖</div>
<h3>Destinataires :</h3>
<p>Ce projet est destiné aux mairies / communes, des biologistes marins et toutes personnes souhaitant nettoyer des fonds aquatiques (particuliers).</p>
</div>
</div>
</section>

<section id="equipements">
<h2 class="section-title">Fonctionnalités</h2>
<div class="features-list">

<div class="feature-item">
<div class="feature-number">01</div>
<div>
<h3>Nettoyage autonome</h3>
<p>Collecte des déchets sous l’eau.</p>
</div>
</div>

<div class="feature-item">
<div class="feature-number">02</div>
<div>
<h3>Respect écologique</h3>
<p>Sans danger pour la faune marine.</p>
</div>
</div>

<div class="feature-item">
<div class="feature-number">03</div>
<div>
<h3>Analyse de l’eau</h3>
<p>Surveillance en temps réel.</p>
</div>
</div>

</div>
</section>

<section id="mission" class="mission">
<h2 class="section-title">Notre Mission</h2>
<p class="mission-text">
Utiliser la <span class="highlight">technologie responsable</span> pour protéger les milieux aquatiques.
</p>
<p class="mission-text">
Créer un futur où l’IA sert la planète.
</p>
</section>

<section id="contact">
<h2 class="section-title">Nous Contacter</h2>

<p class="mission-text">
Une question ou un partenariat ? Écrivez-nous !
</p>

<a href="mailto:bubulleetco@gmail.com" class="cta-button">
Envoyer un email
</a>

<p style="margin-top:2rem;">
Suivez-nous sur 
<a href="https://instagram.com/bubulle.and.co" target="_blank" style="color:#b8e6f0;">
Instagram
</a>
</p>
</section>

<footer>
<p>© 2026 Bubulle & Co - Numérique Responsable</p>
<p style="margin-top:1rem;">
<a href="https://instagram.com/bubulle.and.co" target="_blank" style="color:#b8e6f0;">Instagram</a> | 
<a href="mailto:bubulleetco@gmail.com" style="color:#b8e6f0;">Email</a>
</p>
</footer>

<script>
document.querySelectorAll('a[href^="#"]').forEach(link=>{
link.addEventListener('click',e=>{
e.preventDefault();
document.querySelector(link.getAttribute('href')).scrollIntoView({behavior:'smooth'});
});
});
</script>

</body>
</html>
