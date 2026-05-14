<!-- ========================= -->
<!-- SERVICES PAGE - ELITE UI -->
<!-- ========================= -->

<template>
  <section class="services-page">

    <!-- HERO -->
    <div class="hero fade">

      <div class="hero-overlay"></div>

      <div class="hero-content">

        <div class="eyebrow">
          TOPLEAD CONSULTING
        </div>

        <h1>
          Enterprise Services Built
          <span>For Scale & Transformation</span>
        </h1>

        <p>
          We combine enterprise technology, strategic consulting,
          organizational transformation, and workforce development
          to help businesses modernize operations and achieve sustainable growth.
        </p>

        <div class="hero-metrics">

          <div class="metric">
            <h2>40+</h2>
            <span>Enterprise Services</span>
          </div>

          <div class="metric">
            <h2>4</h2>
            <span>Core Divisions</span>
          </div>

          <div class="metric">
            <h2>20+</h2>
            <span>Years Experience</span>
          </div>

        </div>

      </div>

    </div>

    <!-- INTRO -->
    <div class="intro fade">

      <div class="intro-line"></div>

      <div>
        <div class="section-tag">
          WHAT WE OFFER
        </div>

        <h2>
          Modern enterprise solutions
          for evolving organizations
        </h2>

        <p>
          From cloud infrastructure and cybersecurity to organizational
          restructuring and advanced analytics, our services are designed
          to optimize performance across every layer of your business.
        </p>
      </div>

    </div>

    <!-- MAIN SERVICES SECTION -->
    <div class="services-layout fade">

      <!-- LEFT TABS -->
      <div class="services-nav">

        <button
          v-for="(service, index) in serviceCategories"
          :key="service.title"
          @click="activeTab = index"
          :class="{ active: activeTab === index }"
        >

          <div class="tab-icon">
            {{ service.icon }}
          </div>

          <div class="tab-content">
            <h3>{{ service.title }}</h3>
            <p>{{ service.short }}</p>
          </div>

        </button>

      </div>

      <!-- RIGHT CONTENT -->
      <div class="services-display">

        <transition name="fade-slide" mode="out-in">

          <div
            :key="activeService.title"
            class="service-panel"
          >

            <!-- TOP -->
            <div class="service-top">

              <div class="service-copy">

                <div class="pill">
                  {{ activeService.label }}
                </div>

                <h2>
                  {{ activeService.title }}
                </h2>

                <p>
                  {{ activeService.description }}
                </p>

              </div>

              <div class="service-image">
                <img :src="activeService.image" />
              </div>

            </div>

            <!-- SERVICES -->
            <div class="service-grid">

              <div
                class="service-card"
                v-for="(item, i) in activeService.items"
                :key="i"
              >

                <div class="dot"></div>

                <span>
                  {{ item }}
                </span>

              </div>

            </div>

          </div>

        </transition>

      </div>

    </div>

    <!-- ELITE MESH SECTION -->
    <div class="mesh-section fade">

      <div class="mesh-heading">

        <div class="section-tag">
          STRATEGIC EXPERTISE
        </div>

        <h2>
          High-impact consulting
          & business transformation
        </h2>

        <p>
          We help organizations optimize operations,
          strengthen financial systems, improve strategic
          decision-making, and position themselves for long-term success.
        </p>

      </div>

      <!-- MESH GRID -->
      <div class="mesh-grid">

        <!-- LARGE -->
        <div class="mesh-card large">

          <img
            src="https://images.unsplash.com/photo-1454165804606-c3d57bc86b40?q=80&w=1400&auto=format&fit=crop"
          />

          <div class="mesh-overlay"></div>

          <div class="mesh-content">

            <div class="mini-line"></div>

            <h3>Business Unit Strategy</h3>

            <p>
              The effort vastly improved the company’s planning and
              execution functions, helping organizations modernize
              operational systems and strategic processes.
            </p>

            <a href="#">
              Read More →
            </a>

          </div>

        </div>

        <!-- MEDIUM -->
        <div class="mesh-card medium">

          <div class="mesh-content dark">

            <div class="mini-line"></div>

            <h3>Turnaround Consulting</h3>

            <p>
              Companies dislike the term ‘turnaround consulting’
              because it represents failure. The truth is that
              turnaround consulting represents success.
            </p>

            <a href="#">
              Read More →
            </a>

          </div>

        </div>

        <!-- SMALL -->
        <div class="mesh-card small">

          <img
            src="https://images.unsplash.com/photo-1554224155-6726b3ff858f?q=80&w=1400&auto=format&fit=crop"
          />

          <div class="mesh-overlay"></div>

          <div class="mesh-content">

            <div class="mini-line"></div>

            <h3>Bonds & Commodities</h3>

            <p>
              Stable investment solutions for sustainable growth.
            </p>

            <a href="#">
              Read More →
            </a>

          </div>

        </div>

        <!-- TALL -->
        <div class="mesh-card tall">

          <img
            src="https://images.unsplash.com/photo-1554224154-26032ffc0d07?q=80&w=1400&auto=format&fit=crop"
          />

          <div class="mesh-overlay"></div>

          <div class="mesh-content">

            <div class="mini-line"></div>

            <h3>Audit & Assurance</h3>

            <p>
              Meticulous analysis, compliance validation,
              and operational accountability frameworks.
            </p>

            <a href="#">
              Read More →
            </a>

          </div>

        </div>

        <!-- WIDE -->
        <div class="mesh-card wide">

          <div class="mesh-content dark">

            <div class="mini-line"></div>

            <h3>Trades & Stocks</h3>

            <p>
              Specialized expertise across every dimension
              of trades and stock market operations.
            </p>

            <a href="#">
              Read More →
            </a>

          </div>

        </div>

        <!-- FEATURE -->
        <div class="mesh-card feature">

          <img
            src="https://images.unsplash.com/photo-1520607162513-77705c0f0d4a?q=80&w=1400&auto=format&fit=crop"
          />

          <div class="mesh-overlay"></div>

          <div class="mesh-content">

            <div class="mini-line"></div>

            <h3>Strategic Planning</h3>

            <p>
              Deep organizational analysis that helps
              leadership teams prepare for multiple
              business outcomes and decisions.
            </p>

            <a href="#">
              Read More →
            </a>

          </div>

        </div>

      </div>

    </div>

    <!-- CTA -->
    <div class="cta fade">

      <div class="cta-bg"></div>

      <div class="cta-content">

        <div class="section-tag orange">
          LET'S BUILD SOMETHING POWERFUL
        </div>

        <h2>
          Ready to elevate
          your organization?
        </h2>

        <p>
          From digital transformation to workforce development,
          we provide the systems, strategy, and expertise
          required for long-term enterprise success.
        </p>

        <button>
          Contact Us →
        </button>

      </div>

    </div>

  </section>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from "vue";

