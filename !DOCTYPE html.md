#   
  
<!DOCTYPE html>  
<html>  
<head>  
<meta charset="utf-8">  
<title>Message</title>  
  
<style>  
body{  
margin:0;  
background:black;  
color:white;  
display:flex;  
justify-content:center;  
align-items:center;  
height:100vh;  
overflow:hidden;  
font-family:Georgia, serif;  
}  
  
.text{  
font-size:4em;  
opacity:0;  
transform:scale(1.4);  
filter:blur(20px);  
animation:reveal 6s ease forwards;  
}  
  
@keyframes reveal{  
0%{opacity:0;transform:scale(1.4);filter:blur(20px)}  
60%{opacity:.8}  
100%{opacity:1;transform:scale(1);filter:blur(0)}  
}  
  
canvas{  
position:fixed;  
top:0;  
left:0;  
}  
</style>  
</head>  
  
<body>  
  
<canvas id="stars"></canvas>  
  
<div class="text">  
Tu vois ce que j’veux dire ?  
</div>  
  
<audio autoplay>  
<source src="https://cdn.pixabay.com/download/audio/2022/03/15/audio_c08c8b9e4c.mp3" type="audio/mpeg">  
</audio>  
  
<script>  
const c=document.getElementById("stars")  
const x=c.getContext("2d")  
let w=window.innerWidth  
let h=window.innerHeight  
  
c.width=w  
c.height=h  
  
let stars=Array.from({length:150},()=>({  
x:Math.random()*w,  
y:Math.random()*h,  
r:Math.random()*1.5  
}))  
  
function draw(){  
x.clearRect(0,0,w,h)  
  
x.fillStyle="white"  
  
stars.forEach(s=>{  
x.beginPath()  
x.arc(s.x,s.y,s.r,0,Math.PI*2)  
x.fill()  
  
s.y+=0.3  
  
if(s.y>h) s.y=0  
})  
  
requestAnimationFrame(draw)  
}  
  
draw()  
</script>  
  
</body>  
</html>  
