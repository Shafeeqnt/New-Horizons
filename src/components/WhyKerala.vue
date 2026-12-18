<template>
  <section id="why-kerala" class="section section-dark bg-section">
    <div class="bg-overlay"></div>

    <div class="container content-wrapper">
      <!-- Header -->
      <div class="section-header">
        <span class="subtitle">Why Choose Us</span>
        <h2>Discover <span class="text-gradient">Kerala</span></h2>
        <p class="text-muted">
          God's Own Country, where 5000 years of Ayurvedic wisdom meet internationally
          accredited modern medicine.
        </p>
      </div>

      <!-- Two healing pillars -->
      <div class="pillars">
        <article
          v-for="pillar in pillars"
          :key="pillar.title"
          class="pillar"
          :class="`pillar--${pillar.tone}`"
        >
          <div class="pillar-media">
            <img :src="pillar.image" :alt="pillar.title" loading="lazy" />
            <span class="pillar-tag">{{ pillar.tag }}</span>
            <div class="pillar-stats">
              <div v-for="stat in pillar.stats" :key="stat.label" class="pillar-stat">
                <strong>{{ stat.value }}</strong>
                <span>{{ stat.label }}</span>
              </div>
            </div>
          </div>

          <div class="pillar-body">
            <h3 class="pillar-title">{{ pillar.title }}</h3>
            <p class="pillar-desc">{{ pillar.description }}</p>
            <ul class="pillar-list">
              <li v-for="point in pillar.points" :key="point">{{ point }}</li>
            </ul>
          </div>
        </article>

        <div class="pillars-join" aria-hidden="true">+</div>
      </div>

      <!-- Patient advantages -->
      <div class="advantages">
        <div v-for="item in advantages" :key="item.title" class="advantage">
          <span class="advantage-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8"
                 stroke-linecap="round" stroke-linejoin="round">
              <path v-for="(d, i) in item.icon" :key="i" :d="d" />
            </svg>
          </span>
          <div>
            <h4 class="advantage-title">{{ item.title }}</h4>
            <p class="advantage-desc">{{ item.description }}</p>
          </div>
        </div>
      </div>

      <!-- CTA -->
      <div class="kerala-cta">
        <div>
          <h4 class="cta-title">Experience the Kerala Advantage</h4>
          <p class="cta-text">
            Combine Ayurvedic rejuvenation with advanced medical treatment, and recover in paradise.
          </p>
        </div>
        <a href="#packages" class="cta-button">
          Explore Our Packages <span class="button-arrow">→</span>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup>
import modernHealthcareImg from '../assets/images/modern healt care.jpg'
import ayurvedaImg from '../assets/images/aurveda care2.jpg'

const pillars = [
  {
    tone: 'ayurveda',
    tag: 'Ancient Wisdom',
    title: 'Authentic Ayurveda',
    image: ayurvedaImg,
    stats: [
      { value: '5000+', label: 'Years Old' },
      { value: '100%', label: 'Natural' }
    ],
    description:
      'Kerala is the birthplace of authentic Ayurveda: holistic, time-tested therapies that treat the root cause, not just the symptoms.',
    points: [
      'Natural healing, no side effects',
      'Effective for chronic diseases',
      'Detox, immunity & rejuvenation',
      'Mind-body balance & wellness',
      'Personalized treatment protocols',
      'Boosts longevity'
    ]
  },
  {
    tone: 'healthcare',
    tag: 'Modern Science',
    title: 'World-Class Healthcare',
    image: modernHealthcareImg,
    stats: [
      { value: '100%', label: 'Certified' },
      { value: 'Up to 60%', label: 'Cost Savings' }
    ],
    description:
      'Internationally accredited hospitals with cutting-edge technology and globally trained specialists, at a fraction of Western costs.',
    points: [
      'JCI & NABH accredited hospitals',
      'Internationally trained specialists',
      'State-of-the-art technology',
      'Advanced surgical procedures',
      'Comprehensive diagnostics',
      'Ethical, transparent care'
    ]
  }
]

