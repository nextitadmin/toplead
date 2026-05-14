<template>
  <section class="about-mck" id="about">

    <!-- HERO -->
    <div class="hero-block fade">
      <div class="tag">About TOPLEAD Consulting</div>

      <h1>
        Transforming organizations into
        <span>high-performance systems</span>
      </h1>

      <p class="lead">
        TOPLEAD Consulting is a wholly Nigerian-owned company established in 2011 to provide IT Consultancy and Human Development services to a wide range of establishments including the oil and gas sector.
      </p>
    </div>

    <!-- KPI STRIP -->
    <div class="kpi-row fade">
      <div class="kpi" v-for="k in kpis" :key="k.label">
        <div class="num">{{ k.display }}</div>
        <div class="label">{{ k.label }}</div>
      </div>
    </div>

    <!-- STORY SECTION -->
    <div class="story">

      <div class="story-text fade">
        <h2>Company Overview</h2>

        <p>
          The company was formed by a group of highly motivated individuals with over twenty years’ experience each in public, private, and the industrial sectors of the economy including Oil and Gas, Banking & Finance, Safety, Construction and Engineering, Information Technology and Management.
        </p>

        <p>
          Toplead Consulting Limited was borne out of the need to strategically help organizations guide their vision, position them for market leadership, and improve their productivity and employee performance.
        </p>

        <p>
          We achieve this by analyzing the current state of an organization, identifying existing organizational problems, and designing a target state to reposition the organization for success.
        </p>
      </div>

      <div class="story-visual fade">
        <div class="image-stack">
          <img src="https://images.unsplash.com/photo-1521737604893-d14cc237f11d?w=1200" />
          <img src="https://images.unsplash.com/photo-1556761175-b413da4baf72?w=1200" />
        </div>
      </div>

    </div>

    <!-- SERVICES GRID -->
    <div class="section fade">
      <h2>What We Do</h2>

      <div class="grid">
        <div
          class="card"
          v-for="(s, i) in services"
          :key="i"
          @mouseenter="activeCard = i"
          @mouseleave="activeCard = null"
          :class="{ active: activeCard === i }"
        >
          <div class="icon">{{ s.icon }}</div>
          <h3>{{ s.title }}</h3>
        </div>
      </div>
    </div>

    <!-- PARTNERS -->
    <div class="partners fade">
      <h2>Technology Partners</h2>
      <p>
        Oracle • OpenText • Optimal-Systems • Kofax • Veritas
      </p>
    </div>

    <!-- DEEP EXPERTISE -->
    <div class="deep fade">

      <p>
        We have seasoned consultants and principal partners with proven track record in Information Management Technology, and certifications in various OpenText, Microsoft Products and project management.
      </p>

      <p>
        We provide superior services because our personnel are well-trained, highly experienced, and made up of individuals who have carved a niche for themselves in different areas of management and consultancy.
      </p>

      <p>
        We have deployed Enterprise Content Management (Content Server) for International Oil Companies and Financial Sectors of the Nigerian Economy. We currently provide support for Content Server Support for companies in West Africa.
      </p>

    </div>

    <!-- MISSION / VISION -->
    <div class="mv">

      <div class="box mission fade">
        <h3>Our Mission</h3>
        <p>
          To provide world-class training and consultancy services at affordable cost, with no harm to people and environment. Honesty, Accountability and Transparency (HAT) are our business character.
        </p>
      </div>

      <div class="box vision fade">
        <h3>Our Vision</h3>
        <p>
          To become a world-class consultancy firm, empowering employees and organizations to take control of their core business functions through our specialized trainings.
        </p>
      </div>

    </div>

    <!-- CTA -->
    <div class="cta fade">
      <h2>Looking for a First-Class Business Consultant?</h2>
      <p>Let’s build systems that scale performance and unlock growth.</p>

      <button>Contact Us →</button>
    </div>

  </section>
</template>

<script setup>
import { ref, onMounted } from "vue";

const activeCard = ref(null);

const kpis = ref([
  { label: "Years Experience", target: 20, display: 0 },
  { label: "Industries Covered", target: 6, display: 0 },
  { label: "Enterprise Partners", target: 5, display: 0 },
  { label: "Core Services", target: 6, display: 0 }
]);

const services = [
  { icon: "📊", title: "Professional Services" },
  { icon: "🎓", title: "Learning Services" },
  { icon: "☁️", title: "Cloud & Enterprise Services" },
  { icon: "🤖", title: "RPA Services" },
  { icon: "🔍", title: "Digital Forensics" },
  { icon: "📄", title: "Open Source Deployment" }
];

/* KPI ANIMATION */
const animateKPIs = () => {
  kpis.value.forEach(k => {
    let i = 0;
    const interval = setInterval(() => {
      i++;
      k.display = i;
      if (i >= k.target) clearInterval(interval);
    }, 40);
  });
};

/* SCROLL ANIMATION */
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add("show");
      if (e.target.classList.contains("kpi-row")) {
        animateKPIs();
      }
    }
  });
}, { threshold: 0.2 });

onMounted(() => {
  document.querySelectorAll(".fade").forEach(el => observer.observe(el));
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=DM+Sans:wght@300;400;500;600&display=swap');

.about-mck {
  font-family: "DM Sans", sans-serif;
  color: #0d2b4e;
  background: #fff;
  padding: 6rem 2rem;
  max-width: 1200px;
  margin: auto;
}

/* HERO */
.hero-block h1 {
  font-size: 3rem;
  font-family: "Playfair Display";
}

.hero-block span {
  color: #e8461e;
}

.lead {
  color: #6b7a90;
  margin-top: 1rem;
  line-height: 1.7;
}

/* KPI */
.kpi-row {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  margin: 4rem 0;
  gap: 1rem;
}

.kpi {
  padding: 1.5rem;
  border-left: 3px solid #e8461e;
  background: #f4f7fb;
}

.kpi .num {
  font-size: 2rem;
  font-weight: 700;
}

/* STORY */
.story {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 3rem;
  margin: 4rem 0;
}

.image-stack {
  position: relative;
  height: 400px;
}

.image-stack img {
  position: absolute;
  width: 80%;
  border-radius: 10px;
  box-shadow: 0 20px 50px rgba(0,0,0,0.15);
}

.image-stack img:last-child {
  right: 0;
  top: 40px;
}

/* GRID */
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  margin-top: 2rem;
}

.card {
  padding: 1.5rem;
  border: 1px solid #e2e8f0;
  transition: 0.3s;
  border-radius: 10px;
}

.card:hover,
.card.active {
  transform: translateY(-10px);
  border-color: #e8461e;
  box-shadow: 0 20px 50px rgba(13,43,78,0.1);
}

/* MV */
.mv {
  display: grid;
  grid-template-columns: 1fr 1fr;
  margin: 4rem 0;
  gap: 2rem;
}

.box {
  padding: 2rem;
  color: white;
  border-radius: 12px;
}

.mission {
  background: #0d2b4e;
}

.vision {
  background: linear-gradient(135deg, #0d2b4e, #13376a);
}

/* CTA */
.cta {
  text-align: center;
  padding: 4rem;
  background: #f4f7fb;
  margin-top: 4rem;
  border-radius: 12px;
}

/* ANIMATION */
.fade {
  opacity: 0;
  transform: translateY(30px);
  transition: 0.8s ease;
}

.fade.show {
  opacity: 1;
  transform: translateY(0);
}

/* RESPONSIVE */
@media (max-width: 900px) {
  .story, .grid, .mv, .kpi-row {
    grid-template-columns: 1fr;
  }
}
</style>
