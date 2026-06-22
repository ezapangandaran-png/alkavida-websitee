<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>ALKAVIDA SOLUTION | Clean Beyond Expectations</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Poppins',sans-serif;
scroll-behavior:smooth;
}

body{
background:#f5f8ff;
color:#333;
}

header{
position:fixed;
top:0;
width:100%;
background:rgba(255,255,255,.95);
backdrop-filter:blur(10px);
display:flex;
justify-content:space-between;
align-items:center;
padding:15px 8%;
box-shadow:0 2px 10px rgba(0,0,0,.1);
z-index:1000;
}

.logo{
font-size:24px;
font-weight:700;
color:#0D47A1;
}

nav a{
text-decoration:none;
margin-left:20px;
color:#333;
font-weight:500;
transition:.3s;
}

nav a:hover{
color:#0D47A1;
}

.hero{
height:100vh;
background:
linear-gradient(rgba(13,71,161,.75),
rgba(66,165,245,.75)),
url('https://images.unsplash.com/photo-1562774053-701939374585?auto=format&fit=crop&w=1400&q=80');
background-size:cover;
background-position:center;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
color:white;
padding:20px;
}

.hero-content{
max-width:900px;
animation:fadeUp 1.5s;
}

.hero img{
width:150px;
margin-bottom:20px;
animation:float 3s infinite ease-in-out;
}

.hero h1{
font-size:60px;
margin-bottom:10px;
}

.hero h2{
font-size:28px;
font-weight:300;
margin-bottom:20px;
}

.hero p{
font-size:18px;
margin-bottom:30px;
}

.btn{
display:inline-block;
padding:12px 30px;
background:white;
color:#0D47A1;
text-decoration:none;
border-radius:50px;
font-weight:600;
margin:5px;
transition:.3s;
}

.btn:hover{
background:#0D47A1;
color:white;
transform:translateY(-3px);
}

section{
padding:100px 8%;
}

.section-title{
text-align:center;
font-size:38px;
color:#0D47A1;
margin-bottom:50px;
}

.about{
display:grid;
grid-template-columns:1fr 1fr;
gap:40px;
}

.card{
background:white;
padding:30px;
border-radius:20px;
box-shadow:0 5px 20px rgba(0,0,0,.08);
transition:.4s;
}

.card:hover{
transform:translateY(-10px);
}

.news-grid,
.product-grid,
.benefit-grid,
.testimonial-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
gap:25px;
}

.news-card img,
.product-card img,
.benefit-card img{
width:100%;
height:220px;
object-fit:cover;
border-radius:15px;
margin-bottom:15px;
}

.owner{
display:grid;
grid-template-columns:350px 1fr;
gap:50px;
align-items:center;
}

.owner img{
width:100%;
border-radius:20px;
}

.sponsor{
display:flex;
justify-content:center;
gap:60px;
flex-wrap:wrap;
}

.sponsor img{
height:100px;
filter:grayscale(100%);
transition:.4s;
}

.sponsor img:hover{
filter:none;
}

.slider{
overflow:hidden;
border-radius:20px;
}

.slide{
position:relative;
}

.slide img{
width:100%;
height:500px;
object-fit:cover;
}

.slide-text{
position:absolute;
bottom:40px;
left:40px;
background:rgba(0,0,0,.6);
color:white;
padding:20px;
border-radius:10px;
}

.testimonial{
text-align:center;
}

.testimonial p{
font-style:italic;
margin-bottom:10px;
}

.contact{
display:grid;
grid-template-columns:1fr 1fr;
gap:40px;
}

.contact-form input,
.contact-form textarea{
width:100%;
padding:15px;
margin-bottom:15px;
border:1px solid #ddd;
border-radius:10px;
}

.contact-form button{
padding:12px 25px;
border:none;
background:#0D47A1;
color:white;
border-radius:10px;
cursor:pointer;
}

footer{
background:#0D47A1;
color:white;
text-align:center;
padding:30px;
}

@keyframes float{
0%,100%{
transform:translateY(0);
}
50%{
transform:translateY(-15px);
}
}

@keyframes fadeUp{
from{
opacity:0;
transform:translateY(40px);
}
to{
opacity:1;
transform:translateY(0);
}
}

@media(max-width:768px){

.hero h1{
font-size:40px;
}

.about,
.owner,
.contact{
grid-template-columns:1fr;
}

nav{
display:none;
}

}
</style>
</head>

<body>

<header>

<div class="logo">ALKAVIDA</div>

<nav>
<a href="#about">Tentang</a>
<a href="#news">Berita</a>
<a href="#produk">Produk</a>
<a href="#cabang">Cabang</a>
<a href="#kontak">Kontak</a>
</nav>

</header>

<section class="hero">

<div class="hero-content">

<img src="https://cdn-icons-png.flaticon.com/512/3135/3135715.png">

<h1>ALKAVIDA SOLUTION</h1>

<h2>Clean Beyond Expectations</h2>

<p>
Solusi kebersihan berbasis inovasi ilmiah untuk lingkungan yang sehat,
bersih dan berkelanjutan.
</p>

<a href="#produk" class="btn">Lihat Produk</a>
<a href="#cabang" class="btn">Lihat Cabang</a>
<a href="#kontak" class="btn">Hubungi Kami</a>

</div>

</section>

<section id="about">

<h2 class="section-title">Tentang ALKAVIDA</h2>

