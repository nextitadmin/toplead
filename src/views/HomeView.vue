<template>
  <div class="training-view font-['DM_Sans'] text-[#0d2b4e] bg-white overflow-x-hidden scroll-smooth w-full h-full">
<!-- TOP BAR -->
  <!-- <div class="top-bar">
    <div class="container">
      <div class="top-bar-inner">
        <a href="mailto:info@toplead.com.ng">
          <svg width="14" height="14" fill="currentColor" viewBox="0 0 24 24"><path d="M20 4H4c-1.1 0-2 .9-2 2v12c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z"/></svg>
          info@toplead.com.ng
        </a>
        <a href="tel:+2348187585207">
          <svg width="14" height="14" fill="currentColor" viewBox="0 0 24 24"><path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/></svg>
          +234 (0) 818 758 5207
        </a>
        <a href="tel:+23409291558">+234 (0) 9 291 5588</a>
      </div>
    </div>
  </div> -->

  <!-- NAVBAR -->
  <!-- <nav class="navbar" :class="{ scrolled: navScrolled }">
    <div class="nav-inner">
      <a class="nav-logo" href="#">
        <div>
          <div class="nav-logo-word">
            <span>Top</span><span>lead</span>
          </div>
          <div class="nav-logo-sub">Consulting Limited</div>
        </div>
      </a>
      <ul class="nav-links">
        <li v-for="link in navLinks" :key="link.label">
          <a class="nav-link" :class="{ active: activeSection === link.section, 'nav-cta': link.cta }"
             @click="scrollTo(link.section)">{{ link.label }}</a>
        </li>
      </ul>
    </div>
  </nav> -->

  <!-- HERO -->
  <section class="hero" id="home">
    <div class="hero-bg"></div>
    <div class="hero-overlay"></div>
    <div class="hero-content">
      <div class="hero-tag">Meet TopLead Consulting</div>
      <h1 class="hero-heading">
        Elevate business operations with <em>TopLead</em> Consulting
      </h1>
      <p class="hero-sub">We know how to achieve the highest standards most productively</p>
      <div class="hero-actions">
        <a class="btn-primary" @click="scrollTo('about')">Learn more <span class="arrow">→</span></a>
        <a class="btn-ghost" @click="scrollTo('services')">All services <span class="arrow">→</span></a>
      </div>
    </div>
    <div class="hero-badges">
      <div class="hero-badge">✦ Innovative</div>
      <div class="hero-badge">✦ Human-focused</div>
      <div class="hero-badge">✦ Experts</div>
    </div>
    <div class="hero-scroll">
      <div class="scroll-line"></div>
      scroll
    </div>
  </section>

  <!-- ABOUT -->
  <section class="about" id="about">
    <div class="container">
      <div class="about-grid">

        <!-- IMAGE SIDE -->
        <div class="about-visual fade-up">

          <div class="image-frame">
            <img
              class="about-img"
              src="https://images.unsplash.com/photo-1600880292203-757bb62b4baf?w=1000&auto=format&fit=crop"
              alt="Business meeting handshake"
            />

            <!-- gradient overlays -->
            <div class="img-glow"></div>
            <div class="img-noise"></div>

            <!-- floating rectangular accents -->
            <div class="rect rect-1"></div>
            <div class="rect rect-2"></div>

            <!-- badges -->
            <div class="badge b1">✦ Innovative Systems</div>
            <div class="badge b2">✦ Expert Team</div>
            <div class="badge b3">✦ Human-Centered</div>
          </div>

        </div>

        <!-- TEXT SIDE -->
        <div class="about-content fade-up fade-up-d2">

          <div class="section-tag">About us</div>

          <h2 class="section-heading">
            Built on the belief that real change is possible
          </h2>

          <div class="underline"></div>

          <p class="lead">
            …and that tomorrow doesn’t have to look like today.
          </p>

          <p>
            Solving social problems requires leaders from foundations, businesses,
            nonprofits, and governments to reimagine the systems and relationships
            that shape our world.
          </p>

          <p>
            TOPLEAD Consulting is a wholly Nigerian owned company established in 2011
            to provide IT Consultancy and Human Development services across multiple sectors,
            including oil and gas.
          </p>

          <a class="btn-primary" href="#">
            Read more <span>→</span>
          </a>

        </div>

      </div>
    </div>
  </section>

  <!-- SERVICES -->
  <section class="services" id="services">
    <div class="container">
      <div class="services-header fade-up">
        <div class="section-tag">What we offer</div>
        <h2 class="section-heading">Our services</h2>
        <div class="underline-bar"></div>
      </div>
      <div class="services-grid">
        <div class="service-card fade-up" :class="'fade-up-d' + ((i % 3) + 1)"
             v-for="(s, i) in services" :key="s.title">
          <div class="service-icon">

  <!-- CHART -->
  <svg
    v-if="s.icon === 'chart'"
    class="icon-svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
  >
    <path d="M4 19h16"/>
    <path d="M7 16V8"/>
    <path d="M12 16V5"/>
    <path d="M17 16v-3"/>
  </svg>

  <!-- REFRESH -->
  <svg
    v-else-if="s.icon === 'refresh'"
    class="icon-svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
  >
    <path d="M21 12a9 9 0 1 1-2.64-6.36"/>
    <path d="M21 3v6h-6"/>
  </svg>

  <!-- TRENDING -->
  <svg
    v-else-if="s.icon === 'trending'"
    class="icon-svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
  >
    <path d="M3 17l6-6 4 4 7-7"/>
    <path d="M14 8h6v6"/>
  </svg>

  <!-- SEARCH -->
  <svg
    v-else-if="s.icon === 'search'"
    class="icon-svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
  >
    <circle cx="11" cy="11" r="7"/>
    <path d="M21 21l-4.3-4.3"/>
  </svg>

  <!-- GRID -->
  <svg
    v-else-if="s.icon === 'grid'"
    class="icon-svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
  >
    <rect x="3" y="3" width="7" height="7"/>
    <rect x="14" y="3" width="7" height="7"/>
    <rect x="14" y="14" width="7" height="7"/>
    <rect x="3" y="14" width="7" height="7"/>
  </svg>

  <!-- TARGET -->
  <svg
    v-else-if="s.icon === 'target'"
    class="icon-svg"
    viewBox="0 0 24 24"
    fill="none"
    stroke="currentColor"
    stroke-width="2"
  >
    <circle cx="12" cy="12" r="8"/>
    <circle cx="12" cy="12" r="4"/>
    <circle cx="12" cy="12" r="1"/>
  </svg>

