<template>
  <section class="our-story">
    <div class="story-container">
      <!-- Section Header -->
      <div class="story-header">
        <span class="story-badge">Our Journey</span>
        <h2 class="story-title">
          Where <span class="text-gradient">Passion</span> Meets <span class="text-gradient">Purpose</span>
        </h2>
        <p class="story-intro">
          Two founders, one from global tourism and one from health tech, united to bring
          Kerala's ancient wisdom and modern healthcare excellence to the world.
        </p>
      </div>

      <!-- Founders Section -->
      <div class="founders-grid">
        <!-- Founder 1: Tourism Consultant -->
        <div class="founder-card" data-founder="1">
          <div class="founder-image-wrapper">
            <div class="image-glow"></div>
            <div class="founder-image founder-1">
              <img :src="explorerImage" alt="The Explorer" class="founder-photo" />
            </div>
            <div class="founder-badge">Tourism Expert</div>
          </div>
          <div class="founder-content">
            <h3 class="founder-name">The Explorer</h3>
            <p class="founder-role">Global Tourism Consultant</p>
            <div class="founder-stats">
              <div class="stat-item">
                <span class="stat-value">20+</span>
                <span class="stat-label">Countries Visited</span>
              </div>
              <div class="stat-item">
                <span class="stat-value">7+</span>
                <span class="stat-label">Years Experience</span>
              </div>
            </div>
            <p class="founder-story">
              Having traversed the globe and witnessed diverse healing traditions, 
              discovered Kerala's unparalleled potential to blend wellness, culture, 
              and authentic experiences into transformative journeys.
            </p>
          </div>
        </div>

        <!-- Connection Element -->
        <div class="connection-element">
          <div class="connection-line"></div>
          <div class="connection-icon">
            <span class="icon-heart">❤️</span>
            <span class="icon-text">United Vision</span>
          </div>
          <div class="connection-line"></div>
        </div>

        <!-- Founder 2: Healthcare Professional -->
        <div class="founder-card" data-founder="2">
          <div class="founder-image-wrapper">
            <div class="image-glow"></div>
            <div class="founder-image founder-2">
              <img :src="healerImage" alt="The Strategist" class="founder-photo" />
            </div>
            <div class="founder-badge">Health Tech Engineer</div>
          </div>
          <div class="founder-content">
            <h3 class="founder-name">The Strategist</h3>
            <p class="founder-role">Health Tech Specialist</p>
            <div class="founder-stats">
              <div class="stat-item">
                <span class="stat-value">1000+</span>
                <span class="stat-label">Lives Transformed</span>
              </div>
              <div class="stat-item">
                <span class="stat-value">20+</span>
                <span class="stat-label">Partner Hospitals</span>
              </div>
            </div>
            <p class="founder-story">
              With deep roots in Kerala's healthcare ecosystem and a passion for 
              holistic healing, bridges the gap between traditional Ayurveda and 
              modern medicine to create comprehensive wellness solutions.
            </p>
          </div>
        </div>
      </div>

      <!-- Medical Interpreter -->
      <div class="interpreter-card">
        <div class="interpreter-profile">
          <div class="interpreter-avatar">
            <img :src="interpreter.portrait" :alt="interpreter.name || 'Medical Interpreter'" />
          </div>
          <div>
            <span class="interpreter-label">For International Patients</span>
            <h3 class="interpreter-name">{{ interpreter.name || 'Your Medical Interpreter' }}</h3>
            <p class="interpreter-role">Medical Interpreter &amp; Patient Liaison</p>
          </div>
        </div>

        <div class="interpreter-about">
          <p>
            From the first consultation to discharge, our dedicated medical interpreter stays
            by your side, so nothing is lost in translation between you, your doctors and your
            care team.
          </p>
          <ul class="interpreter-points">
            <li>Doctor consultations &amp; diagnosis explained clearly</li>
            <li>Treatment plans, consent &amp; reports in your language</li>
            <li>Hospital coordination and day-to-day support</li>
          </ul>
        </div>

        <figure class="interpreter-photo">
          <img :src="interpreter.actionPhoto" alt="Our medical interpreter assisting an international client" loading="lazy" />
        </figure>
      </div>

      <!-- Orthopaedic Specialists -->
      <div class="experts">
        <div class="experts-head">
          <div>
            <span class="experts-label">Our Medical Experts</span>
            <h3 class="experts-title">Orthopaedic Specialists</h3>
          </div>
          <p class="experts-affiliation">ABC Orthopaedic Hospital</p>
        </div>

        <div class="experts-grid">
          <article v-for="doc in doctors" :key="doc.name" class="doctor-card">
            <div class="doctor-top">
              <div class="doctor-avatar">
                <img :src="doc.photo" :alt="doc.name" loading="lazy" />
              </div>
              <div>
                <h4 class="doctor-name">{{ doc.name }}</h4>
                <span v-if="doc.position" class="doctor-position">{{ doc.position }}</span>
                <p class="doctor-quals">{{ doc.qualifications }}</p>
              </div>
            </div>
            <p class="doctor-role">{{ doc.role }}</p>
            <p v-if="doc.note" class="doctor-note">{{ doc.note }}</p>
          </article>
        </div>
      </div>

      <!-- Mission Statement -->
      <div class="mission-statement">
        <div class="mission-main">
          <span class="mission-label">Our Shared Mission</span>
          <p class="mission-text">
            We created Cure Kerala to make healing a superpower accessible to all, combining
            world-class medical expertise, authentic Ayurveda and the serene beauty of Kerala
            to heal the body, calm the mind and rejuvenate the spirit.
          </p>
        </div>
        <ul class="mission-values">
          <li><span class="value-icon">🌿</span> Authentic Healing</li>
          <li><span class="value-icon">🤝</span> Trusted Partnership</li>
          <li><span class="value-icon">💫</span> Transformative Care</li>
        </ul>
      </div>
    </div>

    <!-- Decorative Elements -->
    <div class="story-decorations">
      <div class="deco-circle deco-1"></div>
      <div class="deco-circle deco-2"></div>
      <div class="deco-circle deco-3"></div>
    </div>
  </section>
