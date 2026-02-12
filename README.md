<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <title>Web Kelas IX E</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f4f6f9;
        }

        header {
            background-color: #2c3e50;
            color: white;
            padding: 15px;
            text-align: center;
        }

        nav {
            background-color: #34495e;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: yellow;
        }

        section {
            padding: 20px;
            display: none;
        }

        .active {
            display: block;
        }

        .card {
            background: white;
            padding: 15px;
            margin: 10px 0;
            border-radius: 8px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        }

        footer {
            background-color: #2c3e50;
            color: white;
            text-align: center;
            padding: 10px;
            margin-top: 20px;
        }
    </style>
</head>
<body>

<header>
    <h1>Welcome To Kelas IX E</h1>
    <p>SMP NEGERI 45 SURABAYA</p>
</header>

<nav>
    <a href="#" onclick="showPage('home')">Beranda</a>
    <a href="#" onclick="showPage('Jam Mapel')">Jam Mapel</a>
    <a href="#" onclick="showPage('siswa')">Daftar Siswa</a>
</nav>

<section id="home" class="active">
    <h2>Selamat Datang</h2>
   
    <div class="card">
        Website ini digunakan untuk berbagi informasi kelas, materi, dan daftar siswa.
    </div>
</section>

<section id="Jam Mapel">
   <img src="Gambar/gambar.1.jpg" alt="jadwal">

</section>

<section id="siswa">
    <h2>Daftar Siswa</h2>
    <div class="card">1. Ajeng Regina P</div>
    <div class="card">2. Akmal Hamzah Embun A</div>
    <div class="card">3. Alvino Fitra Pradana</div>
    <div class="card">4. Amirah Rifat Shubi</div>
    <div class="card">5. Andini Maretha Nugroho</div>
    <div class="card">6. Aulia </div>
    </div>
</section>

<footer>
    &copy; 2026 Kelas IX E
</footer>

<script>
    function showPage(pageId) {
        let sections = document.querySelectorAll("section");
        sections.forEach(section => {
            section.classList.remove("active");
        });

        document.getElementById(pageId).classList.add("active");
    }
</script>

</body>
</html>
