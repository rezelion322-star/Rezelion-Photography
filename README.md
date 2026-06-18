<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portofolio Foto</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#f5f5f5;
    color:#333;
}

header{
    background:#222;
    color:white;
    text-align:center;
    padding:40px 20px;
}

header h1{
    font-size:2.5rem;
}

header p{
    margin-top:10px;
    color:#ccc;
}

.gallery{
    max-width:1200px;
    margin:40px auto;
    padding:20px;
    display:grid;
    grid-template-columns:repeat(auto-fit, minmax(300px, 1fr));
    gap:20px;
}

.photo{
    background:white;
    border-radius:10px;
    overflow:hidden;
    box-shadow:0 3px 10px rgba(0,0,0,0.1);
    transition:0.3s;
}

.photo:hover{
    transform:translateY(-5px);
}

.photo img{
    width:100%;
    height:250px;
    object-fit:cover;
}

.photo h3{
    padding:15px;
}

.photo p{
    padding:0 15px 15px;
    color:#666;
}

footer{
    background:#222;
    color:white;
    text-align:center;
    padding:20px;
    margin-top:40px;
}
</style>

</head>
<body>

<header>
    <h1>Portofolio Foto Saya</h1>
    <p>Koleksi hasil fotografi terbaik</p>
</header>

<section class="gallery">

    <div class="photo">
        <img src="https://picsum.photos/600/400?random=1" alt="Foto 1">
        <h3>Pemandangan Alam</h3>
        <p>Foto pegunungan saat matahari terbit.</p>
    </div>

    <div class="photo">
        <img src="https://picsum.photos/600/400?random=2" alt="Foto 2">
        <h3>Kota Malam</h3>
        <p>Keindahan lampu kota di malam hari.</p>
    </div>

    <div class="photo">
        <img src="https://picsum.photos/600/400?random=3" alt="Foto 3">
        <h3>Pantai</h3>
        <p>Suasana pantai yang tenang saat sore.</p>
    </div>

    <div class="photo">
        <img src="https://picsum.photos/600/400?random=4" alt="Foto 4">
        <h3>Hutan</h3>
        <p>Jalan setapak di tengah hutan hijau.</p>
    </div>

    <div class="photo">
        <img src="https://picsum.photos/600/400?random=5" alt="Foto 5">
        <h3>Air Terjun</h3>
        <p>Keindahan air terjun di daerah pegunungan.</p>
    </div>

    <div class="photo">
        <img src="https://picsum.photos/600/400?random=6" alt="Foto 6">
        <h3>Danau</h3>
        <p>Pemandangan danau yang jernih dan tenang.</p>
    </div>

</section>

<footer>
    <p>© 2026 Portofolio Foto | Dibuat dengan HTML & CSS</p>
</footer>

</body>
</html>
