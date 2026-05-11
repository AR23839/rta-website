# rta-website<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>RTA GPS SHOP MAROC</title>

  <style>
    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      font-family:Arial, sans-serif;
    }

    body{
      background:#111;
      color:white;
    }

    header{
      background:#000;
      padding:20px 8%;
      display:flex;
      justify-content:space-between;
      align-items:center;
      border-bottom:1px solid #222;
      position:sticky;
      top:0;
    }

    .logo{
      font-size:28px;
      font-weight:bold;
      color:#ff0000;
    }

    nav a{
      color:white;
      text-decoration:none;
      margin-left:25px;
      transition:0.3s;
    }

    nav a:hover{
      color:#ff0000;
    }

    .hero{
      height:90vh;
      background:url('https://images.unsplash.com/photo-1503376780353-7e6692767b70?q=80&w=1600&auto=format&fit=crop') center/cover;
      display:flex;
      align-items:center;
      padding:0 8%;
    }

    .hero-content{
      max-width:600px;
    }

    .hero h1{
      font-size:60px;
      margin-bottom:20px;
    }

    .hero p{
      font-size:20px;
      color:#ddd;
      margin-bottom:30px;
    }

    .btn{
      display:inline-block;
      padding:14px 30px;
      background:#ff0000;
      color:white;
      text-decoration:none;
      border-radius:8px;
      transition:0.3s;
    }

    .btn:hover{
      background:#cc0000;
    }

    .products{
      padding:80px 8%;
    }

    .section-title{
      text-align:center;
      font-size:40px;
      margin-bottom:50px;
    }

    .product-grid{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:30px;
    }

    .card{
      background:#1b1b1b;
      border-radius:15px;
      overflow:hidden;
      transition:0.3s;
    }

    .card:hover{
      transform:translateY(-10px);
    }

    .card img{
      width:100%;
      height:250px;
      object-fit:cover;
    }

    .card-content{
      padding:20px;
    }

    .card h3{
      margin-bottom:10px;
    }

    .price{
      color:#ff0000;
      font-size:24px;
      margin:15px 0;
      font-weight:bold;
    }

    .features{
      padding:80px 8%;
      background:#181818;
    }

    .features-list{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
      gap:25px;
      margin-top:40px;
    }

    .feature-box{
      background:#222;
      padding:30px;
      border-radius:12px;
      text-align:center;
    }

    footer{
      background:#000;
      padding:40px 8%;
      text-align:center;
      margin-top:50px;
      border-top:1px solid #222;
    }

    footer p{
      color:#aaa;
      margin-top:10px;
    }

    .whatsapp{
      position:fixed;
      bottom:20px;
      right:20px;
      background:#25D366;
      color:white;
      width:65px;
      height:65px;
      border-radius:50%;
      display:flex;
      justify-content:center;
      align-items:center;
      font-size:30px;
      text-decoration:none;
    }

  </style>
</head>

<body>

  <header>
    <div class="logo">RTA GPS</div>

    <nav>
      <a href="#">Accueil</a>
      <a href="#">Produits</a>
      <a href="#">Services</a>
      <a href="#">Contact</a>
    </nav>
  </header>

  <section class="hero">
    <div class="hero-content">
      <h1>RTA GPS SHOP MAROC</h1>

      <p>
        Protection et suivi GPS professionnel pour voitures,
        motos et camions partout au Maroc.
      </p>

      <a href="https://wa.me/212600000000" class="btn">
        Commander Maintenant
      </a>
    </div>
  </section>

  <section class="products">

    <h2 class="section-title">Nos GPS</h2>

    <div class="product-grid">

      <div class="card">
        <img src="https://m.media-amazon.com/images/I/61M8L7J0m1L.jpg">

        <div class="card-content">
          <h3>GPS Voiture 4G</h3>

          <p>
            Suivi en direct + coupure moteur.
          </p>

          <div class="price">499 DH</div>

          <a href="#" class="btn">Commander</a>
        </div>
      </div>

      <div class="card">
        <img src="https://m.media-amazon.com/images/I/61T8qJ8L0TL.jpg">

        <div class="card-content">
          <h3>Mini GPS Magnétique</h3>

          <p>
            Batterie longue durée et localisation précise.
          </p>

          <div class="price">350 DH</div>

          <a href="#" class="btn">Commander</a>
        </div>
      </div>

      <div class="card">
        <img src="https://m.media-amazon.com/images/I/71lI6wQw7LL.jpg">

        <div class="card-content">
          <h3>GPS Moto</h3>

          <p>
            Étanche et suivi temps réel.
          </p>

          <div class="price">450 DH</div>

          <a href="#" class="btn">Commander</a>
        </div>
      </div>

    </div>

  </section>

  <section class="features">

    <h2 class="section-title">Pourquoi Choisir RTA ?</h2>

    <div class="features-list">

      <div class="feature-box">
        <h3>Suivi en Direct</h3>
      </div>

      <div class="feature-box">
        <h3>Application Mobile</h3>
      </div>

      <div class="feature-box">
        <h3>Coupure Moteur</h3>
      </div>

      <div class="feature-box">
        <h3>Support WhatsApp</h3>
      </div>

    </div>

  </section>

  <footer>

    <h2>RTA GPS SHOP MAROC</h2>

    <p>GPS Tracker Professionnel au Maroc</p>

    <p>WhatsApp : +212 +212 695-431842</p>

  </footer>

  <a href="https://wa.me/+212 695-431842" class="whatsapp">
    ☎
  </a>

</body>
</html>