const activeTab = ref(0);

const serviceCategories = [

  {
    icon: "",
    label: "CONSULTING",
    title: "Professional & Consulting Services",
    short: "Strategy, analytics, automation & enterprise consulting",
    image:
      "https://images.unsplash.com/photo-1552664730-d307ca884978?q=80&w=1400&auto=format&fit=crop",

    description:
      "We help organizations improve operational efficiency, implement enterprise systems, optimize workflows, and strengthen digital transformation strategies.",

    items: [
      "Big Data Analytics",
      "Document Scanning, Conversion, and Imaging",
      "Scanning of Radiographic Films",
      "Financial Technology (FinTech)",
      "Electronic Document Management (EDMS) Landscaping and Architecting",
      "EDMS Scoping & Deployment",
      "Business Process Modeling and Improvement",
      "Business Process Automation",
      "Project Management",
      "Solution Adoption, Penetration, and Change Management",
      "Data Visibility",
      "Data Protection",
      "Data and Workload Portability",
      "Storage Optimization",
      "Business Continuity",
      "Digital Compliance",
      "Video Surveillance Data Management",
      "Recruitment Services",
      "Petroleum Consulting Activities"
    ]
  },

  {
    icon: "",
    label: "LEARNING",
    title: "Training & Learning Services",
    short: "Professional development and workforce transformation",
    image:
      "https://images.unsplash.com/photo-1522202176988-66273c2fd55f?q=80&w=1400&auto=format&fit=crop",

    description:
      "Our learning programs equip organizations and professionals with the practical skills, strategic mindset, and operational capabilities required in modern industries.",

    items: [
      "Organisational Improvement Studies and Company Reorganisation",
      "Team Building Services",
      "Data Science and Machine Learning",
      "Management Training",
      "Soft Skills & Personal Development",
      "Customer Service Skills Training",
      "Health Safety, Environment and Security",
      "Information Security Management Training",
      "Pre-retirement Planning and Management",
      "Professional Development",
      "Oil and Gas Production for Non-Professionals"
    ]
  },

  {
    icon: "",
    label: "ENTERPRISE",
    title: "Enterprise Business & Cloud Services",
    short: "Cloud infrastructure, enterprise systems & cybersecurity",
    image:
      "https://images.unsplash.com/photo-1451187580459-43490279c0fa?q=80&w=1400&auto=format&fit=crop",

    description:
      "We deploy and support enterprise-grade infrastructure, networking, cloud solutions, and digital ecosystems that improve business continuity and scalability.",

    items: [
      "Cyber Security",
      "Enterprise Networking",
      "Application Software Services",
      "OpenText Cloud",
      "Managed Services",
      "AppWorks",
      "Auto-Classification",
      "B2B Integration",
      "B2B Managed Services",
      "BPM in the Cloud",
      "Business and Process Intelligence",
      "Enterprise Network Infrastructure"
    ]
  },

  {
    icon: "",
    label: "SOLUTIONS",
    title: "Solutions Services",
    short: "Enterprise backup, intelligence & OpenText solutions",
    image:
      "https://images.unsplash.com/photo-1551434678-e076c223a692?q=80&w=1400&auto=format&fit=crop",

    description:
      "We provide enterprise-grade software solutions for data protection, intelligent information management, cloud backup, analytics, and digital operations.",

    items: [
      "Veritas NetBackup Appliances",
      "Veritas NetBackup",
      "Veritas Backup Exec",
      "Veritas CloudPoint",
      "Veritas SaaS Backup",
      "Veritas Desktop and Laptop Option",
      "Veritas Flex Appliance",
      "Veritas System Recovery",
      "Veritas Predictive Insights",
      "Business and Process Intelligence",
      "OpenText Archive Center, Cloud Edition",
      "OpenText Core",
      "OpenText Secure Mail",
      "OpenText Big Data Analytics",
      "OpenText Big Data Analytics in the Cloud",
      "OpenText Information Hub (iHub)",
      "Platform and Developer Extensions",
      "Portal Management"
    ]
  }

];

