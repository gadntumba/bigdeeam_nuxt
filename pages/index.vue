<template>
  <div>
    <header id="header" class="header d-flex align-items-center sticky-top">
    <div class="container-fluid container-xl position-relative d-flex align-items-center justify-content-between">

      <a href="index.html" class="logo d-flex align-items-center">
        <!-- Uncomment the line below if you also wish to use an image logo -->
        <!-- <img src="assets/img/logo.webp" alt=""> -->
        
        <h1 class="logo"><img height="80px" src="~assets/img/bigdream_logo-removebg-preview.png" alt=""></h1>
      </a>

      <nav id="navmenu" class="navmenu">
        <ul>
          <li><a href="index.html" class="active">Accueil</a></li>
          <li><a href="about.html">A propos</a></li>
          <li><a href="properties.html">Propriétés</a></li>
          <li><a href="services.html">Services</a></li>
          <li><a href="agents.html">Agents</a></li>
          <li><a href="blog.html">Blog</a></li>
          <li class="dropdown"><a href="#">Carrières<span></span> <i class="bi bi-chevron-down toggle-dropdown"></i></a>
            <ul>
              <li><a href="property-details.html">Property Details</a></li>
              <li><a href="service-details.html">Service Details</a></li>
              <li><a href="agent-profile.html">Agent Profile</a></li>
              <li><a href="blog-details.html">Blog Details</a></li>
              <li><a href="terms.html">Terms</a></li>
              <li><a href="privacy.html">Privacy</a></li>
              <li><a href="404.html">404</a></li>
            </ul>
          </li>

          
          <li><button class="get-started">Contactez-nous</button></li>
        </ul>
        <i class="mobile-nav-toggle d-xl-none bi bi-list"></i>
      </nav>

    </div>
    </header>
    <main class="main">
      <!-- Hero Section -->
      <section id="hero" class="hero section">

      <div class="container" data-aos="fade-up" data-aos-delay="100">

        <div class="hero-wrapper">
          <div class="row g-4">

            <div class="col-lg-6">
              <div class="hero-content" data-aos="zoom-in" data-aos-delay="200">
                <div class="content-header">
                  <span class="hero-label">
                    <i class="bi bi-house-heart"></i>
                    Des maisons de rêve vous attendent.
                  </span>
                  <h1>Trouvez votre propriété idéale avec les conseils d'experts.</h1>
                  <p>Chez BIGDREAM CONSTRUCTION, nous croyons que chaque projet commence par une vision, un rêve, une idée. Qu’il s’agisse de construire une maison, rénover un espace, ériger un immeuble ou concevoir un plan architectural, nous mettons tout en œuvre pour transformer vos ambitions en réalisations concrètes. Grâce à notre expertise, notre passion pour le métier et notre engagement envers la qualité, nous accompagnons chaque client de la conception à la finition, avec professionnalisme et écoute. Votre rêve devient notre mission. Et ensemble, nous bâtissons bien plus que des murs : nous construisons l’avenir.</p>
                </div>

                <div class="achievement-grid" data-aos="fade-up" data-aos-delay="400">
                  <div class="achievement-item">
                    <div class="achievement-number">
                      <span data-purecounter-start="0" data-purecounter-end="1250" data-purecounter-duration="1" class="purecounter">+10</span>
                    </div>
                    <span class="achievement-text">Partenaires clés.</span>
                  </div>
                  <div class="achievement-item">
                    <div class="achievement-number">
                      <span data-purecounter-start="0" data-purecounter-end="89" data-purecounter-duration="1" class="purecounter">+20</span>
                    </div>
                    <span class="achievement-text"> Agents experts</span>
                  </div>
                  <div class="achievement-item">
                    <div class="achievement-number">
                      <span data-purecounter-start="0" data-purecounter-end="96" data-purecounter-duration="1" class="purecounter">100%</span>
                    </div>
                    <span class="achievement-text">Taux de réussite</span>
                  </div>
                </div>
              </div>
              
            </div><!-- End Hero Content -->

            <div class="col-lg-6">
              <div class="hero-visual" data-aos="fade-left" data-aos-delay="400">
                <div class="visual-container">
                  <div class="featured-property">
                    <img src="~assets/img/im3.jpg" alt="Featured Property" class="img-fluid">
                    <div class="property-info">
                      <!--<div class="property-price">$925,000</div>-->
                      <div class="property-details">
                        <span><i class="bi bi-geo-alt"></i> Libération 16A, Q/Kingu, C/Selembao</span>
                        <span><i class="bi bi-house"></i> 4 Bed, 3 Bath</span>
                      </div>
                    </div>
                  </div>

                  <div class="overlay-images">
                    <div class="overlay-img overlay-1">
                      <img src="assets/img/about3.jpg" alt="Interior View" class="img-fluid">
                    </div>
                    <div class="overlay-img overlay-2">
                      <img src="assets/img/i6.jpg" alt="Exterior View" class="img-fluid">
                    </div>
                  </div>

                  <div class="agent-card">
                    <div class="agent-profile">
                      <img src="assets/img/real-estate/agent-7.webp" alt="Agent Profile" class="agent-photo">
                      <div class="agent-info">
                        <h4>Bernadin WOLA</h4>
                        <p>C.E.O</p>
                        <div class="agent-rating">
                          <div class="stars">
                            <i class="bi bi-star-fill"></i>
                            <i class="bi bi-star-fill"></i>
                            <i class="bi bi-star-fill"></i>
                            <i class="bi bi-star-fill"></i>
                            <i class="bi bi-star-fill"></i>
                          </div>
                          <span class="rating-text">5.0 (94 reviews)</span>
                        </div>
                      </div>
                    </div>
                    <button class="contact-agent-btn">
                      <i class="bi bi-chat-dots" >
                        <a href="https://wa.me/243822931202?text=Bonjour%20je%20souhaite%20obtenir%20des%20informations"></a>
                      </i>
                    </button>
                  </div>
                </div>
              </div>
            </div><!-- End Hero Visual -->

          </div>
        </div>

      </div>

      </section><!-- /Hero Section -->
      <!-- Home About Section -->
      <section id="home-about" class="home-about section">

      <div class="container" data-aos="fade-up" data-aos-delay="100">

        <div class="row gy-5">

          <div class="col-lg-5" data-aos="zoom-in" data-aos-delay="200">
            <div class="image-gallery">
              <div class="primary-image">
                <img src="~assets/img/realisations/batimentR3.jpg" alt="Modern Property" class="img-fluid">
                <div class="experience-badge">
                  <div class="badge-content">
                    <div class="number"><span data-purecounter-start="0" data-purecounter-end="15" data-purecounter-duration="1" class="purecounter"></span>+</div>
                    <div class="text">Years<br>Experience</div>
                  </div>
                </div>
              </div>
              <div class="secondary-image">
                <img src="assets/img/realisations/maison.jpg" alt="Luxury Interior" class="img-fluid">
              </div>
            </div>
          </div>

          <div class="col-lg-7" data-aos="fade-left" data-aos-delay="300">
            <div class="content">
              <div class="section-header">
                <span class="section-label">A propos de nous.</span>
                <h2>Building Dreams, Creating Homes Since 2008</h2>
              </div>

              <p>Big Dream construction Sarlu est une entreprise basée a Kinshasa dans le domaine de construction. 
                Nous sommes une entreprise de construction spécialisée dans le domaine de bâtiment, dans le projet d’infrastructure routière tel que les caniveaux.
                Nous vous offrons un service de qualité avec professionnalisme, précision et sécurité.
               </p>

              <div class="achievements-list">
                <div class="achievement-item">
                  <div class="achievement-icon">
                    <i class="bi bi-house-door"></i>
                  </div>
                  <div class="achievement-content">
                    <h4><span data-purecounter-start="0" data-purecounter-end="3200" data-purecounter-duration="2" class="purecounter"></span>+ Properties Sold</h4>
                    <p>Successfully completed transactions</p>
                  </div>
                </div>
                <div class="achievement-item">
                  <div class="achievement-icon">
                    <i class="bi bi-people"></i>
                  </div>
                  <div class="achievement-content">
                    <h4><span data-purecounter-start="0" data-purecounter-end="98" data-purecounter-duration="1" class="purecounter"></span>98% Client Satisfaction</h4>
                    <p>Happy customers recommend us</p>
                  </div>
                </div>
              </div>

              <div class="action-section">
                <a href="" class="btn-cta">
                  <span>En savoir plus</span>
                  <i class="bi bi-arrow-right"></i>
                </a>
                <div class="contact-info">
                  <div class="contact-icon">
                    <i class="bi bi-telephone"></i>
                  </div>
                  <div class="contact-details">
                    <span>Call us today</span>
                    <strong>+1 (555) 123-4567</strong>
                  </div>
                </div>
              </div>
            </div>
          </div>

        </div>

      </div>

      </section>
      <!-- /Home About Section -->

      <!-- Featured Properties Section -->
      <section id="featured-properties" class="featured-properties section">
        <div class="container" data-aos="fade-up" data-aos-delay="100">
          <div class="hero-wrapper">
          <div class="row g-4">

            <div class="col-lg-6">
              <div class="hero-content" data-aos="zoom-in" data-aos-delay="200">
                <div class="content-header">
                  <span class="hero-label">
                    <i class="bi bi-house-heart"></i>
                    Nos réalisations en un temps record.
                  </span>
                  
                </div>
              </div>
            </div>
          </div>
          </div>
        </div>

      <div class="container" data-aos="fade-up" data-aos-delay="100">

        <div class="row gy-5">

          <div class="col-lg-4">

            <div class="properties-sidebar">

              <div class="sidebar-property-card" data-aos="fade-left" data-aos-delay="300">
                <div class="sidebar-property-image">
                  <img src="~assets/img/realisations/batimentR3.jpg" alt="Modern Condo" class="img-fluid">
                  <!--<div class="sidebar-property-badge hot">Hot Deal</div>-->
                </div>
                <div class="sidebar-property-content">
                  <p>Projet de construction de bâtiment du type R+3 contenant 8 appartements de 2 chambres, salon, salle à manger, cuisines,
                    deux salles de bain et 3 maisons commerciales</p>
                  <!--<div class="sidebar-location">-->
                    <!--<i class="bi bi-pin-map"></i>-->
                    <!--<span>Seattle, WA 98101</span>-->
                  <!--</div>-->
                  <!--<div class="sidebar-specs">-->
                    <!--<span><i class="bi bi-house"></i> 3 BR</span>-->
                    <!--<span><i class="bi bi-droplet"></i> 2 BA</span>-->
                    <!--<span><i class="bi bi-rulers"></i> 2,100 sq ft</span>-->
                  <!--</div>-->
                  <div class="sidebar-price-row">
                    <!--<div class="sidebar-price">$1,595,000</div>-->
                    <a href="" class="sidebar-btn">Voir plus <i class="bi bi-arrow-right"></i></a>
                  </div>
                </div>
              </div>

              <div class="sidebar-property-card" data-aos="fade-left" data-aos-delay="300">
                <div class="sidebar-property-image">
                  <img src="~assets/img/realisations/maison.jpg" alt="Modern Condo" class="img-fluid">
                  <!--<div class="sidebar-property-badge hot">Hot Deal</div>-->
                </div>
                <div class="sidebar-property-content">
                  <p>Projet de construction d'une maison basse dans la commune de Ngaliema.</p>
                  <!--<div class="sidebar-location">-->
                    <!--<i class="bi bi-pin-map"></i>-->
                    <!--<span>Seattle, WA 98101</span>-->
                  <!--</div>-->
                  <!--<div class="sidebar-specs">-->
                    <!--<span><i class="bi bi-house"></i> 3 BR</span>-->
                    <!--<span><i class="bi bi-droplet"></i> 2 BA</span>-->
                    <!--<span><i class="bi bi-rulers"></i> 2,100 sq ft</span>-->
                  <!--</div>-->
                  <div class="sidebar-price-row">
                    <!--<div class="sidebar-price">$1,595,000</div>-->
                    <a href="" class="sidebar-btn">Voir plus <i class="bi bi-arrow-right"></i></a>
                  </div>
                </div>
              </div>

            </div>

          </div>
          <div class="col-lg-4">

            <div class="properties-sidebar">

              <div class="sidebar-property-card" data-aos="fade-left" data-aos-delay="300">
                <div class="sidebar-property-image">
                  <img src="~assets/img/realisations/caniveau.jpg" alt="Modern Condo" class="img-fluid">
                  <!--<div class="sidebar-property-badge hot">Hot Deal</div>-->
                </div>
                <div class="sidebar-property-content">
                  <p>Projet Rocade Sud-Est: Construction des caniveaux des sections 80x80, 60x60.</p>
                  <!--<div class="sidebar-location">-->
                    <!--<i class="bi bi-pin-map"></i>-->
                    <!--<span>Seattle, WA 98101</span>-->
                  <!--</div>-->
                  <!--<div class="sidebar-specs">-->
                    <!--<span><i class="bi bi-house"></i> 3 BR</span>-->
                    <!--<span><i class="bi bi-droplet"></i> 2 BA</span>-->
                    <!--<span><i class="bi bi-rulers"></i> 2,100 sq ft</span>-->
                  <!--</div>-->
                  <div class="sidebar-price-row">
                    <!--<div class="sidebar-price">$1,595,000</div>-->
                    <a href="" class="sidebar-btn">Voir plus <i class="bi bi-arrow-right"></i></a>
                  </div>
                </div>
              </div>

              <div class="sidebar-property-card" data-aos="fade-left" data-aos-delay="400">
                <div class="sidebar-property-image">
                  <img src="assets/img/realisations/forage2.jpg" alt="Family Home" class="img-fluid">
                  
                </div>
                <div class="sidebar-property-content">
                  <p>Projet de forages réalisé dans la ville de Kinshasa, 
                    de profondeur de 80 mètre dans la commune de Kimbanseke.</p>
                  <!--<div class="sidebar-location">-->
                    <!--<i class="bi bi-pin-map"></i>-->
                    <!--<span>Portland, OR 97201</span>-->
                  <!--</div>-->
                  <!--<div class="sidebar-specs">-->
                    <!--<span><i class="bi bi-house"></i> 4 BR</span>-->
                    <!--<span><i class="bi bi-droplet"></i> 3 BA</span>-->
                    <!--<span><i class="bi bi-rulers"></i> 3,100 sq ft</span>-->
                  <!--</div>-->
                  <!--<div class="sidebar-price-row">-->
                    <!--<div class="sidebar-price">$925,000</div>-->
                    <div class="sidebar-price-row">
                      <!--<div class="sidebar-price">$1,595,000</div>-->
                      <a href="" class="sidebar-btn">Voir plus <i class="bi bi-arrow-right"></i></a>
                    </div>
                </div>
                
              </div>

            </div>

          </div>
          <div class="col-lg-4">

            <div class="properties-sidebar">

              <div class="sidebar-property-card" data-aos="fade-left" data-aos-delay="300">
                <div class="sidebar-property-image">
                  <img src="~assets/img/realisations/batimentR+1.jpg" alt="Modern Condo" class="img-fluid">
                  <!--<div class="sidebar-property-badge hot">Hot Deal</div>-->
                </div>
                <div class="sidebar-property-content">
                  <p>Projet de construction de batiment R+1 contenant 2 appartements de 2 chambres, 
                    salon, salle à manger, cuisine et salle de bain</p>
                  <!--<div class="sidebar-location">-->
                    <!--<i class="bi bi-pin-map"></i>-->
                    <!--<span>Seattle, WA 98101</span>-->
                  <!--</div>-->
                  <!--<div class="sidebar-specs">-->
                    <!--<span><i class="bi bi-house"></i> 3 BR</span>-->
                    <!--<span><i class="bi bi-droplet"></i> 2 BA</span>-->
                    <!--<span><i class="bi bi-rulers"></i> 2,100 sq ft</span>-->
                  <!--</div>-->
                  <div class="sidebar-price-row">
                    <!--<div class="sidebar-price">$1,595,000</div>-->
                    <a href="" class="sidebar-btn">Voir plus <i class="bi bi-arrow-right"></i></a>
                  </div>
                </div>
              </div>

              <div class="sidebar-property-card" data-aos="fade-left" data-aos-delay="400">
                <div class="sidebar-property-image">
                  <img src="assets/img/realisations/forage1.jpg" alt="Family Home" class="img-fluid">
                  
                </div>
                <div class="sidebar-property-content">
                  <p>Projet de forages réalisé dans la ville de Kinshasa, 
                    de profondeur de 40 mètre dans la commune de Bandalungwa.</p>
                  <!--<div class="sidebar-location">-->
                    <!--<i class="bi bi-pin-map"></i>-->
                    <!--<span>Portland, OR 97201</span>-->
                  <!--</div>-->
                  <!--<div class="sidebar-specs">-->
                    <!--<span><i class="bi bi-house"></i> 4 BR</span>-->
                    <!--<span><i class="bi bi-droplet"></i> 3 BA</span>-->
                    <!--<span><i class="bi bi-rulers"></i> 3,100 sq ft</span>-->
                  <!--</div>-->
                  <!--<div class="sidebar-price-row">-->
                    <!--<div class="sidebar-price">$925,000</div>-->
                    <div class="sidebar-price-row">
                      <!--<div class="sidebar-price">$1,595,000</div>-->
                      <a href="" class="sidebar-btn">Voir plus <i class="bi bi-arrow-right"></i></a>
                    </div>
                </div>
                
              </div>

            </div>

          </div>

        </div>
      </div>

      </section><!-- /Featured Properties Section -->

      <footer id="footer" class="footer accent-background">
        <div class="container footer-top">
          <div class="row gy-4">
        <div class="col-lg-5 col-md-12 footer-about">
          <a href="/" class="logo d-flex align-items-center">
            <span class="sitename"><img src="assets/img/bigdream_logo-removebg-preview.png" alt=""></span>
          </a>
          <p></p>
          <div class="social-links d-flex mt-4">
            <a href=""><i class="bi bi-twitter-x"></i></a>
            <a href=""><i class="bi bi-facebook"></i></a>
            <a href=""><i class="bi bi-instagram"></i></a>
            <a href=""><i class="bi bi-linkedin"></i></a>
          </div>
        </div>

        <div class="col-lg-2 col-6 footer-links">
          <h4>Liens</h4>
          <ul>
            <li><a href="">Accueil</a></li>
            <li><a href="">A propos</a></li>
            <li><a href="">Services</a></li>
            <li><a href="">Nos réalisations</a></li>
            
          </ul>
        </div>

        

        <div class="col-lg-3 col-md-12 footer-contact text-center text-md-start">
          <h4>Contactez-nous</h4>
          <p>Libération 16A</p> 
          <p>Q/Kingu, C/Selembao</p>
          <p>RDC/Kinshasa</p>
          <p class="mt-4"><strong>Phone:</strong> <span>+(243)812051065</span></p>
          <p><strong>Email:</strong> <span>bigdreamConstruction@gmail.com</span></p>
        </div>

          </div>
        </div>

        <div class="container copyright text-center mt-4">
      <p>© <span>Copyright</span> <strong class="px-1 sitename">BigdreamConstruction</strong> <span>All Rights Reserved</span></p>
        <div class="credits">
        <!-- All the links in the footer should remain intact. -->
        <!-- You can delete the links only if you've purchased the pro version. -->
        <!-- Licensing information: https://bootstrapmade.com/license/ -->
        <!-- Purchase the pro version with working PHP/AJAX contact form: [buy-url] -->
       <!-- Designed by <a href="https://bootstrapmade.com/">BootstrapMade</a>-->
        </div>
        </div>

      </footer>
    </main>
  </div>
</template>