</template>

<script setup>
import explorerImage from '../assets/PHOTO-2026-08-16-17-03-47 (1).jpg'
import healerImage from '../assets/PHOTO-2026-08-16-17-03-47.jpg'
import interpreterPortrait from '../assets/Experts/4fb37ea7-cbda-4971-8306-bb2b326d8127.JPG'
import interpreterAction from '../assets/Experts/8b119957-162f-485c-8b0c-45cd4e0fba3c.JPG'

import drHabeebPhoto from '../assets/Experts/c6bc2682-8ecd-41c5-a515-71557fef1850.JPG'
import drIbrahimPhoto from '../assets/Experts/836bbfc4-8e88-4fa5-ad50-fb8e7a3f0b15.JPG'
import drUmmerPhoto from '../assets/Experts/53e1208a-270a-43a6-8c58-1b61470e64cf.JPG'

const doctors = [
  {
    name: 'Dr. Habeeb Rahman',
    position: 'Medical Director',
    qualifications: 'D Ortho',
    role: 'Senior Consultant, Joint Replacement, Arthroscopic & Trauma Surgeon',
    photo: drHabeebPhoto
  },
  {
    name: 'Dr. Mohamed Ibrahim',
    qualifications: 'D Ortho, MS Ortho, DNB Ortho, MCh Ortho (USAIM)',
    role: 'Senior Consultant, Trauma & Joint Replacement Surgeon',
    photo: drIbrahimPhoto
  },
  {
    name: 'Dr. Ummer PK',
    qualifications: 'MBBS, D Ortho',
    role: 'Consultant Trauma, Arthroscopic & Joint Replacement Surgeon',
    photo: drUmmerPhoto
  }
]

// Fill in the interpreter's name
const interpreter = {
  name: '',
  portrait: interpreterPortrait,
  actionPhoto: interpreterAction
}
</script>

<style scoped>
.our-story {
  position: relative;
  padding: 6rem 2rem;
  background: linear-gradient(180deg, 
    #f8f9fa 0%, 
    #ffffff 50%, 
    #f0f7f6 100%
  );
  overflow: hidden;
}

.story-container {
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}

/* Header Styles */
.story-header {
  text-align: center;
  margin-bottom: 3.5rem;
}