const advantages = [
  {
    title: 'Affordable Excellence',
    description: 'Up to 60% lower cost than Western countries, with transparent pricing.',
    icon: ['M12 2v20', 'M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6']
  },
  {
    title: 'Specialized Treatments',
    description: 'Dental, cardiac, oncology, neurology, orthopedics and fertility care.',
    icon: ['M22 12h-4l-3 9L9 3l-3 9H2']
  },
  {
    title: 'Scenic Recovery',
    description: 'Beaches, hill stations and wellness resorts for stress-free recuperation.',
    icon: ['M3 20h18', 'M5 20l5-9 4 6 2-3 3 6', 'M17 4a2 2 0 1 0 0 4a2 2 0 1 0 0-4']
  },
  {
    title: 'Seamless Experience',
    description: 'English-speaking staff and medical visa support for international patients.',
    icon: ['M12 2a10 10 0 1 0 0 20a10 10 0 1 0 0-20', 'M2 12h20', 'M12 2a15 15 0 0 1 0 20a15 15 0 0 1 0-20']
  }
]
</script>

<style scoped>
/* ===== Background ===== */
.bg-section {
  position: relative;
  background-image: url('../assets/images/yoga6.jpg');
  background-size: cover;
  background-position: center;
}

.bg-overlay {
  position: absolute;
  inset: 0;
  z-index: 0;
  background: linear-gradient(
    135deg,
    rgba(9, 18, 16, 0.94) 0%,
    rgba(11, 138, 111, 0.6) 50%,
    rgba(9, 18, 16, 0.94) 100%
  );
}

.content-wrapper {
  position: relative;
  z-index: 1;
}

.section-header .text-muted {
  color: rgba(255, 255, 255, 0.78);
  max-width: 640px;
  margin-left: auto;
  margin-right: auto;
}

/* ===== Pillars ===== */
.pillars {
  position: relative;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1.75rem;
  margin-bottom: 2.5rem;
}

.pillar {
  display: flex;
  flex-direction: column;
  background: rgba(255, 255, 255, 0.06);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-radius: var(--radius-lg);
  overflow: hidden;
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  transition: border-color var(--transition-base), transform var(--transition-base);
}

.pillar:hover {
  transform: translateY(-4px);
  border-color: rgba(255, 255, 255, 0.24);
}

.pillar-media {
  position: relative;
  height: 190px;
  overflow: hidden;
}

.pillar-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.6s ease;
}

.pillar:hover .pillar-media img {
  transform: scale(1.05);
}

.pillar-media::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgba(6, 14, 12, 0.85) 0%, transparent 60%);
}

.pillar-tag {
  position: absolute;
  top: 1rem;
  left: 1rem;
  z-index: 1;
  padding: 0.35rem 0.9rem;
  border-radius: 999px;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.pillar--ayurveda .pillar-tag {
  background: #f4c97a;
  color: #1c2d2a;
}

.pillar--healthcare .pillar-tag {
  background: #4fbdb0;
  color: #fff;
}

.pillar-stats {
  position: absolute;
  left: 1.25rem;
  bottom: 1rem;
  z-index: 1;
  display: flex;
  gap: 1.75rem;
}

.pillar-stat {
  display: flex;
  flex-direction: column;
  line-height: 1.1;
}

.pillar-stat strong {
  font-size: 1.35rem;
  color: #fff;
}

.pillar--ayurveda .pillar-stat strong {
  color: #f4c97a;
}

.pillar--healthcare .pillar-stat strong {
  color: #7fe0d4;
}

.pillar-stat span {
  font-size: 0.68rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: rgba(255, 255, 255, 0.8);
}

.pillar-body {
  padding: 1.5rem 1.75rem 1.75rem;
}

.pillar-title {
  font-size: 1.4rem;
  color: var(--color-white);
  margin-bottom: 0.5rem;
}

.pillar-desc {
  font-size: 0.92rem;
  line-height: 1.65;
  color: rgba(255, 255, 255, 0.78);
  margin-bottom: 1.1rem;
}

.pillar-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.55rem 1.25rem;
}

.pillar-list li {
  position: relative;
  padding-left: 1.4rem;
  font-size: 0.86rem;
  line-height: 1.4;
  color: rgba(255, 255, 255, 0.9);
}