</div>
          <div class="service-title">{{ s.title }}</div>
          <div class="service-desc">{{ s.desc }}</div>
          <a class="service-link" href="#">Learn more <span class="arrow">→</span></a>
        </div>
      </div>
    </div>
  </section>

  <!-- COMPLETED CASES -->
  <section class="cases" id="cases">
    <div class="container">
      <div class="fade-up">
        <div class="section-tag">Portfolio</div>
        <h2 class="section-heading">Completed Cases</h2>
        <div class="underline-bar"></div>
      </div>
      <div class="cases-grid">
        <div class="fade-up fade-up-d1">
          <div class="case-tag">Business Services</div>
          <div class="case-title">Increased sales productivity frees selling time and saves millions</div>
          <div class="case-desc">If you are an excellent company with a bad image or appearance then you may have loyal clients but new clients will be hard to get.</div>
          <a class="btn-primary" href="#">Read more <span class="arrow">→</span></a>
        </div>
        <div class="case-images fade-up fade-up-d2">
          <img class="case-img-main" src="https://images.unsplash.com/photo-1486406146926-c627a92ad1ab?w=800&auto=format&fit=crop" alt="Corporate building" style="grid-column:2;grid-row:1 / span 1" />
          <img class="case-img-sm" src="https://images.unsplash.com/photo-1529119368496-2dfda6ec2804?w=600&auto=format&fit=crop" alt="Chess strategy" style="grid-column:1;grid-row:2" />
          <img class="case-img-sm" src="https://images.unsplash.com/photo-1600880292203-757bb62b4baf?w=600&auto=format&fit=crop" alt="Handshake meeting" style="grid-column:2;grid-row:2" />
        </div>
      </div>
    </div>
  </section>

  <!-- STATS -->
  <section class="stats" id="stats">
    <div class="stats-overlay"></div>
    <div class="container stats-inner">
      <div style="display:grid;grid-template-columns:1fr 3fr;gap:3rem;align-items:center;" class="fade-up">
        <div>
          <h2 class="stats-headline">More than 25 years of experience</h2>
          <div class="underline-bar" style="background:var(--orange);"></div>
          <p class="stats-sub">3000+ our clients are insured around the World</p>
        </div>
        <div class="stats-layout">
          <template v-for="(st, i) in stats" :key="st.label">
            <div class="stat-item">
              <div class="stat-num">
                <span>{{ st.displayed }}</span>
                <span class="stat-plus" v-if="st.plus">+</span>
              </div>
              <div class="stat-label">{{ st.label }}</div>
            </div>
            <div class="stats-divider" v-if="i < stats.length - 1"></div>
          </template>
        </div>
      </div>
    </div>
  </section>

  <!-- TESTIMONIALS -->
  <section class="testimonials" id="testimonials">
    <div class="container">
      <div class="fade-up">
        <div class="section-tag">What clients say</div>
        <h2 class="section-heading">Testimonials</h2>
        <div class="underline-bar"></div>
      </div>
      <div class="testi-track-wrap">
        <div class="testi-track" :style="{ transform: 'translateX(-' + (testiActive * (100 / testiPerPage)) + '%)' }">
          <div class="testi-card" v-for="t in testimonials" :key="t.name">
            <div class="testi-quote">"</div>
            <div class="testi-text">{{ t.text }}</div>
            <div class="testi-author">
              <img class="testi-avatar" :src="t.avatar" :alt="t.name" />
              <div>
                <div class="testi-name">{{ t.name }}</div>
                <div class="testi-company">{{ t.company }}</div>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="testi-controls">
        <button class="testi-btn" @click="prevTesti">&#8592;</button>
        <button class="testi-dot" :class="{ active: testiActive === i }"
                v-for="(_, i) in testiDots" :key="i" @click="testiActive = i"></button>
        <button class="testi-btn" @click="nextTesti">&#8594;</button>
      </div>
    </div>
  </section>

  <!-- LATEST NEWS -->
  <!-- CINEMATIC NEWS SHOWCASE -->
  <section class="news-showcase" id="news">

    <!-- ambient background -->
    <div class="news-bg-glow"></div>
    <div class="news-grid-lines"></div>

    <div class="container">

      <div class="news-header fade-up">
        <div class="section-tag">Insights</div>
        <h2 class="section-heading news-heading">
          Latest news & insights
        </h2>
      </div>

      <!-- STAGE -->
      <div class="news-stage">

         <transition name="cinematic-news" mode="out-in">
          <div
            class="news-feature"
            :key="activeNews"
          >

            <!-- LEFT CONTENT -->
            <div class="news-content">

              <div class="news-meta-wrap">
                <div class="news-category">
                  {{ article.category }}
                </div>

                <div class="news-index">
                  0{{ activeNews + 1 }}
                </div>
              </div>

              <h3 class="feature-title">
                {{ article.title }}
              </h3>

              <div class="feature-line"></div>

              <p class="feature-text">
                {{ article.excerpt }}
              </p>

              <a href="#" class="feature-btn">
                Read article
                <span>→</span>
              </a>

            </div>

            <!-- RIGHT VISUAL -->
            <div class="news-visual">

              <div class="visual-frame">

                <img
                  class="feature-image"
                  :src="article.image"
                  :alt="article.title"
                />

                <div class="visual-overlay"></div>

                <div class="floating-panel fp-1"></div>
                <div class="floating-panel fp-2"></div>

                <div class="orb orb-1"></div>
                <div class="orb orb-2"></div>

              </div>

            </div>

          </div>
        </transition>

      </div>

      <!-- indicators -->
      <div class="news-progress-wrap">

        <button
          v-for="(_, i) in newsArticles"
          :key="i"
          class="news-progress"
          :class="{ active: activeNews === i }"
          @click="setNews(i)"
        ></button>

      </div>

    </div>

  </section>

  <!-- CONTACT CTA -->
  <section class="contact-cta" id="contact">
    <div class="contact-cta-overlay"></div>
    <div class="container contact-inner">
      <div class="contact-grid">
        <div class="fade-up">
          <div class="section-tag" style="color:var(--gold)">Get in touch</div>
          <h2 class="section-heading" style="color:var(--white)">Contacts</h2>
          <div class="underline-bar"></div>
          <div class="contact-info-item">
            <div class="contact-icon">📍</div>
            <div>
              <div class="contact-label">Address</div>
              <div class="contact-val">5010 Avenue of the Moon, New York, NY 10018 US</div>
            </div>
          </div>
          <div class="contact-info-item">
            <div class="contact-icon">📞</div>
            <div>
              <div class="contact-label">Phone</div>
              <div class="contact-val">+234 (0) 818 758 5207<br>+234 (0) 9 291 5588</div>
            </div>
          </div>
          <div class="contact-info-item">
            <div class="contact-icon">✉️</div>
            <div>
              <div class="contact-label">Email</div>
              <div class="contact-val">info@toplead.com.ng</div>
            </div>
          </div>
        </div>
        <div class="fade-up fade-up-d2">
          <h3 class="contact-form-title">Request a <span>call back</span></h3>
          <div class="form-row">
            <input class="form-input" type="text" placeholder="Enter first name" v-model="form.name" />
            <select class="form-select" v-model="form.service">
              <option value="">Select Service</option>
              <option>Business Services</option>
              <option>Financial Services</option>
              <option>Energy &amp; Environment</option>
              <option>IT Consultancy</option>
              <option>Human Development</option>
            </select>
          </div>
          <div style="margin-bottom:1rem">
            <input class="form-input" type="tel" placeholder="Phone" v-model="form.phone" />
          </div>
          <button class="btn-primary" @click="submitForm" style="width:100%;justify-content:center">
            {{ formSent ? 'Request Sent ✓' : 'Submit' }} <span class="arrow" v-if="!formSent">→</span>
          </button>
        </div>
      </div>
    </div>
  </section>

  <!-- WHATSAPP FAB -->
  <a class="whatsapp-fab" href="https://wa.me/2348187585207" target="_blank" title="WhatsApp">
    <svg viewBox="0 0 24 24" fill="white" xmlns="http://www.w3.org/2000/svg">
      <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/>
    </svg>
  </a>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue';