const activeService = computed(() => {
  return serviceCategories[activeTab.value];
});

let observer;

onMounted(() => {

  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("show");
        }
      });
    },
    {
      threshold: 0.15
    }
  );

  document.querySelectorAll(".fade").forEach((el) => {
    observer.observe(el);
  });

});

onBeforeUnmount(() => {
  if (observer) observer.disconnect();
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@600;700&family=DM+Sans:wght@300;400;500;600;700&display=swap');

/* ========================= */
/* BASE */
/* ========================= */

*{
  box-sizing:border-box;
}

.services-page{
  font-family:"DM Sans",sans-serif;
  background:#fff;
  color:#0d2b4e;
  overflow:hidden;
}

h1,h2,h3,h4,p{
  margin:0;
}

img{
  display:block;
}

/* ========================= */
/* HERO */
/* ========================= */

.hero{
  position:relative;
  min-height:94vh;
  padding:7rem 8%;
  display:flex;
  align-items:center;
  overflow:hidden;

  background:
  linear-gradient(
    135deg,
    #071321,
    #0d2b4e
  );
}

.hero-overlay{
  position:absolute;
  inset:0;

  background:
  url("https://images.unsplash.com/photo-1520607162513-77705c0f0d4a?q=80&w=1600&auto=format&fit=crop")
  center/cover;

  opacity:.12;
}

.hero-content{
  position:relative;
  z-index:2;
  max-width:760px;
}

.eyebrow{
  color:#ff6b3d;
  letter-spacing:2px;
  font-size:.8rem;
  font-weight:700;
  margin-bottom:1rem;
}

.hero h1{
  color:white;
  font-size:5rem;
  line-height:1.05;
  font-family:"Playfair Display";
}

.hero h1 span{
  color:#ff6b3d;
}

.hero p{
  color:rgba(255,255,255,.75);
  margin-top:2rem;
  font-size:1.1rem;
  line-height:1.9;
}

.hero-metrics{
  display:flex;
  gap:1.2rem;
  margin-top:3rem;
  flex-wrap:wrap;
}

.metric{
  padding:1.5rem;
  border-radius:20px;

  background:rgba(255,255,255,.06);
  border:1px solid rgba(255,255,255,.08);

  backdrop-filter:blur(12px);
}

.metric h2{
  color:white;
  font-size:2rem;
}

.metric span{
  color:rgba(255,255,255,.65);
}

/* ========================= */
/* INTRO */
/* ========================= */

.intro{
  max-width:1200px;
  margin:7rem auto 3rem;
  padding:0 2rem;

  display:grid;
  grid-template-columns:80px 1fr;
  gap:2rem;
}

.intro-line{
  width:100%;
  height:4px;
  background:#ff6b3d;
  margin-top:1rem;
}

.section-tag{
  display:inline-flex;
  padding:.5rem 1rem;
  border-radius:999px;

  background:rgba(255,107,61,.12);
  color:#ff6b3d;

  font-size:.75rem;
  font-weight:700;
  letter-spacing:1px;
}

.intro h2{
  font-size:3rem;
  line-height:1.1;
  margin:1rem 0;
  font-family:"Playfair Display";
}

.intro p{
  color:#61758c;
  max-width:780px;
  line-height:1.9;
}

/* ========================= */
/* SERVICES LAYOUT */
/* ========================= */

.services-layout{
  max-width:1400px;
  margin:5rem auto;
  padding:0 2rem;

  display:grid;
  grid-template-columns:360px 1fr;
  gap:2rem;
}

.services-nav{
  display:flex;
  flex-direction:column;
  gap:1rem;
}

.services-nav button{
  border:none;
  padding:1.4rem;
  border-radius:22px;

  background:#f5f7fb;

  display:flex;
  gap:1rem;
  text-align:left;
  cursor:pointer;

  transition:.35s ease;
}

.services-nav button:hover{
  transform:translateY(-5px);
}

.services-nav button.active{
  background:#0d2b4e;
  color:white;
  box-shadow:0 25px 60px rgba(13,43,78,.15);
}

.tab-icon{
  font-size:1.7rem;
}

.tab-content p{
  margin-top:.5rem;
  font-size:.85rem;
  opacity:.75;
}

/* ========================= */
/* DISPLAY */
/* ========================= */

.services-display{
  padding:2rem;
  border-radius:30px;

  background:white;
  border:1px solid #edf2f7;

  box-shadow:0 20px 60px rgba(15,23,42,.06);
}

.service-top{
  display:grid;
  grid-template-columns:1.1fr .9fr;
  gap:2rem;
  align-items:center;
}

.pill{
  display:inline-flex;
  padding:.5rem 1rem;
  border-radius:999px;

  background:rgba(255,107,61,.12);
  color:#ff6b3d;

  font-size:.75rem;
  font-weight:700;
}

.service-copy h2{
  font-size:3rem;
  line-height:1.1;
  margin:1rem 0;
  font-family:"Playfair Display";
}

.service-copy p{
  color:#61758c;
  line-height:1.9;
}

.service-image img{
  width:100%;
  height:380px;
  object-fit:cover;
  border-radius:24px;
}

/* ========================= */
/* SERVICE GRID */
/* ========================= */

.service-grid{
  margin-top:3rem;

  display:grid;
  grid-template-columns:repeat(2,minmax(0,1fr));
  gap:1rem;
}

.service-card{
  padding:1.2rem;
  border-radius:18px;

  background:#f8fafc;

  display:flex;
  gap:1rem;
  align-items:flex-start;

  transition:.35s ease;
}

.service-card:hover{
  transform:translateY(-5px);
  background:white;
  box-shadow:0 20px 50px rgba(13,43,78,.08);
}

.dot{
  width:10px;
  height:10px;
  border-radius:50%;
  background:#ff6b3d;
  margin-top:.45rem;
  flex-shrink:0;
}

.service-card span{
  line-height:1.7;
}

/* ========================= */
/* ELITE MESH SECTION */
/* ========================= */

.mesh-section{
  width:100%;
  max-width:1500px;
  margin:10rem auto;
  padding:0 2rem;
}

.mesh-heading{
  max-width:760px;
  margin-bottom:4rem;
}

.mesh-heading h2{
  font-size:3.5rem;
  line-height:1.05;
  margin:1rem 0;
  font-family:"Playfair Display";
}

.mesh-heading p{
  color:#61758c;
  line-height:1.9;
}

/* ========================= */
/* GRID */
/* ========================= */

.mesh-grid{
  display:grid;
  grid-template-columns:repeat(12,minmax(0,1fr));
  gap:1.4rem;
  width:100%;
}

/* ========================= */
/* CARD BASE */
/* ========================= */

.mesh-card{
  position:relative;
  overflow:hidden;
  border-radius:30px;
  isolation:isolate;

  display:flex;
  align-items:flex-end;

  min-height:320px;

  transition:
  transform .45s ease,
  box-shadow .45s ease;

  background:#f5f7fb;
}

.mesh-card:hover{
  transform:translateY(-10px);

  box-shadow:
  0 35px 80px rgba(15,23,42,.18);
}

.mesh-card img{
  position:absolute;
  inset:0;

  width:100%;
  height:100%;

  object-fit:cover;

  transition:transform .8s ease;
}

.mesh-card:hover img{
  transform:scale(1.06);
}

.mesh-overlay{
  position:absolute;
  inset:0;

  background:
  linear-gradient(
    to top,
    rgba(7,19,33,.94) 0%,
    rgba(7,19,33,.55) 40%,
    rgba(7,19,33,.08) 100%
  );

  z-index:1;
}

.mesh-content{
  position:relative;
  z-index:2;

  width:100%;
  padding:2.4rem;

  color:white;
}

.mesh-content.dark{
  color:#0d2b4e;
}

.mesh-content h3{
  font-size:2rem;
  line-height:1.1;
  margin-bottom:1rem;

  font-family:"Playfair Display";
}

.mesh-content p{
  line-height:1.8;
  opacity:.88;
  max-width:95%;
}

.mesh-content a{
  display:inline-flex;
  align-items:center;
  gap:.4rem;

  margin-top:1.6rem;

  color:#ff6b3d;

  text-decoration:none;
  font-weight:600;

  transition:transform .3s ease;
}

.mesh-content a:hover{
  transform:translateX(5px);
}

.mini-line{
  width:58px;
  height:4px;

  border-radius:999px;

  background:#ff6b3d;

  margin-bottom:1.5rem;
}

/* ========================= */
/* CARD TYPES */
/* ========================= */

.large{
  grid-column:span 7;
  min-height:620px;
}

.medium{
  grid-column:span 5;
  min-height:320px;
}

.small{
  grid-column:span 4;
  min-height:320px;
}

.tall{
  grid-column:span 4;
  min-height:620px;
}

.wide{
  grid-column:span 4;
  min-height:280px;
}

.feature{
  grid-column:span 8;
  min-height:420px;
}

/* ========================= */
/* CTA */
/* ========================= */

.cta{
  position:relative;
  padding:7rem 2rem;
  margin-top:8rem;

  background:
  linear-gradient(
    135deg,
    #071321,
    #0d2b4e
  );

  overflow:hidden;
}

.cta-bg{
  position:absolute;
  inset:0;

  background:
  url("https://images.unsplash.com/photo-1497366754035-f200968a6e72?q=80&w=1600&auto=format&fit=crop")
  center/cover;

  opacity:.1;
}

.cta-content{
  position:relative;
  z-index:2;

  max-width:800px;
  margin:auto;
  text-align:center;
}

.orange{
  color:#ff6b3d;
}

.cta h2{
  color:white;
  font-size:4rem;
  line-height:1.1;
  margin:1.5rem 0;

  font-family:"Playfair Display";
}

.cta p{
  color:rgba(255,255,255,.75);
  line-height:1.9;
}

.cta button{
  margin-top:2rem;

  border:none;
  padding:1rem 2rem;

  border-radius:999px;

  background:#ff6b3d;
  color:white;

  font-size:1rem;
  font-weight:600;

  cursor:pointer;
  transition:.35s ease;
}

.cta button:hover{
  transform:translateY(-5px);
  box-shadow:0 20px 50px rgba(255,107,61,.3);
}

/* ========================= */
/* ANIMATION */
/* ========================= */

.fade{
  opacity:0;
  transform:translateY(40px);
  transition:.9s ease;
}

.fade.show{
  opacity:1;
  transform:translateY(0);
}

.fade-slide-enter-active,
.fade-slide-leave-active{
  transition:.4s ease;
}

.fade-slide-enter-from{
  opacity:0;
  transform:translateY(20px);
}

.fade-slide-leave-to{
  opacity:0;
  transform:translateY(-20px);
}

/* ========================= */
/* RESPONSIVE */
/* ========================= */

@media(max-width:1200px){

  .services-layout,
  .service-top{
    grid-template-columns:1fr;
  }

  .mesh-grid{
    grid-template-columns:1fr;
  }

  .large,
  .medium,
  .small,
  .tall,
  .wide,
  .feature{
    grid-column:auto;
    min-height:360px;
  }

}

@media(max-width:900px){

  .hero{
    min-height:auto;
    padding:6rem 2rem;
  }

  .hero h1{
    font-size:3.5rem;
  }

  .intro{
    grid-template-columns:1fr;
  }

  .service-grid{
    grid-template-columns:1fr;
  }

  .intro h2,
  .service-copy h2,
  .mesh-heading h2,
  .cta h2{
    font-size:2.4rem;
  }

}

@media(max-width:700px){

  .mesh-content{
    padding:1.7rem;
  }

  .mesh-content h3{
    font-size:1.6rem;
  }

}

@media(max-width:600px){

  .hero h1{
    font-size:2.7rem;
  }

  .services-display{
    padding:1.3rem;
  }

  .service-image img{
    height:260px;
  }

}
</style>
