```html
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MateoTia Sofa - Canapés Design & Confortables à Antananarivo</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
        }

        /* Header */
        header {
            background: linear-gradient(135deg, #2c3e50 0%, #3498db 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            text-decoration: none;
            color: white;
        }

        .nav-links {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        .nav-links a {
            color: white;
            text-decoration: none;
            transition: opacity 0.3s;
        }

        .nav-links a:hover {
            opacity: 0.8;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), 
                        url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1200 600"><rect fill="%23667" width="1200" height="600"/><text x="50%" y="50%" font-size="40" fill="white" text-anchor="middle">Canapés Design & Élégants</text></svg>');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            margin-top: 60px;
        }

        .hero-content h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease-out;
        }

        .hero-content p {
            font-size: 1.5rem;
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease-out 0.3s both;
        }

        .btn {
            display: inline-block;
            padding: 15px 40px;
            background: #e74c3c;
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-size: 1.1rem;
            transition: transform 0.3s, box-shadow 0.3s;
            animation: fadeInUp 1s ease-out 0.6s both;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Sections */
        section {
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #2c3e50;
        }

        /* About */
        .about {
            background: #f8f9fa;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
            align-items: center;
        }

        .about-text {
            font-size: 1.1rem;
            line-height: 1.8;
        }

        .about-image {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            height: 400px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.5rem;
        }

        /* Products */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s;
        }

        .product-card:hover {
            transform: translateY(-10px);
        }

        .product-image {
            height: 250px;
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            font-size: 1.2rem;
        }

        .product-info {
            padding: 1.5rem;
        }

        .product-info h3 {
            margin-bottom: 0.5rem;
            color: #2c3e50;
        }

        .price {
            color: #e74c3c;
            font-size: 1.3rem;
            font-weight: bold;
            margin: 1rem 0;
        }

        /* Features */
        .features {
            background: #2c3e50;
            color: white;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 2rem;
            text-align: center;
        }

        .feature-item {
            padding: 2rem;
        }

        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        /* Contact */
        .contact {
            background: #f8f9fa;
        }

        .contact-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 3rem;
        }

        .contact-info {
            display: flex;
            flex-direction: column;
            gap: 1.5rem;
        }

        .contact-item {
            display: flex;
            align-items: center;
            gap: 1rem;
            font-size: 1.1rem;
        }

        .contact-form {
            background: white;
            padding: 2rem;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }

        .form-group {
            margin-bottom: 1.5rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
        }

        .form-group input,
        .form-group textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }

        .form-group textarea {
            height: 150px;
            resize: vertical;
        }

        /* Footer */
        footer {
            background: #1a252f;
            color: white;
            padding: 3rem 0 1rem;
            text-align: center;
        }

        .social-links {
            display: flex;
            justify-content: center;
            gap: 2rem;
            margin-bottom: 2rem;
        }

        .social-links a {
            color: white;
            font-size: 1.5rem;
            text-decoration: none;
            transition: color 0.3s;
        }

        .social-links a:hover {
            color: #3498db;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .hero-content h1 {
                font-size: 2rem;
            }

            .about-content,
            .contact-grid {
                grid-template-columns: 1fr;
            }

            .products-grid {
                grid-template-columns: 1fr;
            }
        }

        /* WhatsApp Button */
        .whatsapp-btn {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: #25d366;
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            text-decoration: none;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            transition: transform 0.3s;
            z-index: 999;
        }

        .whatsapp-btn:hover {
            transform: scale(1.1);
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container">
            <nav>
                <a href="#" class="logo">🛋️ MateoTia Sofa</a>
                <ul class="nav-links">
                    <li><a href="#accueil">Accueil</a></li>
                    <li><a href="#apropos">À Propos</a></li>
                    <li><a href="#produits">Produits</a></li>
                    <li><a href="#avantages">Avantages</a></li>
                    <li><a href="#contact">Contact</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="accueil" class="hero">
        <div class="hero-content">
            <h1>MateoTia Sofa</h1>
            <p>La qualité et le confort au meilleur prix à Antananarivo</p>
            <a href="#produits" class="btn">Découvrir nos canapés</a>
        </div>
    </section>

    <!-- About Section -->
    <section id="apropos" class="about">
        <div class="container">
            <h2 class="section-title">Qui sommes-nous ?</h2>
            <div class="about-content">
                <div class="about-text">
                    <p><strong>Chez MateoTia Sofa</strong>, nous avons tout ce qu'il faut pour vous faire craquer ! 🛋️✨</p>
                    <br>
                    <p>Nous proposons des <strong>canapés design, confortables et élégants</strong>, adaptés à tous les styles et budgets. Notre showroom à Antananarivo vous accueille avec une large gamme de meubles tendances.</p>
                    <br>
                    <p>Avec plus de <strong>53 000 followers</strong> sur Facebook, nous sommes la référence en matière de mobilier à Madagascar. La satisfaction de nos clients est notre priorité absolue.</p>
                    <br>
                    <p>📍 Basé à Antananarivo, Madagascar</p>
                </div>
                <div class="about-image">
                    🛋️ Showroom MateoTia
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section id="produits">
        <div class="container">
            <h2 class="section-title">Nos Produits</h2>
            <div class="products-grid">
                <div class="product-card">
                    <div class="product-image">Canapé Design Moderne</div>
                    <div class="product-info">
                        <h3>Canapé Design Premium</h3>
                        <p>Confort exceptionnel avec un design contemporain qui s'adapte à tous les intérieurs.</p>
                        <div class="price">Prix sur demande</div>
                        <a href="https://wa.me/261342847429" class="btn" style="padding: 10px 25px; font-size: 0.9rem;">Demander un devis</a>
                    </div>
                </div>

                <div class="product-card">
                    <div class="product-image">Canapé Confortable</div>
                    <div class="product-info">
                        <h3>Canapé Confort Plus</h3>
                        <p>Idéal pour les moments de détente en famille. Matériaux de haute qualité.</p>
                        <div class="price">Jusqu'à -50% de réduction</div>
                        <a href="https://wa.me/261342847429" class="btn" style="padding: 10px 25px; font-size: 0.9rem;">En savoir plus</a>
                    </div>
                </div>

                <div class="product-card">
                    <div class="product-image">Canapé Élégant</div>
                    <div class="product-info">
                        <h3>Canapé Élégance</h3>
                        <p>L'alliance parfaite entre style et confort. Disponible en plusieurs couleurs.</p>
                        <div class="price">Promotion spéciale</div>
                        <a href="https://wa.me/261342847429" class="btn" style="padding: 10px 25px; font-size: 0.9rem;">Nous contacter</a>
                    </div>
                </div>

                <div class="product-card">
                    <div class="product-image">Mobilier Complet</div>
                    <div class="product-info">
                        <h3>Ensemble Mobilier</h3>
                        <p>Gamme complète de meubles pour équiper toute votre maison.</p>
                        <div class="price">Meilleur prix garanti</div>
                        <a href="https://wa.me/261342847429" class="btn" style="padding: 10px 25px; font-size: 0.9rem;">Voir le catalogue</a>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section id="avantages" class="features">
        <div class="container">
            <h2 class="section-title" style="color: white;">Pourquoi choisir MateoTia Sofa ?</h2>
            <div class="features-grid">
                <div class="feature-item">
                    <div class="feature-icon">✓</div>
                    <h3>Qualité Supérieure</h3>
                    <p>Des matériaux soigneusement sélectionnés pour une durabilité exceptionnelle</p>
                </div>
                <div class="feature-item">
                    <div class="feature-icon">💰</div>
                    <h3>Prix Irrésistibles</h3>
                    <p>Le meilleur rapport qualité-prix avec des promotions régulières jusqu'à -50%</p>
                </div>
                <div class="feature-item">
                    <div class="feature-icon">🎨</div>
                    <h3>Design Tendance</h3>
                    <p>Des modèles modernes et élégants pour tous les styles d'intérieur</p>
                </div>
                <div class="feature-item">
                    <div class="feature-icon">🚚</div>
                    <h3>Livraison Rapide</h3>
                    <p>Service de livraison efficace dans tout Antananarivo</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="contact">
        <div class="container">
            <h2 class="section-title">Contactez-nous</h2>
            <div class="contact-grid">
                <div class="contact-info">
                    <div class="contact-item">
                        <span>📍</span>
                        <div>
                            <strong>Adresse:</strong><br>
                            Antananarivo, Madagascar
                        </div>
                    </div>
                    <div class="contact-item">
                        <span>📱</span>
                        <div>
                            <strong>Téléphone:</strong><br>
                            034 28 474 29<br>
                            032 76 387 04
                        </div>
                    </div>
                    <div class="contact-item">
                        <span>💬</span>
                        <div>
                            <strong>WhatsApp:</strong><br>
                            034 28 474 29
                        </div>
                    </div>
                    <div class="contact-item">
                        <span>👥</span>
                        <div>
                            <strong>Facebook:</strong><br>
                            <a href="https://www.facebook.com/MateoTiaSofa/" target="_blank" style="color: #3498db;">MateoTia Sofa</a><br>
                            Plus de 53 000 followers
                        </div>
                    </div>
                    <div class="contact-item">
                        <span>🕐</span>
                        <div>
                            <strong>Horaires:</strong><br>
                            Lundi - Samedi: 8h00 - 18h00<br>
                            Dimanche: Sur rendez-vous
                        </div>
                    </div>
                </div>

                <div class="contact-form">
                    <h3 style="margin-bottom: 1.5rem; color: #2c3e50;">Envoyez-nous un message</h3>
                    <form onsubmit="event.preventDefault(); alert('Message envoyé! Nous vous contacterons bientôt.');">
                        <div class="form-group">
                            <label for="name">Nom complet</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="phone">Téléphone</label>
                            <input type="tel" id="phone" name="phone" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" name="email">
                        </div>
                        <div class="form-group">
                            <label for="message">Votre message</label>
                            <textarea id="message" name="message" placeholder="Décrivez le canapé ou meuble qui vous intéresse..." required></textarea>
                        </div>
                        <button type="submit" class="btn" style="width: 100%; border: none; cursor: pointer;">Envoyer le message</button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="social-links">
                <a href="https://www.facebook.com/MateoTiaSofa/" target="_blank" title="Facebook">📘 Facebook</a>
                <a href="https://wa.me/261342847429" target="_blank" title="WhatsApp">💬 WhatsApp</a>
            </div>
            <p>&copy; 2026 MateoTia Sofa. Tous droits réservés.</p>
            <p style="margin-top: 1rem; font-size: 0.9rem; opacity: 0.8;">
                La qualité et le confort au meilleur prix | Antananarivo, Madagascar
            </p>
        </div>
    </footer>

    <!-- WhatsApp Floating Button -->
    <a href="https://wa.me/261342847429" class="whatsapp-btn" target="_blank" title="Contactez-nous sur WhatsApp">
        💬
    </a>

    <!-- Smooth Scroll Script -->
    <script>
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Add scroll effect to header
        window.addEventListener('scroll', () => {
            const header = document.querySelector('header');
            if (window.scrollY > 100) {
                header.style.background = 'rgba(44, 62, 80, 0.95)';
            } else {
                header.style.background = 'linear-gradient(135deg, #2c3e50 0%, #3498db 100%)';
            }
        });
    </script>
</body>
</html>