const activeNews = ref(0);

const nextNews = () => {
  activeNews.value =
    (activeNews.value + 1) % newsArticles.length;
};

const setNews = (i) => {
  activeNews.value = i;
};

let newsInterval;

const navScrolled = ref(false);
    const activeSection = ref('home');
    const testiActive = ref(0);
    const formSent = ref(false);
    const form = ref({ name: '', service: '', phone: '' });

    // const navLinks = [
    //   { label: 'Home', section: 'home' },
    //   { label: 'About Us', section: 'about' },
    //   { label: 'Services', section: 'services' },
    //   { label: 'Training', section: 'training' },
    //   { label: 'Events', section: 'events' },
    //   { label: 'Contact Us', section: 'contact', cta: true },
    // ];

    const services = [
  {
    icon: 'chart',
    title: 'Business Unit Strategy',
    desc: 'The effort vastly improved the company\'s planning and execution functions, they knew that in order to succeed in this era of technology their accounting systems needed.'
  },
  {
    icon: 'refresh',
    title: 'Turnaround Consulting',
    desc: 'Companies dislike the term \'turnaround consulting\' because it represents failure. The truth is that turnaround consulting represents success.'
  },
  {
    icon: 'trending',
    title: 'Bonds & Commodities',
    desc: 'Bonds and commodities are much more stable than stocks and trades. We allow our clients to invest in the right bonds & commodities.'
  },
  {
    icon: 'search',
    title: 'Audit & Assurance',
    desc: 'Audit and assurance is all about meticulous data analysis. Everything needs to be checked, double checked, and triple checked.'
  },
  {
    icon: 'grid',
    title: 'Trades & Stocks',
    desc: 'This allows us to specialize in all dimensions of trades and stocks, because we have a specialist within the team for every scenario.'
  },
  {
    icon: 'target',
    title: 'Strategic Planning',
    desc: 'We work with our clients and do a deep analysis of their business. We help prepare possible outcomes to different decisions.'
  },
];
    const stats = ref([
      { label: 'projects completed', target: 253, displayed: 0, plus: false },
      { label: 'consultants', target: 16, displayed: 0, plus: false },
      { label: 'awards winning', target: 11, displayed: 0, plus: false },
      { label: 'satisfied customers', target: 372, displayed: 0, plus: false },
    ]);

    const testimonials = [
      { name: 'Amanda Seyfried', company: 'Microsoft Inc', avatar: 'https://randomuser.me/api/portraits/men/32.jpg', text: 'TopLead really helped us achieve our financial goals. The slick presentation along with fantastic readability ensures that our financial standing is stable.' },
      { name: 'Debbie Kübel-Sorger', company: 'Google', avatar: 'https://randomuser.me/api/portraits/women/44.jpg', text: 'The demands for financial institutions have changed a bit. Obfuscation is no longer accepted, which is why this consulting approach is so perfect for our needs.' },
      { name: 'Michael Chen', company: 'Shell Nigeria', avatar: 'https://randomuser.me/api/portraits/men/55.jpg', text: 'Outstanding strategic planning guidance. TopLead helped us navigate complex market conditions and identify opportunities we had previously overlooked.' },
      { name: 'Fatima Adesanya', company: 'First Bank PLC', avatar: 'https://randomuser.me/api/portraits/women/62.jpg', text: 'Their audit & assurance team is top-notch. Meticulous, professional, and thorough — exactly what a major financial institution requires.' },
    ];

    const testiPerPage = 2;
    const testiDots = computed(() => Array(Math.ceil(testimonials.length / testiPerPage)));

    const newsArticles = [
      { title: 'Narrow Your Focus to Prevent Overanalysis', category: 'Franchising', image: 'https://images.unsplash.com/photo-1521737711867-e3b97375f902?w=600&auto=format&fit=crop', excerpt: 'What is this highly valuable asset? Its own people. Says Morgan Fraud, the author of The Thinking Corporation, "Given that we are all capable of contributing new ideas, the question becomes how do you successfully generate, capture, process and implement ideas?"' },
      { title: 'Three Social Media Hacks for the Busy Entrepreneur', category: 'Innovation', image: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=600&auto=format&fit=crop', excerpt: 'The teams focused their efforts on a few of the highest-value S&OP levers in order to review the current planning process, identify gaps in the planning infrastructure and analytically understand demand and supply variability.' },
      { title: 'Stick with Your Concept but Do Your Homework', category: 'Economics', image: 'https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?w=600&auto=format&fit=crop', excerpt: 'With hundreds of medications in the market, Pharm Ltd. needed a proper method to predict and manage their inventory. Using a mean absolute percentage analysis (MAPE), the teams defined appropriate levels for raw materials and finished products by mapping.' },
    ];

    const article = computed(() => newsArticles[activeNews.value]);

    // Scroll behaviour
    const handleScroll = () => {
      navScrolled.value = window.scrollY > 80;
      const sections = ['home', 'about', 'services', 'cases', 'stats', 'testimonials', 'news', 'contact'];
      for (const id of sections.reverse()) {
        const el = document.getElementById(id);
        if (el && window.scrollY >= el.offsetTop - 120) { activeSection.value = id; break; }
      }
    };

    // Intersection Observer for fade-up
    let observer;
    const initObserver = () => {
      observer = new IntersectionObserver((entries) => {
        entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
      }, { threshold: 0.12 });
      document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));
    };

    // Stats counter
    const animateStats = () => {
      stats.value.forEach(s => {
        let start = 0;
        const step = Math.ceil(s.target / 50);
        const timer = setInterval(() => {
          start += step;
          if (start >= s.target) { s.displayed = s.target; clearInterval(timer); }
          else { s.displayed = start; }
        }, 30);
      });
    };

    let statsAnimated = false;
    const statsObserver = new IntersectionObserver((entries) => {
      entries.forEach(e => {
        if (e.isIntersecting && !statsAnimated) { statsAnimated = true; animateStats(); }
      });
    }, { threshold: 0.3 });

    const scrollTo = (id) => {
      const el = document.getElementById(id);
      if (el) el.scrollIntoView({ behavior: 'smooth' });
    };

    const prevTesti = () => { testiActive.value = (testiActive.value - 1 + testiDots.value.length) % testiDots.value.length; };
    const nextTesti = () => { testiActive.value = (testiActive.value + 1) % testiDots.value.length; };

    const submitForm = () => {
      if (!form.value.name || !form.value.phone) return;
      formSent.value = true;
      setTimeout(() => { formSent.value = false; form.value = { name: '', service: '', phone: '' }; }, 3000);
    };

    // Auto-rotate testimonials
    let testiInterval;
    onMounted(() => {
      window.addEventListener('scroll', handleScroll);
      setTimeout(initObserver, 100);
      const statsEl = document.getElementById('stats');
      if (statsEl) statsObserver.observe(statsEl);
      testiInterval = setInterval(nextTesti, 5000);
      newsInterval = setInterval(nextNews, 5000);
    });
    onUnmounted(() => {
      window.removeEventListener('scroll', handleScroll);
      if (observer) observer.disconnect();
      statsObserver.disconnect();
      clearInterval(testiInterval);
      clearInterval(newsInterval);
    });
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500;600&display=swap');

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    .training-view {
      --navy: #0d2b4e;
      --navy-mid: #13376a;
      --gold: #c9a84c;
      --gold-light: #e8c96a;
      --orange: #e8461e;
      --orange-hover: #c93a17;
      --white: #ffffff;
      --off-white: #f4f7fb;
      --text-dark: #0d2b4e;
      --text-muted: #6b7a90;
      --border: #e2e8f0;
    }



    body {
      font-family: 'DM Sans', sans-serif;
      color: var(--text-dark);
      background: var(--white);
      overflow-x: hidden;
    }

    /* ─── UTILITY ─── */
    .container { max-width: 1200px; margin: 0 auto; padding: 0 2rem; }
    .section-tag {
      display: inline-flex; align-items: center; gap: 0.5rem;
      font-size: 0.78rem; font-weight: 600; letter-spacing: 0.12em;
      text-transform: uppercase; color: var(--orange); margin-bottom: 0.75rem;
    }
    .section-tag::before { content: ''; display: block; width: 2rem; height: 2px; background: var(--orange); }
    .section-heading {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2rem, 4vw, 3rem);
      color: var(--navy);
      line-height: 1.18;
      margin-bottom: 1rem;
    }
    .underline-bar {
      width: 3rem; height: 3px; background: var(--orange);
      border-radius: 2px; margin-bottom: 1.5rem;
    }
    .btn-primary {
      display: inline-flex; align-items: center; gap: 0.5rem;
      background: var(--orange); color: #fff;
      padding: 0.85rem 2rem; border-radius: 3px;
      font-weight: 600; font-size: 0.95rem;
      border: none; cursor: pointer; text-decoration: none;
      transition: background 0.25s, transform 0.2s;
    }
    .btn-primary:hover { background: var(--orange-hover); transform: translateY(-2px); }
    .btn-ghost {
      display: inline-flex; align-items: center; gap: 0.5rem;
      color: var(--white); font-weight: 600; font-size: 0.95rem;
      background: transparent; border: none; cursor: pointer;
      text-decoration: none; transition: gap 0.2s;
    }
    .btn-ghost:hover { gap: 0.85rem; }
    .arrow { font-size: 1.1rem; }

    /* ─── TOP BAR ─── */
    .top-bar {
      background: var(--navy);
      padding: 0.55rem 0;
      font-size: 0.83rem;
      color: rgba(255,255,255,0.75);
    }
    .top-bar-inner {
      display: flex; justify-content: flex-end; align-items: center;
      gap: 2rem;
    }
    .top-bar a { color: rgba(255,255,255,0.75); text-decoration: none; display: flex; align-items: center; gap: 0.35rem; }
    .top-bar a:hover { color: var(--gold); }

    /* ─── NAVBAR ─── */
    .navbar {
      position: sticky; top: 0; z-index: 1000;
      background: var(--white);
      box-shadow: 0 2px 20px rgba(13,43,78,0.08);
      transition: background 0.3s;
    }
    .navbar.scrolled { background: var(--navy); }
    .navbar.scrolled .nav-link { color: rgba(255,255,255,0.85); }
    .navbar.scrolled .nav-link:hover, .navbar.scrolled .nav-link.active { color: var(--gold); }
    .navbar.scrolled .nav-logo-text { filter: brightness(10); }
    .nav-inner {
      display: flex; align-items: center; justify-content: space-between;
      padding: 0.9rem 2rem; max-width: 1200px; margin: 0 auto;
    }
    .nav-logo { display: flex; align-items: center; gap: 0.6rem; text-decoration: none; }
    .nav-logo-word { font-family: 'Playfair Display', serif; }
    .nav-logo-word span:first-child { color: var(--gold); font-size: 1.6rem; }
    .nav-logo-word span:last-child { color: var(--navy); font-size: 1.6rem; }
    .navbar.scrolled .nav-logo-word span:last-child { color: var(--white); }
    .nav-logo-sub {
      font-size: 0.6rem; font-weight: 600; letter-spacing: 0.15em;
      color: var(--text-muted); text-transform: uppercase; margin-top: -4px;
    }
    .navbar.scrolled .nav-logo-sub { color: rgba(255,255,255,0.5); }
    .nav-links { display: flex; align-items: center; gap: 0.25rem; list-style: none; }
    .nav-link {
      padding: 0.5rem 0.9rem;
      font-size: 0.88rem; font-weight: 500;
      color: var(--navy); text-decoration: none;
      border-radius: 3px; transition: color 0.2s, background 0.2s;
      cursor: pointer;
    }
    .nav-link:hover, .nav-link.active { color: var(--orange); }
    .nav-cta {
      background: var(--orange); color: #fff !important;
      padding: 0.5rem 1.2rem !important; border-radius: 3px;
    }
    .nav-cta:hover { background: var(--orange-hover); color: #fff !important; }

    /* ─── HERO ─── */
    .hero {
      position: relative; min-height: 94vh;
      display: flex; align-items: center;
      overflow: hidden;
    }
    .hero-bg {
      position: absolute; inset: 0;
      background-image: url('https://images.unsplash.com/photo-1554224155-8d04cb21cd6c?w=1600&auto=format&fit=crop');
      background-size: cover; background-position: center;
    }
    .hero-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(105deg, rgba(13,43,78,0.92) 45%, rgba(13,43,78,0.55) 100%);
    }
    .hero-content {
      position: relative; z-index: 2;
      max-width: 700px; padding: 0 2rem;
      margin-left: calc((100vw - 1200px) / 2);
    }
    @media (max-width: 1240px) { .hero-content { margin-left: 2rem; } }
    .hero-tag {
      display: inline-flex; align-items: center; gap: 0.6rem;
      font-size: 0.78rem; font-weight: 600; letter-spacing: 0.15em;
      text-transform: uppercase; color: var(--gold); margin-bottom: 1.25rem;
    }
    .hero-tag::before { content: ''; display: block; width: 2rem; height: 2px; background: var(--gold); }
    .hero-heading {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.4rem, 5vw, 4rem);
      color: var(--white); line-height: 1.12;
      margin-bottom: 1.25rem;
    }
    .hero-heading em { color: var(--gold); font-style: normal; }
    .hero-sub {
      font-size: 1.1rem; color: rgba(255,255,255,0.8);
      max-width: 520px; line-height: 1.7; margin-bottom: 2.5rem;
    }
    .hero-actions { display: flex; align-items: center; gap: 2rem; flex-wrap: wrap; }
    .hero-badges {
      position: absolute; bottom: 3rem; right: 3rem; z-index: 2;
      display: flex; flex-direction: column; gap: 1rem;
    }
    @media (max-width: 900px) { .hero-badges { display: none; } }
    .hero-badge {
      background: rgba(255,255,255,0.12);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255,255,255,0.2);
      padding: 0.75rem 1.5rem;
      border-radius: 4px; color: #fff;
      font-weight: 600; font-size: 0.9rem;
      animation: floatBadge 4s ease-in-out infinite;
    }
    .hero-badge:nth-child(2) { animation-delay: 1.3s; margin-left: 2rem; }
    .hero-badge:nth-child(3) { animation-delay: 2.6s; }
    @keyframes floatBadge {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-6px); }
    }
    .hero-scroll {
      position: absolute; bottom: 2.5rem; left: 50%; transform: translateX(-50%);
      z-index: 2; display: flex; flex-direction: column; align-items: center; gap: 0.4rem;
      color: rgba(255,255,255,0.5); font-size: 0.72rem; letter-spacing: 0.1em;
      text-transform: uppercase;
    }
    .scroll-line {
      width: 1px; height: 3rem;
      background: linear-gradient(to bottom, rgba(255,255,255,0.5), transparent);
      animation: scrollPulse 2s ease-in-out infinite;
    }
    @keyframes scrollPulse { 0%,100%{opacity:1} 50%{opacity:0.3} }

    /* ─── ABOUT ─── */
    .about { padding: 8rem 0; background: var(--white); }
    .about-grid { display: grid; grid-template-columns: 1fr 1.1fr; gap: 6rem; align-items: center; }
    @media (max-width: 900px) { .about-grid { grid-template-columns: 1fr; gap: 4rem; } }

    /* Visual Side */
    .about-visual { position: relative; }
    .image-frame {
      position: relative;
      border-radius: 12px;
      z-index: 2;
    }
    .about-img {
      width: 100%; aspect-ratio: 4/5;
      object-fit: cover; border-radius: 12px;
      display: block; position: relative; z-index: 2;
      box-shadow: 0 25px 50px rgba(13, 43, 78, 0.15);
    }
    .img-glow {
      position: absolute; inset: -2rem;
      background: radial-gradient(circle at top left, rgba(232, 70, 30, 0.2), transparent 60%);
      z-index: 0; filter: blur(30px); border-radius: 50%;
    }
    .img-noise {
      position: absolute; inset: 0;
      background-image: url('data:image/svg+xml,%3Csvg viewBox="0 0 200 200" xmlns="http://www.w3.org/2000/svg"%3E%3Cfilter id="noiseFilter"%3E%3CfeTurbulence type="fractalNoise" baseFrequency="0.65" numOctaves="3" stitchTiles="stitch"/%3E%3C/filter%3E%3Crect width="100%25" height="100%25" filter="url(%23noiseFilter)" opacity="0.05"/%3E%3C/svg%3E');
      z-index: 3; pointer-events: none; border-radius: 12px;
    }

    .rect {
      position: absolute; z-index: 1; border-radius: 4px;
    }
    .rect-1 { width: 40%; height: 60%; bottom: -2rem; left: -2rem; background: var(--orange); }
    .rect-2 { width: 30%; height: 30%; top: -1.5rem; right: -1.5rem; background: var(--gold); }

    .badge {
      position: absolute; padding: 0.8rem 1.4rem; background: rgba(255, 255, 255, 0.95);
      backdrop-filter: blur(8px); border-radius: 6px; font-weight: 700;
      font-size: 0.85rem; color: var(--navy); letter-spacing: 0.05em;
      box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08); z-index: 4;
      border: 1px solid rgba(255,255,255,0.4);
      animation: floatBadge 4s ease-in-out infinite;
    }
    .badge.b1 { top: 10%; right: -2rem; animation-delay: 0s; }
    .badge.b2 { bottom: 15%; left: -2rem; animation-delay: 1.5s; }
    .badge.b3 { bottom: -2rem; right: 10%; animation-delay: 3s; color: var(--orange); }

    /* Content Side */
    .about-content h2 { margin-bottom: 1.5rem; }
    .about-content .underline {
      width: 4rem; height: 3px; background: var(--orange);
      border-radius: 2px; margin-bottom: 2rem;
    }
    .about-content .lead {
      font-size: 1.25rem; font-weight: 600; color: var(--navy);
      margin-bottom: 1.5rem; line-height: 1.6;
    }
    .about-content p {
      color: var(--text-muted); line-height: 1.8;
      font-size: 1rem; margin-bottom: 1.5rem;
    }

    /* ─── SERVICES ─── */
    .services { padding: 7rem 0; background: var(--off-white); }
    .services-header { margin-bottom: 3.5rem; }
    .services-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 1.5rem;
    }
    @media (max-width: 900px) { .services-grid { grid-template-columns: 1fr 1fr; } }
    @media (max-width: 560px) { .services-grid { grid-template-columns: 1fr; } }
    .service-card {
      background: var(--white);
      padding: 2rem;
      border-radius: 4px;
      border: 1px solid var(--border);
      transition: transform 0.3s, box-shadow 0.3s, border-color 0.3s;
      cursor: pointer;
      position: relative; overflow: hidden;
    }
    .service-card::after {
      content: ''; position: absolute; bottom: 0; left: 0;
      width: 0; height: 3px; background: var(--orange);
      transition: width 0.3s;
    }
    .service-card:hover { transform: translateY(-6px); box-shadow: 0 20px 50px rgba(13,43,78,0.1); border-color: transparent; }
    .service-card:hover::after { width: 100%; }
    .service-icon {
      width: 3rem; height: 3rem;
      background: var(--off-white); border-radius: 8px;
      display: flex; align-items: center; justify-content: center;
      margin-bottom: 1.25rem;
      font-size: 1.4rem;
      transition: background 0.3s;
    }
      .icon-svg {
    width: 1.4rem;
    height: 1.4rem;
    color: var(--navy);
    transition: color 0.3s ease;
  }

  .service-card:hover .icon-svg {
    color: white;
  }
    .service-card:hover .service-icon { background: var(--navy); }
    .service-card:hover .service-icon .icon-svg { filter: brightness(10); }
    .service-title { font-weight: 700; font-size: 1rem; color: var(--navy); margin-bottom: 0.75rem; }
    .service-desc { font-size: 0.875rem; color: var(--text-muted); line-height: 1.75; margin-bottom: 1.25rem; }
    .service-link {
      font-size: 0.83rem; font-weight: 600;
      color: var(--navy); text-decoration: none;
      display: inline-flex; align-items: center; gap: 0.4rem;
      transition: color 0.2s, gap 0.2s;
    }
    .service-link:hover { color: var(--orange); gap: 0.7rem; }

    /* ─── CASES ─── */
    .cases { padding: 7rem 0; background: var(--white); }
    .cases-grid { display: grid; grid-template-columns: 1fr 1.6fr; gap: 3rem; align-items: start; }
    @media (max-width: 768px) { .cases-grid { grid-template-columns: 1fr; } }
    .case-tag { font-size: 0.78rem; font-weight: 600; color: var(--text-muted); text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 0.75rem; }
    .case-title {
      font-family: 'Playfair Display', serif;
      font-size: 1.65rem; color: var(--navy); line-height: 1.3;
      margin-bottom: 1rem;
    }
    .case-desc { color: var(--text-muted); line-height: 1.75; font-size: 0.95rem; margin-bottom: 1.5rem; }
    .case-images { display: grid; grid-template-columns: 1fr 1fr; grid-template-rows: auto auto; gap: 1rem; }
    .case-img-main {
      grid-column: 2; grid-row: 1;
      width: 100%; aspect-ratio: 16/10;
      object-fit: cover; border-radius: 4px;
    }
    .case-img-sm {
      width: 100%; aspect-ratio: 4/3;
      object-fit: cover; border-radius: 4px;
    }

    /* ─── STATS ─── */
    .stats {
      position: relative; padding: 5rem 0;
      background-image: url('https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?w=1600&auto=format&fit=crop');
      background-size: cover; background-attachment: fixed; background-position: center;
    }
    .stats-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(to right, rgba(13,43,78,0.92), rgba(13,43,78,0.82));
    }
    .stats-inner { position: relative; z-index: 2; }
    .stats-headline {
      font-family: 'Playfair Display', serif;
      font-size: clamp(1.6rem, 3vw, 2.2rem);
      color: var(--white); margin-bottom: 0.5rem;
    }
    .stats-sub { color: rgba(255,255,255,0.65); font-size: 0.95rem; margin-bottom: 0; }
    .stats-layout {
      display: grid;
      grid-template-columns: 1fr 2px 1fr 2px 1fr 2px 1fr 2px 1fr;
      align-items: center; gap: 0; margin-top: 3rem;
    }
    @media (max-width: 768px) {
      .stats-layout { grid-template-columns: 1fr 1fr; gap: 2rem; }
      .stats-divider { display: none; }
    }
    .stats-divider { height: 4rem; background: rgba(255,255,255,0.15); width: 1px; justify-self: center; }
    .stat-item { padding: 1rem 2rem; }
    .stat-num {
      font-family: 'Playfair Display', serif;
      font-size: 3rem; font-weight: 900;
      color: var(--white); line-height: 1;
      display: flex; align-items: baseline; gap: 0.1rem;
    }
    .stat-plus { font-size: 1.8rem; color: var(--orange); }
    .stat-label { color: rgba(255,255,255,0.65); font-size: 0.88rem; margin-top: 0.35rem; }

    /* ─── TESTIMONIALS ─── */
    .testimonials { padding: 7rem 0; background: var(--off-white); }
    .testi-track-wrap { overflow: hidden; margin-top: 3rem; }
    .testi-track {
      display: flex; gap: 1.5rem;
      transition: transform 0.5s cubic-bezier(0.4,0,0.2,1);
    }
    .testi-card {
      flex: 0 0 calc(50% - 0.75rem);
      background: var(--white); border-radius: 6px;
      padding: 2.25rem; border: 1px solid var(--border);
      position: relative;
    }
    @media (max-width: 700px) { .testi-card { flex: 0 0 100%; } }
    .testi-quote { font-size: 3rem; color: var(--orange); line-height: 1; margin-bottom: 1rem; font-family: Georgia, serif; }
    .testi-text { color: var(--text-muted); line-height: 1.8; font-size: 0.93rem; margin-bottom: 1.5rem; }
    .testi-author { display: flex; align-items: center; gap: 1rem; }
    .testi-avatar {
      width: 2.8rem; height: 2.8rem; border-radius: 50%;
      object-fit: cover; border: 2px solid var(--orange);
    }
    .testi-name { font-weight: 700; color: var(--navy); font-size: 0.95rem; }
    .testi-company { font-size: 0.8rem; color: var(--orange); }
    .testi-controls { display: flex; align-items: center; gap: 1rem; margin-top: 2rem; }
    .testi-dot {
      width: 0.55rem; height: 0.55rem; border-radius: 50%;
      background: var(--border); cursor: pointer; transition: background 0.2s, transform 0.2s;
      border: none;
    }
    .testi-dot.active { background: var(--orange); transform: scale(1.3); }
    .testi-btn {
      width: 2.5rem; height: 2.5rem; border-radius: 50%;
      border: 1.5px solid var(--navy); background: transparent;
      display: flex; align-items: center; justify-content: center;
      cursor: pointer; transition: background 0.2s, color 0.2s; color: var(--navy);
      font-size: 1rem;
    }
    .testi-btn:hover { background: var(--navy); color: #fff; }

    /* ─── NEWS ─── */
   /* ───────────────────────────── */
/* CINEMATIC NEWS SHOWCASE */
/* ───────────────────────────── */

.news-showcase {
  position: relative;
  padding: 9rem 0;
  overflow: hidden;
  background:
    radial-gradient(circle at top left,
      rgba(232,70,30,0.08),
      transparent 35%),
    linear-gradient(
      180deg,
      #07111f 0%,
      #0d1f38 100%
    );

  color: white;
}

/* ambient background glow */
.news-bg-glow {
  position: absolute;
  width: 900px;
  height: 900px;
  border-radius: 50%;
  background:
    radial-gradient(circle,
      rgba(201,168,76,0.12),
      transparent 70%);
  top: -300px;
  right: -200px;
  filter: blur(60px);
  pointer-events: none;
}

/* subtle grid */
.news-grid-lines {
  position: absolute;
  inset: 0;

  background-image:
    linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);

  background-size: 70px 70px;
  mask-image: radial-gradient(circle at center,
    black 40%,
    transparent 90%);
}

