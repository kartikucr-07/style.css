*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

body{
background:#f4f6fb;
color:#222;
line-height:1.6;
}

header{
background:#111827;
color:white;
position:sticky;
top:0;
}

nav{
display:flex;
justify-content:space-between;
align-items:center;
padding:15px 8%;
flex-wrap:wrap;
gap:10px;
}

nav ul{
display:flex;
list-style:none;
gap:18px;
flex-wrap:wrap;
}

nav a{
color:white;
text-decoration:none;
font-weight:bold;
}

section{
padding:60px 8%;
}

.hero{
text-align:center;
background:linear-gradient(135deg,#2563eb,#7c3aed);
color:white;
padding:90px 8%;
}

.hero h1{
font-size:42px;
margin-bottom:10px;
}

.btn{
display:inline-block;
margin:15px 5px 0;
padding:12px 22px;
background:white;
color:#2563eb;
text-decoration:none;
border-radius:25px;
font-weight:bold;
}

h2{
text-align:center;
margin-bottom:25px;
font-size:30px;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(180px,1fr));
gap:20px;
}

.card{
background:white;
padding:25px;
border-radius:12px;
text-align:center;
box-shadow:0 4px 12px rgba(0,0,0,0.1);
}

.card a{
color:#2563eb;
font-weight:bold;
text-decoration:none;
}

#contact{
text-align:center;
}

#contact a{
color:#2563eb;
text-decoration:none;
font-weight:bold;
}

footer{
background:#111827;
color:white;
text-align:center;
padding:20px;
}

@media(max-width:600px){
nav{
justify-content:center;
text-align:center;
}
.hero h1{
font-size:30px;
}
section{
padding:45px 5%;
}
}
