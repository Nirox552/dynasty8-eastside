<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dynasty 8 | Eastside RP</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        :root {
            --primary: #f1c40f; /* Jaune Dynasty 8 */
            --dark: #1a1a1a;
            --light: #ffffff;
            --gray: #2d2d2d;
        }

        body {
            margin: 0;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--dark);
            color: var(--light);
        }

        /* Barre de navigation */
        nav {
            background: rgba(0, 0, 0, 0.9);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: fixed;
            width: 90%;
            z-index: 1000;
            border-bottom: 2px solid var(--primary);
        }

        .logo {
            font-weight: bold;
            font-size: 1.5rem;
            color: var(--primary);
            text-transform: uppercase;
            letter-spacing: 2px;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            margin-left: 20px;
            font-size: 0.9rem;
            transition: 0.3s;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        /* Hero Section */
        .hero {
            height: 80vh;
            background: linear-gradient(rgba(0,0,0,0.6), rgba(0,0,0,0.6)), 
                        url('https://i.imgur.com/8YvQ9p4.jpg'); /* Image de Los Santos */
            background-size: cover;
            background-position: center;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding-top: 60px;
        }

        .hero h1 {
            font-size: 4rem;
            margin-bottom: 10px;
            text-transform: uppercase;
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 600px;
        }

        .btn-main {
            margin-top: 20px;
            padding: 12px 30px;
            background: var(--primary);
            color: black;
            text-decoration: none;
            font-weight: bold;
            border-radius: 5px;
            transition: 0.3s;
        }

        /* Grille des biens */
        .container {
            padding: 50px 10%;
        }

        .section-title {
            border-left: 5px solid var(--primary);
            padding-left: 15px;
            margin-bottom: 40px;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .property-card {
            background: var(--gray);
            border-radius: 10px;
            overflow: hidden;
            transition: transform 0.3s;
        }

        .property-card:hover {
            transform: translateY(-10px);
        }

        .property-img {
            width: 100%;
            height: 200px;
            background-color: #444;
            background-size: cover;
        }

        .property-info {
            padding: 20px;
        }

        .tag {
            background: var(--primary);
            color: black;
            padding: 3px 10px;
            font-size: 0.7rem;
            font-weight: bold;
            border-radius: 3px;
            text-transform: uppercase;
        }

        .price {
            display: block;
            margin-top: 10px;
            color: var(--primary);
            font-size: 1.3rem;
            font-weight: bold;
        }

        /* Footer */
        footer {
            background: black;
            text-align: center;
            padding: 40px;
            margin-top: 50px;
            border-top: 1px solid #333;
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo">Dynasty 8 <span style="color:white">Eastside</span></div>
        <div class="nav-links">
            <a href="#">Accueil</a>
            <a href="#">Catalogue</a>
            <a href="#">Garages</a>
            <a href="#">Cohérences</a>
            <a href="#">Services</a>
        </div>
    </nav>

    <header class="hero">
        <h1>Bienvenue chez Dynasty 8</h1>
        <p>L'agence leader sur Eastside. Du studio au manoir de luxe, nous réalisons vos rêves immobiliers.</p>
        <a href="#catalogue" class="btn-main">VOIR LES BIENS</a>
    </header>

    <div class="container" id="catalogue">
        <div class="section-title">
            <h2>NOS COUPS DE CŒUR</h2>
            <p>Sélection exclusive pour les citoyens d'Eastside</p>
        </div>

        <div class="grid">
            <div class="property-card">
                <div class="property-img" style="background-image: url('https://img.gta5-mods.com/posts/312019-3.jpg');"></div>
                <div class="property-info">
                    <span class="tag">Villa de luxe</span>
                    <h3>Eclipse Towers - Penthouse</h3>
                    <p>3 chambres, salle de sport, vue panoramique.</p>
                    <span class="price">1,500,000 $</span>
                </div>
            </div>

            <div class="property-card">
                <div class="property-img" style="background-image: url('https://i.ytimg.com/vi/q_M6u-Wp7K4/maxresdefault.jpg');"></div>
                <div class="property-info">
                    <span class="tag">Appartement</span>
                    <h3>Del Perro Heights n°7</h3>
                    <p>Idéal pour jeune entrepreneur. Proche plage.</p>
                    <span class="price">450,000 $</span>
                </div>
            </div>

            <div class="property-card">
                <div class="property-img" style="background-image: url('https://static.wikia.nocookie.net/gtawiki/images/4/41/Unit2PoplarSt-GTAO-Exterior.png');"></div>
                <div class="property-info">
                    <span class="tag">Garage</span>
                    <h3>Entrepôt - La Mesa</h3>
                    <p>Stockage 10 véhicules. Sécurité renforcée.</p>
                    <span class="price">200,000 $</span>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <p>&copy; 2024 Dynasty 8 Real Estate - Eastside FiveM. Développé pour le RP.</p>
    </footer>

</body>
</html>