.news-heading {
  color: white;
}

.news-stage {
  position: relative;
  height: 700px;
  margin-top: 4rem;

  perspective: 2200px;
  transform-style: preserve-3d;
}

/* MAIN FEATURE */
.news-feature {
  position: absolute;
  inset: 0;

  display: grid;
  grid-template-columns: 1fr 1.1fr;
  gap: 4rem;

  align-items: center;

  will-change: transform, opacity, filter;
}

/* CONTENT */
.news-content {
  position: relative;
  z-index: 3;
}

.news-meta-wrap {
  display: flex;
  align-items: center;
  justify-content: space-between;

  margin-bottom: 2rem;
}

.news-category {
  padding: 0.7rem 1rem;

  border-radius: 999px;

  background: rgba(255,255,255,0.08);

  border: 1px solid rgba(255,255,255,0.12);

  backdrop-filter: blur(20px);

  font-size: 0.75rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
}

.news-index {
  font-size: 1rem;
  opacity: 0.4;
  font-weight: 700;
}

.feature-title {
  font-family: 'Playfair Display', serif;

  font-size: clamp(2.8rem, 5vw, 5rem);

  line-height: 1.05;

  margin-bottom: 1.5rem;

  max-width: 700px;
}

.feature-line {
  width: 90px;
  height: 4px;

  border-radius: 999px;

  background:
    linear-gradient(
      90deg,
      var(--gold),
      var(--orange)
    );

  margin-bottom: 2rem;
}

