# Perfumer-a-Norbey- <!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Perfumería Norbey</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#fafafa;
    color:#111;
}

header{
    padding:30px 10%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    border-bottom:1px solid #eaeaea;
    background:white;
}

.logo{
    font-size:1.6rem;
    font-weight:600;
    letter-spacing:3px;
}

nav a{
    text-decoration:none;
    color:#111;
    margin-left:25px;
    font-size:.95rem;
}

.hero{
    height:90vh;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    text-align:center;
    padding:20px;
}

.hero h1{
    font-size:4rem;
    max-width:800px;
    line-height:1.1;
    margin-bottom:20px;
}

.hero p{
    color:#666;
    max-width:600px;
    margin-bottom:30px;
}

.btn{
    background:black;
    color:white;
    padding:14px 28px;
    text-decoration:none;
    border-radius:40px;
    transition:.3s;
}

.btn:hover{
    background:#333;
}

.section-title{
    text-align:center;
    margin:80px 0 50px;
    font-size:2rem;
}

.products{
    padding:0 10% 80px;
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
    gap:30px;
}

.card{
    background:white;
    border-radius:20px;
    overflow:hidden;
    transition:.3s;
    box-shadow:0 5px 25px rgba(0,0,0,.06);
}

.card:hover{
    transform:translateY(-8px);
}

.card img{
    width:100%;
    height:320px;
    object-fit:cover;
}

.card-body{
    padding:20px;
}

.card-body h3{
    margin-bottom:10px;
}

.price{
    font-size:1.2rem;
    font-weight:600;
    margin:10px 0;
}

.whatsapp-btn{
    display:inline-block;
    margin-top:10px;
    text-decoration:none;
    background:#25D366;
    color:white;
    padding:10px 16px;
    border-radius:10px;
}

.about{
    padding:100px 10%;
    text-align:center;
    background:white;
}

.about p{
    max-width:700px;
    margin:auto;
    color:#666;
    margin-top:20px;
}

footer{
    text-align:center;
    padding:40px;
    border-top:1px solid #eee;
    color:#777;
}

@media(max-width:768px){

.hero h1{
    font-size:2.5rem;
}

header{
    flex-direction:column;
    gap:15px;
}

}

</style>
</head>
<body>

<header>

<div class="logo">
PERFUMERÍA NORBEY
</div>

<nav>
<a href="#inicio">Inicio</a>
<a href="#productos">Perfumes</a>
<a href="#nosotros">Nosotros</a>
</nav>

</header>

<section class="hero" id="inicio">

<h1>Fragancias que dejan huella.</h1>

<p>
Descubre perfumes originales para hombre y mujer.
Calidad, elegancia y aromas exclusivos.
</p>

<a href="#productos" class="btn">
Ver colección
</a>

</section>

<h2 class="section-title" id="productos">
Perfumes Destacados
</h2>

<section class="products">

<div class="card">

<img src="https://images.unsplash.com/photo-1541643600914-78b084683601?w=800" alt="Perfume">

<div class="card-body">
<h3>Dior Sauvage</h3>
<p>Fresco, elegante y masculino.</p>
<div class="price">$450.000</div>

<a class="whatsapp-btn"
href="https://wa.me/573001234567?text=Hola,%20quiero%20comprar%20Dior%20Sauvage">
Comprar
</a>

</div>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1594035910387-fea47794261f?w=800" alt="Perfume">

<div class="card-body">
<h3>Bleu de Chanel</h3>
<p>Moderno y sofisticado.</p>
<div class="price">$520.000</div>

<a class="whatsapp-btn"
href="https://wa.me/573001234567?text=Hola,%20quiero%20comprar%20Bleu%20de%20Chanel">
Comprar
</a>

</div>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1585386959984-a41552262f96?w=800" alt="Perfume">

<div class="card-body">
<h3>YSL Libre</h3>
<p>Femenino y atrevido.</p>
<div class="price">$430.000</div>

<a class="whatsapp-btn"
href="https://wa.me/573001234567?text=Hola,%20quiero%20comprar%20YSL%20Libre">
Comprar
</a>

</div>

</div>

</section>

<section class="about" id="nosotros">

<h2>Sobre Nosotros</h2>

<p>
Somos una perfumería dedicada a ofrecer fragancias
exclusivas para cada personalidad. Nuestro compromiso
es brindarte calidad, autenticidad y una experiencia de
compra sencilla y segura.
</p>

</section>

<footer>

© 2026 Perfumería Norbey

</footer>

</body>
</html>
