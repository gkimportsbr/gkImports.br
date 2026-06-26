# gkImports.br
Site oficial da GK Imports | Moda Masculina
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>GK Imports | Moda Masculina</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, Helvetica, sans-serif;
}

body{
    background:#111;
    color:white;
}

header{
    text-align:center;
    padding:30px;
    background:black;
}

header img{
    width:180px;
    border-radius:15px;
}

header h1{
    margin-top:15px;
    font-size:40px;
}

header p{
    color:#ccc;
    margin-top:10px;
}

.botao{
    display:inline-block;
    margin-top:20px;
    background:#25D366;
    color:white;
    text-decoration:none;
    padding:12px 25px;
    border-radius:8px;
    font-weight:bold;
}

section{
    max-width:1200px;
    margin:auto;
    padding:40px 20px;
}

.titulo{
    text-align:center;
    margin-bottom:30px;
    font-size:35px;
}

.produtos{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:20px;
}

.card{
    background:#222;
    border-radius:12px;
    overflow:hidden;
    transition:.3s;
}

.card:hover{
    transform:scale(1.03);
}

.card img{
    width:100%;
    height:300px;
    object-fit:cover;
}

.info{
    padding:20px;
}

.info h2{
    margin-bottom:10px;
}

.preco{
    color:#00ff88;
    font-size:24px;
    font-weight:bold;
    margin:10px 0;
}

.btn{
    display:block;
    text-align:center;
    background:#25D366;
    color:white;
    text-decoration:none;
    padding:12px;
    border-radius:8px;
    margin-top:15px;
}

footer{
    background:black;
    text-align:center;
    padding:30px;
    margin-top:40px;
}

footer h2{
    margin-bottom:15px;
}

footer p{
    margin:8px;
}
</style>

</head>

<body>

<header>

<img src="logo.jpg" alt="GK Imports">

<h1>GK Imports</h1>

<p>Moda Masculina Premium</p>

<a class="botao" href="https://wa.me/5535999529269">
Falar no WhatsApp
</a>

</header>

<section>

<h2 class="titulo">Catálogo</h2>

<div class="produtos">

<div class="card">

<img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab">

<div class="info">

<h2>Camiseta Premium</h2>

<p>100% Algodão</p>

<div class="preco">R$ 79,90</div>

<a class="btn" href="https://wa.me/5535999529269?text=Olá,%20tenho%20interesse%20na%20Camiseta%20Premium">
Comprar
</a>

</div>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f">

<div class="info">

<h2>Bermuda Jeans</h2>

<p>Alta Qualidade</p>

<div class="preco">R$ 119,90</div>

<a class="btn" href="https://wa.me/5535999529269?text=Olá,%20tenho%20interesse%20na%20Bermuda">
Comprar
</a>

</div>

</div>

<div class="card">

<img src="https://images.unsplash.com/photo-1541099649105-f69ad21f3246">

<div class="info">

<h2>Calça Cargo</h2>

<p>Modelagem Moderna</p>

<div class="preco">R$ 159,90</div>

<a class="btn" href="https://wa.me/5535999529269?text=Olá,%20tenho%20interesse%20na%20Calça%20Cargo">
Comprar
</a>

</div>

</div>

</div>

</section>

<footer>

<h2>GK Imports</h2>

<p>Moda Masculina</p>

<p>(35) 9952-9269</p>

<p>Enviamos para todo o Brasil</p>

<p>© 2026 GK Imports</p>

</footer>

</body>
</html>