.feature-text {
  font-size: 1.05rem;

  line-height: 1.9;

  color: rgba(255,255,255,0.7);

  max-width: 600px;

  margin-bottom: 2.5rem;
}

.feature-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.7rem;

  text-decoration: none;

  color: white;

  padding: 1rem 1.4rem;

  border-radius: 14px;

  background:
    linear-gradient(
      135deg,
      rgba(255,255,255,0.08),
      rgba(255,255,255,0.03)
    );

  border: 1px solid rgba(255,255,255,0.12);

  backdrop-filter: blur(20px);

  transition:
    transform 0.35s ease,
    background 0.35s ease;
}

.feature-btn:hover {
  transform: translateY(-4px);
}

/* VISUAL SIDE */
.news-visual {
  position: relative;
}

.visual-frame {
  position: relative;

  aspect-ratio: 5 / 6;

  border-radius: 34px;

  overflow: hidden;

  transform-style: preserve-3d;
}

.feature-image {
  width: 100%;
  height: 100%;

  object-fit: cover;

  transform: scale(1.04);

  transition: transform 1.2s ease;
}

.news-feature:hover .feature-image {
  transform: scale(1.1);
}

.visual-overlay {
  position: absolute;
  inset: 0;

  background:
    linear-gradient(
      to top,
      rgba(0,0,0,0.55),
      transparent 40%
    );
}

