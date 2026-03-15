<!DOCTYPE html>  
<html lang="es">  
<head>  
<meta charset="UTF-8">  
<title>Nuestro Universo ❤️</title>  
  
<style>  
body{  
margin:0;  
font-family:Segoe UI;  
background: radial-gradient(circle,#0f2027,#203a43,#2c5364);  
color:white;  
text-align:center;  
overflow:hidden;  
}  
  
.container{  
padding:40px;  
max-width:800px;  
margin:auto;  
animation: fade 1.5s;  
}  
  
img{  
width:80%;  
max-width:400px;  
border-radius:20px;  
margin-top:25px;  
box-shadow:0 0 25px rgba(255,255,255,0.4);  
animation: aparecer 2s;  
}  
  
@keyframes aparecer{  
from{opacity:0; transform:scale(0.8);}  
to{opacity:1; transform:scale(1);}  
}  
  
button{  
margin-top:40px;  
padding:15px 35px;  
border:none;  
border-radius:30px;  
background:linear-gradient(45deg,#ff4b6e,#ff758c);  
color:white;  
font-size:20px;  
cursor:pointer;  
transition:0.4s;  
}  
  
button:hover{  
transform:scale(1.15);  
box-shadow:0 0 20px #ff758c;  
}  
  
.star{  
position:absolute;  
width:2px;  
height:2px;  
background:white;  
animation:twinkle 2s infinite alternate;  
}  
  
@keyframes twinkle{  
from{opacity:0.2;}  
to{opacity:1;}  
}  
  
</style>  
</head>  
  
<body>  
  
<div class="container">  
<h1 id="titulo">Hola amor ❤️</h1>  
<p id="texto">Quiero mostrarte algo…</p>  
  
<img id="foto" src="" style="display:none;">  
  
<button onclick="siguiente()">Siguiente</button>  
</div>  
  
<script>  
  
for(let i=0;i<120;i++){  
let star=document.createElement("div");  
star.className="star";  
star.style.top=Math.random()*100+"vh";  
star.style.left=Math.random()*100+"vw";  
document.body.appendChild(star);  
}  
  
let paso=0;  
  
function siguiente(){  
paso++;  
  
if(paso==1){  
titulo.innerHTML="Nuestro primer recuerdo ✨";  
texto.innerHTML="Momentos contigo que quiero repetir toda la vida.";  
foto.src="foto1.jpg";  
foto.style.display="block";  
}  
  
else if(paso==2){  
titulo.innerHTML="Nuestro amor 💖";  
texto.innerHTML="Porque cuando estamos juntos… todo se siente perfecto.";  
foto.src="foto2.jpg";  
}  
  
else if(paso==3){  
titulo.innerHTML="Y quiero que sepas 🌌";  
texto.innerHTML="Dada la inmensidad del tiempo y la inmensidad del universo, es un placer enorme para mí compartir un planeta y un tiempo contigo ❤️";  
document.querySelector("button").style.display="none";  
}  
  
}  
  
</script>  
  
<  
