<!-- src/lib/components/Services.svelte -->
<script>
  import { onMount } from 'svelte';
  import { seoStore } from '$lib/stores/seoStore.svelte.js';
  import ephotoImg from '$lib/assets/e-photo_site.jpg';
  import identiteImg from '$lib/assets/identite.jpg';
  import enfantImg from '$lib/assets/enfant.jpg';
  import visaImg from '$lib/assets/visa_site.jpg';
  import linkedinImg from '$lib/assets/linkedin.jpg';
  import domicile from '$lib/assets/domicile.jpg';

  const portfolioModules = import.meta.glob('$lib/assets/Capture_Photo_fabienMarceau/*.png', {
    eager: true,
    import: 'default'
  });

  /** @type {string[]} */
  const artisticPhotos = Object.entries(portfolioModules)
    .filter(([path]) => !path.includes('13.42.22'))
    .sort(([a], [b]) => a.localeCompare(b))
    .map(([, src]) => String(src));

  let currentSlide = $state(0);
  let isSliderPaused = $state(false);
  let isLightboxOpen = $state(false);

  function prevSlide() {
    currentSlide = (currentSlide - 1 + artisticPhotos.length) % artisticPhotos.length;
  }

  function nextSlide() {
    currentSlide = (currentSlide + 1) % artisticPhotos.length;
  }

  function openLightbox() {
    isLightboxOpen = true;
  }

  function closeLightbox() {
    isLightboxOpen = false;
  }

  /** @param {KeyboardEvent} event */
  function handleKeydown(event) {
    if (!isLightboxOpen) return;
    if (event.key === 'Escape') closeLightbox();
    else if (event.key === 'ArrowLeft') prevSlide();
    else if (event.key === 'ArrowRight') nextSlide();
  }

  onMount(() => {
    if (artisticPhotos.length <= 1) return;
    const timer = setInterval(() => {
      if (!isSliderPaused && !isLightboxOpen) {
        nextSlide();
      }
    }, 4000);
    return () => clearInterval(timer);
  });
</script>

<svelte:window onkeydown={handleKeydown} />