/* FLOATING PANELS */
.floating-panel {
  position: absolute;

  backdrop-filter: blur(20px);

  background:
    rgba(255,255,255,0.05);

  border:
    1px solid rgba(255,255,255,0.12);

  border-radius: 20px;

  animation: floatPanel 7s ease-in-out infinite;
}

.fp-1 {
  width: 180px;
  height: 120px;

  top: 30px;
  left: -40px;
}

.fp-2 {
  width: 120px;
  height: 220px;

  bottom: 30px;
  right: -40px;

  animation-delay: 2s;
}

/* ORBS */
.orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(10px);
}

.orb-1 {
  width: 120px;
  height: 120px;

  background:
    rgba(232,70,30,0.2);

  top: 15%;
  right: 10%;
}

.orb-2 {
  width: 80px;
  height: 80px;

  background:
    rgba(201,168,76,0.25);

  bottom: 10%;
  left: 10%;
}

/* INDICATORS */
.news-progress-wrap {
  display: flex;
  justify-content: center;
  gap: 1rem;

  margin-top: 3rem;
}

.news-progress {
  width: 70px;
  height: 4px;

  border: none;

  border-radius: 999px;

  background:
    rgba(255,255,255,0.12);

  cursor: pointer;

  overflow: hidden;

  position: relative;
}