.pillar-list li::before {
  content: '';
  position: absolute;
  left: 0;
  top: 0.2em;
  width: 0.85rem;
  height: 0.85rem;
  border-radius: 50%;
  background:
    url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 16 16'%3E%3Cpath d='M4 8.5l2.5 2.5L12 5.5' fill='none' stroke='%231c2d2a' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E")
    center / 80% no-repeat;
}

.pillar--ayurveda .pillar-list li::before {
  background-color: #f4c97a;
}

.pillar--healthcare .pillar-list li::before {
  background-color: #7fe0d4;
}

.pillars-join {
  position: absolute;
  top: 190px;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 2;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 1.6rem;
  font-weight: 700;
  color: #1f7a6b;
  background: linear-gradient(135deg, #f4c97a, #ffe2b3);
  box-shadow: 0 0 0 6px rgba(9, 18, 16, 0.6), 0 8px 20px rgba(0, 0, 0, 0.3);
}

/* ===== Advantages ===== */
.advantages {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  border-top: 1px solid rgba(255, 255, 255, 0.12);
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
  margin-bottom: 2.5rem;
}

.advantage {
  display: flex;
  gap: 0.9rem;
  align-items: flex-start;
  padding: 1.5rem 1.25rem;
}

.advantage + .advantage {
  border-left: 1px solid rgba(255, 255, 255, 0.12);
}

.advantage-icon {
  flex-shrink: 0;
  width: 40px;
  height: 40px;
  border-radius: 12px;
  display: grid;
  place-items: center;
  color: #f4c97a;
  background: rgba(244, 201, 122, 0.12);
  border: 1px solid rgba(244, 201, 122, 0.25);
}

.advantage-icon svg {
  width: 20px;
  height: 20px;
}

.advantage-title {
  font-size: 0.98rem;
  color: var(--color-white);
  margin-bottom: 0.3rem;
}

.advantage-desc {
  font-size: 0.83rem;
  line-height: 1.55;
  color: rgba(255, 255, 255, 0.72);
  margin: 0;
}

/* ===== CTA ===== */
.kerala-cta {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  padding: 1.75rem 2.25rem;
  border-radius: var(--radius-lg);
  background: linear-gradient(135deg, #1f7a6b, #4fbdb0);
}

.cta-title {
  font-size: 1.35rem;
  color: #fff;
  margin-bottom: 0.25rem;
}

.cta-text {
  font-size: 0.95rem;
  color: rgba(255, 255, 255, 0.9);
  margin: 0;
}

.cta-button {
  flex-shrink: 0;
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.85rem 1.75rem;
  border-radius: 999px;
  font-weight: 600;
  text-decoration: none;
  color: #1c2d2a;
  background: linear-gradient(135deg, #f4c97a, #ffe2b3);
  box-shadow: 0 8px 22px rgba(244, 201, 122, 0.35);
  transition: transform var(--transition-base), box-shadow var(--transition-base);
}

.cta-button:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 30px rgba(244, 201, 122, 0.5);
}

.button-arrow {
  transition: transform var(--transition-base);
}

.cta-button:hover .button-arrow {
  transform: translateX(4px);
}

/* ===== Responsive ===== */
@media (max-width: 1100px) {
  .advantages {
    grid-template-columns: repeat(2, 1fr);
  }

  .advantage:nth-child(3) {
    border-left: none;
  }

  .advantage:nth-child(n + 3) {
    border-top: 1px solid rgba(255, 255, 255, 0.12);
  }
}

@media (max-width: 900px) {
  .pillars {
    grid-template-columns: 1fr;
  }

  .pillars-join {
    display: none;
  }

  .kerala-cta {
    flex-direction: column;
    text-align: center;
  }
}

@media (max-width: 560px) {
  .pillar-media {
    height: 160px;
  }

  .pillar-body {
    padding: 1.25rem;
  }

  .pillar-list {
    grid-template-columns: 1fr;
  }

  .advantages {
    grid-template-columns: 1fr;
  }

  .advantage + .advantage {
    border-left: none;
    border-top: 1px solid rgba(255, 255, 255, 0.12);
  }

  .advantage {
    padding: 1.1rem 0.25rem;
  }

  .kerala-cta {
    padding: 1.5rem 1.25rem;
  }
}
</style>