<section class="services-section" id="services">
  <div class="container">
    <div class="section-header">
      <h2>Tarifs & Prestations du Studio</h2>
      <p>Des photos d'identité officielles de haute qualité imprimées sur papier thermique professionnel, ou délivrées au format numérique ANTS.</p>
    </div>

    <div class="services-grid">
      <!-- Card 1 -->
      <div class="service-card {seoStore.intention?.slug === 'photo-identite-ants' || seoStore.intention?.slug === 'photo-permis-de-conduire' ? 'active-seo' : ''}">
        <div class="card-image-wrapper">
          <img src={ephotoImg} alt="Planche ANTS" class="card-image" />
        </div>
        <div class="card-body-content">
          <div>
            <div class="card-head">
              <div class="service-icon"><i class="fa-solid fa-signature"></i></div>
              <div class="price-tag">
                <span class="price">16 €</span>
                <span class="terms">Prêt en 5 min</span>
              </div>
            </div>
            <h3>e-Photo ANTS</h3>
            <p class="subtitle">Permis & Titre de séjour</p>
            <p class="description">Prise de vue + planche de 4 photos papier + transmission numérique signature ANTS.</p>
          </div>
          <div class="card-footer">
            <a href="tel:0672901614" class="btn-card-rdv">
              <i class="fa-solid fa-calendar-check"></i> Prendre RDV
            </a>
          </div>
        </div>
      </div>

      <!-- Card 2 -->
      <div class="service-card {seoStore.intention?.slug === 'photo-passeport' || seoStore.intention?.slug === 'photo-carte-identite' ? 'active-seo' : ''}">
        <div class="card-image-wrapper">
          <img src={identiteImg} alt="Identité Officielle" class="card-image" />
        </div>
        <div class="card-body-content">
          <div>
            <div class="card-head">
              <div class="service-icon"><i class="fa-solid fa-passport"></i></div>
              <div class="price-tag">
                <span class="price">15 €</span>
                <span class="terms">Prêt en 5 min</span>
              </div>
            </div>
            <h3>Identité Officielle</h3>
            <p class="subtitle">Passeport, CNI, Carte Vitale</p>
            <p class="description">Prise de vue + planche de 6 photos papier officielles conformes aux critères mairie (Norme OACI).</p>
          </div>
          <div class="card-footer">
            <a href="tel:0672901614" class="btn-card-rdv">
              <i class="fa-solid fa-calendar-check"></i> Prendre RDV
            </a>
          </div>
        </div>
      </div>

      <!-- Card 3 -->
      <div class="service-card {seoStore.intention?.slug === 'photo-identite-bebe-enfant' ? 'active-seo' : ''}">
        <div class="card-image-wrapper">
          <img src={enfantImg} alt="Spécial Bébé & Enfant" class="card-image" />
        </div>
        <div class="card-body-content">
          <div>
            <div class="card-head">
              <div class="service-icon"><i class="fa-solid fa-baby-carriage"></i></div>
              <div class="price-tag">
                <span class="price">19 €</span>
                <span class="terms">Séance 30 min</span>
              </div>
            </div>
            <h3>Spécial Bébé & Enfant</h3>
            <p class="subtitle">Moins de 5 ans</p>
            <p class="description">Créneau dédié de 30 min. Prise de vue calme et patiente pour garantir la conformité.</p>
          </div>
          <div class="card-footer">
            <a href="tel:0672901614" class="btn-card-rdv">
              <i class="fa-solid fa-calendar-check"></i> Prendre RDV
            </a>
          </div>
        </div>
      </div>

      <!-- Card 4 -->
      <div class="service-card {seoStore.intention?.slug === 'photo-visa' ? 'active-seo' : ''}">
        <div class="card-image-wrapper">
          <img src={visaImg} alt="Visas Officiels" class="card-image" />
        </div>
        <div class="card-body-content">
          <div>
            <div class="card-head">
              <div class="service-icon"><i class="fa-solid fa-plane-departure"></i></div>
              <div class="price-tag">
                <span class="price">17 €</span>
                <span class="terms">Tous pays</span>
              </div>
            </div>
            <h3>Visas Officiels</h3>
            <p class="subtitle">USA, Inde, Chine, Canada...</p>
            <p class="description">Prise de vue et découpe spécifique aux normes des consulats étrangers.</p>
          </div>
          <div class="card-footer">
            <a href="tel:0672901614" class="btn-card-rdv">
              <i class="fa-solid fa-calendar-check"></i> Prendre RDV
            </a>
          </div>
        </div>
      </div>

      <!-- Card 5 -->
      <div class="service-card">
        <div class="card-image-wrapper">
          <img src={linkedinImg} alt="Portrait Pro & CV" class="card-image" style="height: 300px" />
        </div>
        <div class="card-body-content">
          <div>
            <div class="card-head">
              <div class="service-icon"><i class="fa-solid fa-user-tie"></i></div>
              <div class="price-tag">
                <span class="price">89 €</span>
                <span class="terms">1 fichier HD</span>
              </div>
            </div>
            <h3>Portrait Pro & CV</h3>
            <p class="subtitle">Profil LinkedIn & CV</p>
            <p class="description">Valorisez votre image de marque. Séance de prise de vue en studio avec retouche de qualité.</p>
          </div>
          <div class="card-footer">
            <a href="tel:0672901614" class="btn-card-rdv">
              <i class="fa-solid fa-calendar-check"></i> Prendre RDV
            </a>
          </div>
        </div>
      </div>

      <!-- Card 6 -->
       <div class="service-card">
        <div class="card-image-wrapper">
          <img src={domicile} alt="Studio à domicile" class="card-image" />
        </div>
        <div class="card-body-content">
          <div>
            <div class="card-head">
              <div class="service-icon"><i class="fa-solid fa-house"></i></div>
              <div class="price-tag">
                <span class="price">49 €</span>
                <span class="terms">Idéal PMR</span>
              </div>
            </div>
            <h3>Studio à domicile</h3>
            <p class="subtitle">Toute photo d'identité</p>
            <p class="description">Vous ne pouvez vous déplacer, optez pour le service à domicile. Déplacement + photo d'identité + impression sur place et remise des photos en main propre immédiatement</p>
          </div>
          <div class="card-footer">
            <a href="tel:0672901614" class="btn-card-rdv">
              <i class="fa-solid fa-calendar-check"></i> Prendre RDV
            </a>
          </div>
        </div>
      </div>

      <!-- Card 7: Artistique (Slider) -->
      <div class="service-card">
        <div
          class="card-image-wrapper slider-wrapper"
          role="region"
          aria-label="Galerie photo artistique"
          onmouseenter={() => (isSliderPaused = true)}
          onmouseleave={() => (isSliderPaused = false)}
        >
          {#if artisticPhotos.length > 0}
            <button
              type="button"
              class="slider-zoom-trigger"
              onclick={openLightbox}
              aria-label="Agrandir la photo {currentSlide + 1}"
            >
              <img
                src={artisticPhotos[currentSlide]}
                alt="Portfolio artistique Fabien Marceau — photo {currentSlide + 1}"
                class="card-image slider-image"
              />
            </button>
            {#if artisticPhotos.length > 1}
              <button type="button" class="slider-btn prev" onclick={prevSlide} aria-label="Photo précédente">
                <i class="fa-solid fa-chevron-left"></i>
              </button>
              <button type="button" class="slider-btn next" onclick={nextSlide} aria-label="Photo suivante">
                <i class="fa-solid fa-chevron-right"></i>
              </button>
              <div class="slider-dots">
                {#each artisticPhotos as _, i}
                  <button
                    type="button"
                    class="slider-dot {i === currentSlide ? 'active' : ''}"
                    onclick={() => (currentSlide = i)}
                    aria-label="Voir photo {i + 1}"
                  ></button>
                {/each}
              </div>
            {/if}
          {/if}
        </div>
        <div class="card-body-content">
          <div>
            <div class="card-head">
              <div class="service-icon"><i class="fa-solid fa-wand-magic-sparkles"></i></div>
              <div class="price-tag">
                <span class="price-prefix">À partir de</span>
                <span class="price">249 €</span>
                <span class="terms">Sur mesure</span>
              </div>
            </div>
            <h3>Artistique</h3>
            <p class="subtitle">Portrait, Portfolio, Artistique, Publicité ...</p>
            <p class="description">Séance photo artistique sur mesure au studio : portrait créatif, mise en lumière soignée et retouche d'art.</p>
          </div>
          <div class="card-footer">
            <a href="tel:0672901614" class="btn-card-rdv">
              <i class="fa-solid fa-calendar-check"></i> Prendre RDV
            </a>
          </div>
        </div>
      </div>
    </div>

    
    

    <!-- Options & Conseils -->
    <div class="pricing-tips">
      <div class="tip-card">
        <i class="fa-solid fa-layer-group"></i>
        <div>
          <h4>Planche papier supplémentaire</h4>
          <p>Besoin de plus d'exemplaires ? Profitez d'une planche papier additionnelle pour seulement <strong>+6 €</strong> lors de votre séance.</p>
        </div>
      </div>
      <div class="tip-card">
        <i class="fa-solid fa-credit-card"></i>
        <div>
          <h4>Moyens de paiement acceptés</h4>
          <p>Nous acceptons les règlements en <strong>Espèces, Chèque, Virement bancaire et Wero</strong> (pas de carte bancaire).</p>
        </div>
      </div>
    </div>
  </div>
</section>

{#if isLightboxOpen && artisticPhotos.length > 0}
  <div
    class="lightbox-backdrop"
    role="dialog"
    aria-modal="true"
    aria-label="Aperçu agrandi du portfolio artistique"
    tabindex="-1"
  >
    <button
      type="button"
      class="lightbox-overlay-close"
      onclick={closeLightbox}
      aria-label="Fermer l'aperçu"
    ></button>

    <button
      type="button"
      class="lightbox-close"
      onclick={closeLightbox}
      aria-label="Fermer l'aperçu"
    >
      <i class="fa-solid fa-xmark"></i>
    </button>

    {#if artisticPhotos.length > 1}
      <button
        type="button"
        class="lightbox-nav prev"
        onclick={prevSlide}
        aria-label="Photo précédente"
      >
        <i class="fa-solid fa-chevron-left"></i>
      </button>
    {/if}

    <div class="lightbox-content">
      <img
        src={artisticPhotos[currentSlide]}
        alt="Portfolio artistique Fabien Marceau — photo {currentSlide + 1}"
        class="lightbox-img"
      />
      <span class="lightbox-counter">{currentSlide + 1} / {artisticPhotos.length}</span>
    </div>

    {#if artisticPhotos.length > 1}
      <button
        type="button"
        class="lightbox-nav next"
        onclick={nextSlide}
        aria-label="Photo suivante"
      >
        <i class="fa-solid fa-chevron-right"></i>
      </button>
    {/if}
  </div>
{/if}

<style>
  .services-section {
    padding: 100px 0;
    background-color: var(--bg-main);
  }

  .section-header {
    text-align: center;
    max-width: 600px;
    margin: 0 auto 60px auto;
  }

  .section-header h2 {
    font-size: 2.2rem;
    margin-bottom: 16px;
  }

  .section-header p {
    color: var(--text-light);
  }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 30px;
    margin-bottom: 50px;
  }

  .service-card {
    background-color: white;
    border-radius: 20px;
    box-shadow: 0px 0px 16px 0px rgba(0, 0, 0, 0.3);
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    min-height: 520px;
    transition: var(--transition-smooth);
    border: 1px solid grey;
    overflow: hidden;
  }

  .card-image-wrapper {
    width: 100%;
    max-height: 320px;
padding: 10px;
    overflow: hidden;
    position: relative;
    border-bottom: 1px solid var(--border-color);
  }

  .card-image {
    width: 100%;
    height: 100%;
    object-fit: contain;
    object-position: center 20%;
    transition: var(--transition-smooth);
  }

  .service-card:hover .card-image {
    transform: scale(1.05);
  }

  .card-body-content {
    padding: 30px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    flex-grow: 1;
  }

  .service-card:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-hover);
    border-color: var(--accent-color);
  }

  .active-seo {
    border: 2px solid var(--accent-color);
    background: linear-gradient(135deg, white 0%, rgba(197, 168, 128, 0.05) 100%);
  }

  .card-head {
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 16px;
    margin-bottom: 22px;
  }

  .service-icon {
    width: 56px;
    height: 56px;
    background-color: rgba(15, 23, 42, 0.03);
    color: var(--primary-color);
    border-radius: 16px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.5rem;
    transition: var(--transition-smooth);
  }

  .service-card:hover .service-icon {
    background-color: var(--primary-color);
    color: var(--accent-color);
  }

  .service-card h3 {
    font-size: 1.3rem;
    margin-bottom: 6px;
  }

  .subtitle {
    font-size: 0.85rem;
    font-weight: 600;
    color: var(--accent-color);
    text-transform: uppercase;
    letter-spacing: 0.05em;
    margin-bottom: 16px;
  }

  .service-card .description {
    font-size: 0.9rem;
    color: var(--text-light);
    margin-bottom: 30px;
    flex-grow: 1;
  }

  .card-footer {
    display: flex;
    flex-direction: column;
    gap: 14px;
    margin-top: 10px;
  }

  .price-tag {
    display: flex;
    flex-direction: column;
    align-items: flex-end;
    line-height: 1.1;
    text-align: right;
    flex-shrink: 0;
  }

  .price-tag .price {
    font-size: 1.7rem;
    white-space: nowrap;
  }

  .price-tag .terms {
    margin-top: 4px;
    font-size: 0.72rem;
  }

  .btn-card-rdv {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
    width: 100%;
    padding: 12px 18px;
    background-color: var(--primary-color);
    color: #ffffff;
    font-size: 0.95rem;
    font-weight: 600;
    border-radius: 12px;
    text-decoration: none;
    transition: var(--transition-smooth);
    box-shadow: 0 4px 12px rgba(15, 23, 42, 0.1);
  }

  .btn-card-rdv:hover {
    background-color: var(--accent-color);
    color: #ffffff;
    transform: translateY(-2px);
    box-shadow: 0 6px 18px rgba(197, 168, 128, 0.35);
  }

  .btn-card-rdv i {
    font-size: 0.85rem;
  }

  .price {
    font-family: var(--font-heading);
    font-size: 1.8rem;
    font-weight: 800;
    color: var(--primary-color);
  }

  .price-prefix {
    font-size: 0.72rem;
    font-weight: 600;
    color: var(--text-light);
    text-transform: uppercase;
    letter-spacing: 0.04em;
    margin-bottom: 2px;
  }

  .slider-wrapper {
    height: 320px;
    padding: 0;
    background-color: #0f172a;
  }

  .slider-zoom-trigger {
    display: block;
    width: 100%;
    height: 100%;
    padding: 0;
    border: none;
    background: transparent;
    cursor: zoom-in;
  }

  .slider-image {
    object-fit: cover;
    object-position: center;
  }

  .lightbox-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(15, 23, 42, 0.92);
    backdrop-filter: blur(4px);
    display: flex;
    align-items: center;
    justify-content: center;
    z-index: 9999;
    padding: 24px;
  }

  .lightbox-overlay-close {
    position: fixed;
    inset: 0;
    border: none;
    background: transparent;
    cursor: default;
    z-index: 0;
  }

  .lightbox-content {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 12px;
    max-width: 90vw;
    max-height: 90vh;
  }

  .lightbox-img {
    max-width: 90vw;
    max-height: 82vh;
    object-fit: contain;
    border-radius: 12px;
    box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5);
  }

  .lightbox-counter {
    color: rgba(255, 255, 255, 0.8);
    font-size: 0.9rem;
    font-weight: 500;
  }

  .lightbox-close,
  .lightbox-nav {
    position: fixed;
    z-index: 2;
    border: none;
    background: rgba(255, 255, 255, 0.14);
    color: #ffffff;
    width: 44px;
    height: 44px;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 1.2rem;
    cursor: pointer;
    transition: var(--transition-smooth);
  }

  .lightbox-close:hover,
  .lightbox-nav:hover {
    background: var(--accent-color);
  }

  .lightbox-close {
    top: 20px;
    right: 20px;
  }

  .lightbox-nav {
    top: 50%;
    transform: translateY(-50%);
  }

  .lightbox-nav.prev {
    left: 20px;
  }

  .lightbox-nav.next {
    right: 20px;
  }

  .slider-btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    width: 32px;
    height: 32px;
    border-radius: 50%;
    border: none;
    background-color: rgba(15, 23, 42, 0.65);
    color: #ffffff;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
    transition: var(--transition-smooth);
    z-index: 2;
  }

  .slider-btn:hover {
    background-color: var(--accent-color);
  }

  .slider-btn.prev {
    left: 10px;
  }

  .slider-btn.next {
    right: 10px;
  }

  .slider-dots {
    position: absolute;
    bottom: 10px;
    left: 50%;
    transform: translateX(-50%);
    display: flex;
    gap: 6px;
    z-index: 2;
    background: rgba(15, 23, 42, 0.45);
    padding: 5px 8px;
    border-radius: 999px;
  }

  .slider-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    border: none;
    padding: 0;
    background-color: rgba(255, 255, 255, 0.5);
    cursor: pointer;
    transition: var(--transition-smooth);
  }

  .slider-dot.active {
    background-color: #ffffff;
    transform: scale(1.2);
  }

  .terms {
    font-size: 0.8rem;
    color: var(--text-light);
    font-weight: 500;
    white-space: nowrap;
  }

  .pricing-tips {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    background-color: white;
    padding: 30px;
    border-radius: 20px;
    box-shadow: var(--shadow-premium);
    border: 1px solid var(--border-color);
  }

  .tip-card {
    display: flex;
    gap: 20px;
    align-items: flex-start;
  }

  .tip-card i {
    font-size: 1.8rem;
    color: var(--accent-color);
    margin-top: 4px;
  }

  .tip-card h4 {
    font-size: 1.05rem;
    margin-bottom: 6px;
    color: var(--primary-color);
  }

  .tip-card p {
    font-size: 0.9rem;
    color: var(--text-light);
    margin: 0;
  }

  @media (max-width: 768px) {
    /* Mobile : on remonte les prix au-dessus de la ligne de flottaison
       (espacements de section, titre et hauteur d'image réduits) */
    .services-section {
      padding: 40px 0 60px;
    }
    .section-header {
      margin-bottom: 24px;
    }
    .section-header h2 {
      font-size: 1.65rem;
      margin-bottom: 10px;
    }
    .section-header p {
      font-size: 0.95rem;
    }
    .card-body-content {
      padding: 22px 24px;
    }
    .card-image-wrapper {
      max-height: 180px;
    }
    .slider-wrapper {
      height: 180px;
    }
    .pricing-tips {
      grid-template-columns: 1fr;
      gap: 20px;
    }
    .service-card{
      max-width: 320px;
      margin: 0 auto;
      box-shadow: 0px 0px 16px 0px rgba(0, 0, 0, 0.3);
      
    }
  }
</style>