.news-progress.active {
  background:
    linear-gradient(
      90deg,
      var(--gold),
      var(--orange)
    );
}

/* SWOOSH EFFECT */
.cinematic-news-enter-active,
.cinematic-news-leave-active {
  transition:
    all 1.3s cubic-bezier(0.22, 1, 0.36, 1);
}

.cinematic-news-enter-from {
  opacity: 0;

  transform:
    perspective(2200px)
    rotateY(35deg)
    translateX(-240px)
    scale(0.82);

  filter: blur(18px);
}

.cinematic-news-enter-to {
  opacity: 1;

  transform:
    perspective(2200px)
    rotateY(0deg)
    translateX(0)
    scale(1);

  filter: blur(0);
}

.cinematic-news-leave-from {
  opacity: 1;

  transform:
    perspective(2200px)
    rotateY(0deg)
    translateX(0)
    scale(1);

  filter: blur(0);
}

.cinematic-news-leave-to {
  opacity: 0;

  transform:
    perspective(2200px)
    rotateY(-35deg)
    translateX(240px)
    scale(0.82);

  filter: blur(18px);
}

/* floating motion */
@keyframes floatPanel {
  0%,100% {
    transform: translateY(0);
  }

  50% {
    transform: translateY(-14px);
  }
}

/* RESPONSIVE */
@media (max-width: 1000px) {

  .news-stage {
    height: auto;
    min-height: 900px;
  }

  .news-feature {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .feature-title {
    font-size: 2.5rem;
  }

}

@media (max-width: 640px) {

  .news-showcase {
    padding: 6rem 0;
  }

  .news-stage {
    min-height: 820px;
  }

  .feature-title {
    font-size: 2rem;
  }

  .feature-text {
    font-size: 0.95rem;
  }

}

    /* ─── CONTACT CTA ─── */
    .contact-cta {
      position: relative; padding: 6rem 0;
      background-image: url('https://images.unsplash.com/photo-1455849318743-b2233052fcff?w=1600&auto=format&fit=crop');
      background-size: cover; background-position: center;
    }
    .contact-cta-overlay {
      position: absolute; inset: 0;
      background: rgba(13,43,78,0.88);
    }
    .contact-inner { position: relative; z-index: 2; }
    .contact-grid { display: grid; grid-template-columns: 1fr 1.2fr; gap: 5rem; align-items: center; }
    @media (max-width: 768px) { .contact-grid { grid-template-columns: 1fr; gap: 3rem; } }
    .contact-info-item {
      display: flex; align-items: flex-start; gap: 1rem;
      margin-bottom: 1.5rem;
    }
    .contact-icon {
      width: 2.5rem; height: 2.5rem; border-radius: 4px;
      background: rgba(255,255,255,0.1); flex-shrink: 0;
      display: flex; align-items: center; justify-content: center;
      font-size: 1rem;
    }
    .contact-label { font-weight: 700; color: var(--white); font-size: 0.9rem; margin-bottom: 0.2rem; }
    .contact-val { color: rgba(255,255,255,0.65); font-size: 0.875rem; }
    .contact-form-title {
      font-family: 'Playfair Display', serif;
      font-size: 1.8rem; color: var(--white); margin-bottom: 1.5rem;
    }
    .contact-form-title span { color: var(--gold); }
    .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1rem; margin-bottom: 1rem; }
    @media (max-width: 480px) { .form-row { grid-template-columns: 1fr; } }
    .form-input, .form-select {
      width: 100%; padding: 0.9rem 1.1rem;
      background: rgba(255,255,255,0.1);
      border: 1px solid rgba(255,255,255,0.2);
      border-radius: 3px; color: var(--white);
      font-size: 0.9rem; font-family: 'DM Sans', sans-serif;
      outline: none; transition: border-color 0.2s, background 0.2s;
    }
    .form-input::placeholder { color: rgba(255,255,255,0.45); }
    .form-input:focus, .form-select:focus { border-color: var(--gold); background: rgba(255,255,255,0.15); }
    .form-select option { background: var(--navy); }

    /* ─── SCROLL ANIMATION ─── */
    .fade-up {
      opacity: 0; transform: translateY(30px);
      transition: opacity 0.65s ease, transform 0.65s ease;
    }
    .fade-up.visible { opacity: 1; transform: translateY(0); }
    .fade-up-d1 { transition-delay: 0.1s; }
    .fade-up-d2 { transition-delay: 0.2s; }
    .fade-up-d3 { transition-delay: 0.3s; }
    .fade-up-d4 { transition-delay: 0.4s; }
    .fade-up-d5 { transition-delay: 0.5s; }
    .fade-up-d6 { transition-delay: 0.6s; }

    /* ─── WHATSAPP ─── */
    .whatsapp-fab {
      position: fixed; bottom: 2rem; right: 2rem; z-index: 999;
      width: 3.2rem; height: 3.2rem; border-radius: 50%;
      background: #25D366;
      display: flex; align-items: center; justify-content: center;
      box-shadow: 0 4px 20px rgba(37,211,102,0.4);
      text-decoration: none;
      transition: transform 0.2s;
    }
    .whatsapp-fab:hover { transform: scale(1.1); }
    .whatsapp-fab svg { width: 1.7rem; height: 1.7rem; }

    /* ─── STAT COUNTER ANIMATION ─── */
    @keyframes countUp { from { opacity:0; transform:translateY(15px) } to { opacity:1; transform:translateY(0) } }
    .stat-num.animated { animation: countUp 0.6s ease forwards; }
</style>