.story-badge {
  display: inline-block;
  background: linear-gradient(135deg, #1f7a6b, #4fbdb0);
  color: white;
  padding: 0.6rem 1.8rem;
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  margin-bottom: 1.5rem;
  box-shadow: 0 4px 15px rgba(31, 122, 107, 0.3);
}

.story-title {
  font-size: clamp(2.5rem, 4vw, 3.5rem);
  font-weight: 700;
  color: #1c2d2a;
  margin-bottom: 1.5rem;
  line-height: 1.2;
}

.text-gradient {
  background: linear-gradient(120deg, #1f7a6b, #4fbdb0, #f4c97a);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.story-intro {
  font-size: 1.15rem;
  color: #5a6c6a;
  max-width: 800px;
  margin: 0 auto;
  line-height: 1.7;
}

/* Founders Grid */
.founders-grid {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  gap: 3rem;
  align-items: center;
  margin-bottom: 3rem;
}

.founder-card {
  background: white;
  border-radius: 24px;
  padding: 2.5rem;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.08);
  transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.founder-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #1f7a6b, #4fbdb0, #f4c97a);
  transform: scaleX(0);
  transition: transform 0.4s ease;
}

.founder-card:hover::before {
  transform: scaleX(1);
}

.founder-card:hover {
  transform: translateY(-8px);
  box-shadow: 0 20px 60px rgba(31, 122, 107, 0.15);
}

/* Founder Image */
.founder-image-wrapper {
  position: relative;
  margin-bottom: 2rem;
}

.founder-image {
  width: 200px;
  height: 200px;
  margin: 0 auto;
  border-radius: 50%;
  overflow: hidden;
  position: relative;
  border: 4px solid #f4c97a;
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.12);
}

.founder-photo {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.image-glow {
  position: absolute;
  inset: -20px;
  background: radial-gradient(circle, rgba(79, 189, 176, 0.3), transparent);
  z-index: -1;
  animation: pulse 3s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 0.5; transform: scale(1); }
  50% { opacity: 0.8; transform: scale(1.1); }
}

.founder-badge {
  position: absolute;
  bottom: -10px;
  left: 50%;
  transform: translateX(-50%);
  background: linear-gradient(135deg, #f4c97a, #ffe2b3);
  color: #1c2d2a;
  padding: 0.5rem 1.5rem;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  box-shadow: 0 4px 15px rgba(244, 201, 122, 0.4);
  white-space: nowrap;
}

/* Founder Content */
.founder-content {
  text-align: center;
}

.founder-name {
  font-size: 1.8rem;
  font-weight: 700;
  color: #1c2d2a;
  margin-bottom: 0.5rem;
}

.founder-role {
  font-size: 1rem;
  color: #1f7a6b;
  font-weight: 600;
  margin-bottom: 1.5rem;
}

.founder-stats {
  display: flex;
  gap: 2rem;
  justify-content: center;
  margin-bottom: 1.5rem;
  padding: 1.5rem 0;
  border-top: 1px solid #e0e0e0;
  border-bottom: 1px solid #e0e0e0;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-value {
  font-size: 1.8rem;
  font-weight: 700;
  color: #1f7a6b;
  line-height: 1;
  margin-bottom: 0.3rem;
}

.stat-label {
  font-size: 0.8rem;
  color: #5a6c6a;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.founder-story {
  font-size: 0.95rem;
  color: #5a6c6a;
  line-height: 1.7;
  text-align: left;
}

/* Connection Element */
.connection-element {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
  padding: 0 1rem;
}

.connection-line {
  width: 2px;
  height: 60px;
  background: linear-gradient(180deg, transparent, #4fbdb0, transparent);
}

.connection-icon {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.5rem;
  background: white;
  padding: 1.5rem;
  border-radius: 50%;
  box-shadow: 0 8px 25px rgba(31, 122, 107, 0.2);
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

.icon-heart {
  font-size: 2.5rem;
  animation: heartbeat 2s ease-in-out infinite;
}

@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  25% { transform: scale(1.1); }
  50% { transform: scale(1); }
}

.icon-text {
  font-size: 0.7rem;
  font-weight: 600;
  color: #1f7a6b;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  white-space: nowrap;
}

/* Orthopaedic Specialists */
.experts {
  margin-bottom: 2rem;
}

.experts-head {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 1rem;
  margin-bottom: 1.25rem;
  padding-bottom: 0.9rem;
  border-bottom: 1px solid rgba(31, 122, 107, 0.15);
}

.experts-label {
  display: inline-block;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: #1f7a6b;
  margin-bottom: 0.25rem;
}

.experts-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: #1c2d2a;
  margin: 0;
}

.experts-affiliation {
  margin: 0;
  font-size: 0.85rem;
  font-weight: 600;
  color: #5a6c6a;
}

.experts-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.25rem;
}