<div class="about">

<div class="card">
<h3>Visi</h3>
<br>
<p>
Menjadi UMKM unggulan berbasis sains yang menghadirkan
solusi kebersihan dan kesehatan berkualitas tinggi
serta berdaya saing nasional.
</p>
</div>

<div class="card">
<h3>Misi</h3>
<br>
<ul>
<li>Mengembangkan produk berbasis penelitian ilmiah.</li>
<li>Mengutamakan kualitas dan keamanan produk.</li>
<li>Mendukung gaya hidup sehat dan bersih.</li>
<li>Meningkatkan inovasi berkelanjutan.</li>
<li>Memperluas manfaat produk.</li>
</ul>
</div>

</div>

</section>

<section id="news">

<h2 class="section-title">Berita Terbaru</h2>

<div class="news-grid">

<div class="card news-card">
<img src="https://images.unsplash.com/photo-1556228578-8c89e6adf883">
<h3>Peluncuran Sabun Clitoria Ternatea</h3>
<p>Produk terbaru berbahan bunga telang resmi diluncurkan.</p>
</div>

<div class="card news-card">
<img src="https://images.unsplash.com/photo-1521791136064-7986c2920216">
<h3>Kerjasama PT Farmakimiatologi</h3>
<p>Kolaborasi penelitian dan pengembangan produk.</p>
</div>

<div class="card news-card">
<img src="https://images.unsplash.com/photo-1523240795612-9a054b0db644">
<h3>Ekspansi Cabang Nasional</h3>
<p>Pembukaan cabang baru di berbagai Fakultas MIPA Indonesia.</p>
</div>

</div>

</section>

<section>

<h2 class="section-title">Sambutan Owner</h2>

<div class="owner">

<img src="https://images.unsplash.com/photo-1560250097-0b93528c311a">

<div>

<p>
Selamat datang di ALKAVIDA SOLUTION.
Kami berkomitmen menghadirkan produk kebersihan
berkualitas yang lahir dari inovasi ilmiah dan semangat
kewirausahaan Fakultas MIPA.
</p>

<br>

<h3>ALKAVIDA GROUP</h3>

</div>

</div>

</section>

<section id="produk">

<h2 class="section-title">Produk Unggulan</h2>

<div class="product-grid">

<div class="card product-card">

<img src="https://images.unsplash.com/photo-1600857544200-b2f666a9a2ec">

<h3>Sabun Clitoria Ternatea</h3>

<p>
Sabun herbal berbahan bunga telang yang membantu
membersihkan kulit secara alami.
</p>

</div>

<div class="card product-card">

<img src="https://images.unsplash.com/photo-1584305574647-acf8069a8a6f">

<h3>Sabun Castile</h3>

<p>
Sabun alami berbahan minyak nabati yang lembut
dan ramah lingkungan.
</p>

</div>

<div class="card product-card">

<img src="https://images.unsplash.com/photo-1556228453-efd6c1ff04f6">

<h3>Sabun Cyratus</h3>

<p>
Sabun ekstrak serai dengan sensasi segar dan aroma alami.
</p>

</div>

</div>

</section>

<section>

<h2 class="section-title">Sponsor</h2>

<div class="sponsor">

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/89/BPOM_logo.svg/1200px-BPOM_logo.svg.png">

<img src="https://via.placeholder.com/300x120?text=PT+Farmakimiatologi">

</div>

</section>

<section id="cabang">

<h2 class="section-title">Cabang ALKAVIDA</h2>

<div class="slider">

<div class="slide">

<img src="https://images.unsplash.com/photo-1562774053-701939374585">

<div class="slide-text">
<h3>Universitas Sam Ratulangi</h3>
<p>Cabang Pertama ALKAVIDA</p>
</div>

</div>

</div>

</section>

<section>

<h2 class="section-title">Testimoni</h2>

<div class="testimonial-grid">

<div class="card testimonial">
<p>"Produknya sangat berkualitas dan harum."</p>
★★★★★
</div>

<div class="card testimonial">
<p>"Sabun Castile menjadi pilihan keluarga kami."</p>
★★★★★
</div>

<div class="card testimonial">
<p>"Inovasi yang luar biasa dari mahasiswa MIPA."</p>
★★★★★
</div>

</div>

</section>

<section id="kontak">

<h2 class="section-title">Hubungi Kami</h2>

<div class="contact">

<div>

<h3>Alamat</h3>
<p>Fakultas MIPA</p>

<br>

<p>📞 +62 812-3456-7890</p>
<p>📧 info@alkavida.com</p>

<br>

<iframe
src="https://maps.google.com/maps?q=universitas%20sam%20ratulangi&t=&z=13&ie=UTF8&iwloc=&output=embed"
width="100%"
height="300"
style="border:0;border-radius:15px;">
</iframe>

</div>

<div class="contact-form">

<input type="text" placeholder="Nama">

<input type="email" placeholder="Email">

<input type="text" placeholder="Nomor Telepon">

<textarea rows="5" placeholder="Pesan"></textarea>

<button>Kirim Pesan</button>

</div>

</div>

</section>

<footer>

<h3>ALKAVIDA SOLUTION</h3>

<p>Clean Beyond Expectations</p>

<br>

<p>© 2026 ALKAVIDA SOLUTION. All Rights Reserved.</p>

</footer>

</body>
</html>
