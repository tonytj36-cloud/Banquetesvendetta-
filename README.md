# Banquetesvendetta-
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Banquetes Vendetta</title>
<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    color: white;
}
header {
    position: fixed;
    top: 0;
    width: 100%;
    background: rgba(0,0,0,0.7);
    padding: 10px 0;
    z-index: 1000;
}
nav {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}
nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
}
nav a:hover { color: gold; }

section {
    padding: 80px 20px;
    text-align: center;
    background: rgba(0,0,0,0.5);
    margin: 20px;
    border-radius: 10px;
}

/* Carrusel pantalla completa */
.carousel-container {
    position: relative;
    width: 100%;
    height: 80vh;
    overflow: hidden;
}
.carousel-slide {
    display: flex;
    width: 100%;
    height: 100%;
    transition: transform 1s ease-in-out;
}
.carousel-slide img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    filter: brightness(50%);
}

/* Contacto y redes */
.contacto {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}
.contacto a {
    background: gold;
    color: black;
    padding: 10px 20px;
    border-radius: 5px;
    text-decoration: none;
    font-weight: bold;
}
.social {
    margin-top: 20px;
}
.social a {
    color: white;
    margin: 0 10px;
    font-size: 20px;
    text-decoration: none;
}
</style>
</head>
<body>

<header>
<nav>
    <a href="#inicio">Inicio</a>
    <a href="#servicios">Servicios</a>
    <a href="#galeria">Galería</a>
    <a href="#sobre">Sobre mí</a>
    <a href="#contacto">Contacto</a>
</nav>
</header>

<section id="inicio">
<h1>Bienvenidos a Banquetes Vendetta</h1>
<p>Más de 8 años creando experiencias culinarias únicas.</p>
</section>

<section id="servicios">
<h2>Nuestros Servicios</h2>
<ul style="list-style:none; padding:0;">
<li>Banquetes para bodas</li>
<li>XV años</li>
<li>Cumpleaños</li>
<li>Baby shower</li>
<li>Revelaciones</li>
<li>Eventos empresariales</li>
</ul>
</section>

<section id="galeria">
<h2>Galería</h2>
<div class="carousel-container">
    <div class="carousel-slide">
        <img src="IMAGEN1.jpg" alt="Platillo 1">
        <img src="IMAGEN2.jpg" alt="Platillo 2">
        <img src="IMAGEN3.jpg" alt="Platillo 3">
        <img src="IMAGEN4.jpg" alt="Platillo 4">
        <img src="IMAGEN5.jpg" alt="Platillo 5">
    </div>
</div>
</section>

<section id="sobre">
<h2>Sobre mí</h2>
<p>Tenemos más de 8 años de experiencia en banquetes para eventos.  
Ofrecemos un servicio personalizado para cada ocasión, cuidando cada detalle para que tu evento sea inolvidable.</p>
</section>

<section id="contacto">
<h2>Contacto</h2>
<div class="contacto">
<a href="https://wa.me/526646730278" target="_blank">WhatsApp</a>
<a href="tel:6646730278">Llamar al Chef Antonio</a>
</div>
<div class="social">
<a href="https://facebook.com/eventosvendetta" target="_blank">Facebook</a>
<a href="https://instagram.com/banquetes_vendetta" target="_blank">Instagram</a>
</div>
</section>

<audio autoplay loop>
<source src="https://files.freemusicarchive.org/storage-freemusicarchive-org/music/no_curator/Komiku/Bossa_Antigua/Komiku_-_Bossa_Antigua.mp3" type="audio/mpeg">
</audio>

<script>
const slide = document.querySelector('.carousel-slide');
const slides = Array.from(slide.children);
let index = 0;

function nextSlide(){
    index++;
    if(index >= slides.length) index = 0;
    slide.style.transform = `translateX(-${index * 100}%)`;
}

setInterval(nextSlide, 3000);
</script>

</body>
</html>