.doctor-card {
  background: white;
  border-radius: 20px;
  padding: 1.5rem;
  border: 1px solid rgba(31, 122, 107, 0.1);
  box-shadow: 0 8px 30px rgba(0, 0, 0, 0.06);
  transition: transform var(--transition-base), box-shadow var(--transition-base);
}

.doctor-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 16px 40px rgba(31, 122, 107, 0.14);
}

.doctor-top {
  display: flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1rem;
}

.doctor-avatar {
  flex-shrink: 0;
  width: 84px;
  height: 84px;
  border-radius: 50%;
  overflow: hidden;
  border: 3px solid #f4c97a;
  background: #eef6f4;
}

.doctor-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 20%;
}

.doctor-name {
  font-size: 1.1rem;
  font-weight: 700;
  color: #1c2d2a;
  margin: 0 0 0.25rem;
}

.doctor-position {
  display: inline-block;
  padding: 0.15rem 0.6rem;
  margin-bottom: 0.35rem;
  border-radius: 999px;
  font-size: 0.68rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.06em;
  color: #1c2d2a;
  background: linear-gradient(135deg, #f4c97a, #ffe2b3);
}

.doctor-quals {
  font-size: 0.78rem;
  font-weight: 600;
  color: #1f7a6b;
  line-height: 1.45;
  margin: 0;
}

.doctor-role {
  font-size: 0.88rem;
  line-height: 1.55;
  color: #1c2d2a;
  margin: 0;
  padding-top: 0.9rem;
  border-top: 1px dashed rgba(31, 122, 107, 0.2);
}

.doctor-note {
  font-size: 0.88rem;
  line-height: 1.55;
  color: #1c2d2a;
  margin: 0.2rem 0 0;
}

/* Medical Interpreter */
.interpreter-card {
  display: grid;
  grid-template-columns: 1.05fr 1.2fr 0.75fr;
  gap: 2.25rem;
  align-items: center;
  background: white;
  border-radius: 24px;
  padding: 2rem 2.25rem;
  margin-bottom: 2rem;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.07);
  border: 1px solid rgba(31, 122, 107, 0.1);
}

.interpreter-profile {
  display: flex;
  align-items: center;
  gap: 1.25rem;
}

.interpreter-avatar {
  flex-shrink: 0;
  width: 112px;
  height: 112px;
  border-radius: 50%;
  overflow: hidden;
  border: 3px solid #f4c97a;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.12);
}

.interpreter-avatar img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: scale(1.08); /* hides the source image's dark corners */
}

.interpreter-label {
  display: inline-block;
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.12em;
  color: #1f7a6b;
  margin-bottom: 0.35rem;
}

.interpreter-name {
  font-size: 1.35rem;
  font-weight: 700;
  color: #1c2d2a;
  margin-bottom: 0.15rem;
}

.interpreter-role {
  font-size: 0.88rem;
  color: #5a6c6a;
  margin-bottom: 0;
}

.interpreter-about p {
  font-size: 0.95rem;
  line-height: 1.65;
  color: #5a6c6a;
  margin-bottom: 0.9rem;
}

.interpreter-points {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 0.45rem;
}

.interpreter-points li {
  position: relative;
  padding-left: 1.35rem;
  font-size: 0.88rem;
  color: #1c2d2a;
}

.interpreter-points li::before {
  content: '✓';
  position: absolute;
  left: 0;
  font-weight: 700;
  color: #1f7a6b;
}

.interpreter-photo {
  margin: 0;
  height: 230px;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.12);
}

.interpreter-photo img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center 45%;
}

/* Mission Statement */
.mission-statement {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 2.5rem;
  align-items: center;
  background: linear-gradient(135deg, #1f7a6b, #4fbdb0);
  border-radius: 24px;
  padding: 2.25rem 2.75rem;
  color: white;
  box-shadow: 0 15px 40px rgba(31, 122, 107, 0.2);
}

.mission-label {
  display: inline-block;
  font-size: 0.78rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  color: #ffe2b3;
  margin-bottom: 0.6rem;
}

.mission-text {
  font-size: 1.05rem;
  line-height: 1.7;
  margin: 0;
  max-width: 720px;
  opacity: 0.95;
}

.mission-values {
  list-style: none;
  margin: 0;
  padding: 0 0 0 2.5rem;
  border-left: 1px solid rgba(255, 255, 255, 0.3);
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}

.mission-values li {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  font-size: 0.95rem;
  font-weight: 600;
  white-space: nowrap;
}

.value-icon {
  width: 34px;
  height: 34px;
  display: grid;
  place-items: center;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.16);
  font-size: 1.05rem;
}

/* Decorative Elements */
.story-decorations {
  position: absolute;
  inset: 0;
  pointer-events: none;
  overflow: hidden;
}

.deco-circle {
  position: absolute;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(79, 189, 176, 0.1), transparent);
}

.deco-1 {
  width: 400px;
  height: 400px;
  top: -200px;
  left: -100px;
  animation: float 15s ease-in-out infinite;
}

.deco-2 {
  width: 300px;
  height: 300px;
  bottom: -150px;
  right: -50px;
  animation: float 12s ease-in-out infinite reverse;
}

.deco-3 {
  width: 250px;
  height: 250px;
  top: 50%;
  right: 10%;
  animation: float 18s ease-in-out infinite;
}

/* Responsive Design */
@media (max-width: 1024px) {
  .founders-grid {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .connection-element {
    flex-direction: row;
  }

  .connection-line {
    width: 60px;
    height: 2px;
    background: linear-gradient(90deg, transparent, #4fbdb0, transparent);
  }

  .founder-stats {
    gap: 1.5rem;
  }

  .experts-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .doctor-card:last-child:nth-child(odd) {
    grid-column: span 2;
  }

  .interpreter-card {
    grid-template-columns: 1fr 1fr;
  }

  .interpreter-photo {
    grid-column: 2;
    grid-row: 1 / span 2;
    height: 100%;
    min-height: 260px;
  }
}

@media (max-width: 680px) {
  .experts-grid {
    grid-template-columns: 1fr;
  }

  .doctor-card:last-child:nth-child(odd) {
    grid-column: auto;
  }

  .experts-head {
    flex-direction: column;
    align-items: flex-start;
  }

  .interpreter-card {
    grid-template-columns: 1fr;
    padding: 1.5rem;
    gap: 1.5rem;
  }

  .interpreter-photo {
    grid-column: auto;
    grid-row: auto;
    height: 240px;
    min-height: 0;
  }
}

@media (max-width: 420px) {
  .interpreter-profile {
    flex-direction: column;
    text-align: center;
  }
}

@media (max-width: 768px) {
  .our-story {
    padding: 5rem 1.5rem;
  }

  .story-header {
    margin-bottom: 3rem;
  }

  .founder-card {
    padding: 2rem 1.5rem;
  }

  .founder-image {
    width: 160px;
    height: 160px;
  }

  .placeholder-icon {
    font-size: 4rem;
  }

  .mission-statement {
    grid-template-columns: 1fr;
    gap: 1.5rem;
    padding: 2rem 1.75rem;
  }

  .mission-values {
    flex-direction: row;
    flex-wrap: wrap;
    gap: 0.75rem 1.5rem;
    padding: 1.25rem 0 0;
    border-left: none;
    border-top: 1px solid rgba(255, 255, 255, 0.3);
  }
}

@media (max-width: 480px) {
  .our-story {
    padding: 4rem 1rem;
  }

  .founder-card {
    padding: 1.5rem 1.25rem;
  }

  .founder-image {
    width: 130px;
    height: 130px;
  }

  .placeholder-icon {
    font-size: 3.5rem;
  }

  .founder-name {
    font-size: 1.5rem;
  }

  .founder-stats {
    gap: 1rem;
  }

  .stat-value {
    font-size: 1.4rem;
  }

  .mission-statement {
    padding: 1.75rem 1.25rem;
  }

  .mission-text {
    font-size: 0.98rem;
  }

  .mission-values {
    flex-direction: column;
  }
}
</style>
