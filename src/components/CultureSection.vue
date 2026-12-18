<template>
  <section id="culture" class="section culture-discover-section">
    <div class="container">
      <div class="heritage-panel">
        <!-- Left: intro + action -->
        <div class="heritage-intro">
          <span class="heritage-label">Culture &amp; Cuisine</span>
          <h2 class="heritage-title">Kerala's <span class="text-gradient">Rich Heritage</span></h2>
          <p class="heritage-subtitle">
            Ancient art forms, colourful festivals, warm hospitality and spice-rich cuisine:
            a cultural experience woven into every healing journey.
          </p>
          <button type="button" class="heritage-btn" @click="openModal">
            Explore Culture &amp; Cuisine <span class="heritage-btn-arrow">→</span>
          </button>
        </div>

        <!-- Right: heritage highlights -->
        <div class="heritage-stage">
          <ul class="heritage-grid">
            <li
              v-for="(item, i) in heritageItems"
              :key="item.label"
              class="heritage-tile"
              :class="`tone-${item.tone}`"
              :style="{ '--delay': `${i * 0.35}s` }"
              @mousemove="tilt"
              @mouseleave="resetTilt"
            >
              <div class="tile-card">
                <span class="tile-shine"></span>
                <span class="tile-gem">
                  <svg class="tile-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor"
                       stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                    <path v-for="(d, k) in icons[item.icon]" :key="k" :d="d" />
                  </svg>
                </span>
                <span class="tile-name">{{ item.label }}</span>
                <span class="tile-tag">{{ item.tag }}</span>
              </div>
            </li>
          </ul>
        </div>
      </div>

      <!-- Impressive Popup Modal -->
      <Transition name="modal">
        <div v-if="isModalOpen" class="modal-overlay" @click="closeModal">
          <div class="modal-container" @click.stop>
            <button class="modal-close" @click="closeModal">
              <span>✕</span>
            </button>
            
            <div class="modal-content">
              <div class="culture-content">
                <div class="culture-text">
                  <span class="subtitle">Rich Heritage</span>
                  <h2>Kerala's Vibrant <span class="text-gradient">Culture</span></h2>
                  <p>Kerala's culture is a vibrant blend of art, festivals, and warm hospitality. Experience ancient art forms, colorful celebrations, and a unique cultural tapestry woven over millennia.</p>
                  
                  <div class="culture-highlights">
                    <div class="culture-item" v-for="(item, index) in cultureItems" :key="index" :style="{ animationDelay: `${index * 0.1}s` }">
                      <span class="culture-icon">
                        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.7"
                             stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                          <path v-for="(d, k) in icons[item.icon]" :key="k" :d="d" />
                        </svg>
                      </span>
                      <div>
                        <h4>{{ item.title }}</h4>
                        <p>{{ item.description }}</p>
                      </div>
                    </div>
                  </div>
                </div>
                
                <div class="culture-food">
                  <div class="food-card">
                    <div class="food-badge">Bon Appétit</div>
                    <h3>Kerala <span class="text-accent">Cuisine</span></h3>
                    <p class="food-intro">Spices are the soul of cuisine, infusing every dish with rich aromatic flavors</p>
                    <div class="food-items">
                      <div class="food-item" v-for="(food, index) in foodItems" :key="index" :style="{ animationDelay: `${index * 0.08}s` }">
                        {{ food }}
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </Transition>
    </div>
  </section>
</template>

<script setup>
import { ref } from 'vue'

const isModalOpen = ref(false)

// Line icons (24×24 SVG paths) in place of emoji
const icons = {
  mask: [
    'M5 4h14v7a7 7 0 0 1-14 0V4z',
    'M8.5 9.5c.6-.6 1.4-.6 2 0',
    'M13.5 9.5c.6-.6 1.4-.6 2 0',
    'M9 14.5c1.7 1.4 4.3 1.4 6 0',
    'M12 1.5v2.5'
  ],
  boat: [
    'M3 13h18l-2.5 4h-13L3 13z',
    'M6 13V9.5L12 7l6 2.5V13',
    'M2 21c1.7 0 1.7-1 3.3-1s1.7 1 3.4 1 1.7-1 3.3-1 1.7 1 3.3 1 1.7-1 3.4-1 1.6 1 3.3 1'
  ],
  leaf: [
    'M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10z',
    'M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12'
  ],
  flower: [
    'M12 9a3 3 0 1 0 0 6a3 3 0 1 0 0-6',
    'M12 3a9 9 0 1 0 0 18a9 9 0 1 0 0-18',
    'M12 3v6', 'M12 15v6', 'M3 12h6', 'M15 12h6',
    'M5.6 5.6l4.3 4.3', 'M14.1 14.1l4.3 4.3', 'M18.4 5.6l-4.3 4.3', 'M9.9 14.1l-4.3 4.3'
  ],
  lamp: [
    'M12 2.5c1.4 1.6 1.4 3 0 4.3-1.4-1.3-1.4-2.7 0-4.3z',
    'M5.5 9h13l-1.8 3.2H7.3L5.5 9z',
    'M12 12.2v5.8',
    'M8 21.5h8l-1-3.5H9l-1 3.5z'
  ],
  bowl: [
    'M3.5 12h17a8.5 8.5 0 0 1-17 0z',
    'M9 3.5c-1 1.4 1 2.6 0 4',
    'M12 2.5c-1 1.4 1 2.6 0 4',
    'M15 3.5c-1 1.4 1 2.6 0 4'
  ],
  heart: [
    'M19 14c1.49-1.46 3-3.21 3-5.5A5.5 5.5 0 0 0 16.5 3c-1.76 0-3 .5-4.5 2-1.5-1.5-2.74-2-4.5-2A5.5 5.5 0 0 0 2 8.5c0 2.3 1.5 4.05 3 5.5l7 7z'
  ]
}

const cultureItems = [
  { icon: 'mask', title: 'Ancient Art Forms', description: 'Kathakali, Mohiniyattam, and Theyyam performances' },
  { icon: 'flower', title: 'Vibrant Festivals', description: 'Onam, Eid, Christmas celebrated together' },
  { icon: 'leaf', title: 'Living Traditions', description: 'Ayurveda, spice cultivation, martial arts' },
  { icon: 'heart', title: 'Warm Hospitality', description: 'Harmonious blend of Hindu, Muslim, and Christian communities' }
]

const heritageItems = [
  { icon: 'mask', label: 'Kathakali', tag: 'Dance-drama', tone: 'gold' },
  { icon: 'boat', label: 'Backwaters', tag: 'Houseboat calm', tone: 'teal' },
  { icon: 'leaf', label: 'Ayurveda', tag: '5000-year healing', tone: 'green' },
  { icon: 'flower', label: 'Onam', tag: 'Harvest festival', tone: 'gold' },
  { icon: 'lamp', label: 'Festivals', tag: 'Temple traditions', tone: 'teal' },
  { icon: 'bowl', label: 'Sadya Feast', tag: 'Banana-leaf feast', tone: 'green' }
]

// 3D tilt that follows the pointer
const tilt = (e) => {
  const el = e.currentTarget
  const r = el.getBoundingClientRect()
  const x = (e.clientX - r.left) / r.width
  const y = (e.clientY - r.top) / r.height
  el.style.setProperty('--ry', `${(x - 0.5) * 22}deg`)
  el.style.setProperty('--rx', `${(0.5 - y) * 22}deg`)
  el.style.setProperty('--mx', `${x * 100}%`)
  el.style.setProperty('--my', `${y * 100}%`)
  el.classList.add('is-tilting')
}

const resetTilt = (e) => {
  const el = e.currentTarget
  el.style.setProperty('--ry', '0deg')
  el.style.setProperty('--rx', '0deg')
  el.classList.remove('is-tilting')
}

const foodItems = [
  'Beef curry, spicy chicken, mutton porotta',
  'Fish curry, prawns in coconut gravies',
  'Kerala Sadya vegetarian feast',
  'Kozhikode-style biryani',
  'Banana chips, cutlets, samosas',
  'Thalasseri chicken & mutton rolls'
]

const openModal = () => {
  isModalOpen.value = true
  document.body.style.overflow = 'hidden'
}

const closeModal = () => {
  isModalOpen.value = false
  document.body.style.overflow = ''
}

</script>

<style scoped>
.culture-discover-section {
  position: relative;
  overflow: hidden;
  padding: 4.5rem 2rem;
  background: linear-gradient(135deg, #0f1a18 0%, #12241f 55%, #0f1a18 100%);
}

.culture-discover-section::before {
  content: '';
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 15% 30%, rgba(79, 189, 176, 0.14) 0%, transparent 45%),
    radial-gradient(circle at 85% 70%, rgba(244, 201, 122, 0.12) 0%, transparent 45%);
  pointer-events: none;
}

.heritage-panel {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3rem;
  align-items: center;
}

.heritage-label {
  display: inline-block;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.14em;
  color: #f4c97a;
  margin-bottom: 0.6rem;
}

.heritage-title {
  font-size: clamp(1.9rem, 3.2vw, 2.6rem);
  font-weight: 700;
  color: #fff;
  line-height: 1.2;
  margin-bottom: 0.9rem;
}

.text-gradient {
  background: linear-gradient(120deg, #4fbdb0, #f4c97a);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.heritage-subtitle {
  font-size: 1rem;
  line-height: 1.7;
  color: rgba(255, 255, 255, 0.75);
  max-width: 520px;
  margin-bottom: 1.6rem;
}

.heritage-btn {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.85rem 1.75rem;
  border: none;
  border-radius: 999px;
  font-family: inherit;
  font-size: 0.95rem;
  font-weight: 600;
  color: #1c2d2a;
  background: linear-gradient(135deg, #f4c97a, #ffe2b3);
  box-shadow: 0 8px 22px rgba(244, 201, 122, 0.3);
  cursor: pointer;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.heritage-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 30px rgba(244, 201, 122, 0.45);
}

.heritage-btn-arrow {
  transition: transform 0.3s ease;
}

.heritage-btn:hover .heritage-btn-arrow {
  transform: translateX(4px);
}

/* ===== 3D Heritage Tiles ===== */
.heritage-stage {
  position: relative;
  perspective: 1100px;
}

/* soft glowing floor under the tiles */
.heritage-stage::before {
  content: '';
  position: absolute;
  left: 8%;
  right: 8%;
  bottom: -28px;
  height: 60px;
  background: radial-gradient(ellipse at center, rgba(79, 189, 176, 0.35), transparent 70%);
  filter: blur(18px);
  pointer-events: none;
}

.heritage-grid {
  list-style: none;
  margin: 0;
  padding: 0;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
  transform: rotateX(8deg) rotateY(-8deg);
  transform-style: preserve-3d;
}

.heritage-tile {
  --rx: 0deg;
  --ry: 0deg;
  --mx: 50%;
  --my: 50%;
  --accent: 79, 189, 176;
  transform-style: preserve-3d;
  animation: tile-bob 6s ease-in-out infinite;
  animation-delay: var(--delay);
}

.heritage-tile.tone-gold { --accent: 244, 201, 122; }
.heritage-tile.tone-teal { --accent: 79, 189, 176; }
.heritage-tile.tone-green { --accent: 134, 214, 120; }

@keyframes tile-bob {
  0%, 100% { transform: translateZ(0) translateY(0); }
  50% { transform: translateZ(14px) translateY(-6px); }
}

.heritage-tile.is-tilting {
  animation-play-state: paused;
}

.tile-card {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 0.35rem;
  padding: 1.35rem 0.75rem 1.15rem;
  border-radius: 18px;
  transform-style: preserve-3d;
  transform: rotateX(var(--rx)) rotateY(var(--ry));
  transition: transform 0.45s cubic-bezier(0.23, 1, 0.32, 1), box-shadow 0.45s ease, border-color 0.45s ease;
  background:
    linear-gradient(160deg, rgba(255, 255, 255, 0.12) 0%, rgba(255, 255, 255, 0.03) 55%),
    linear-gradient(160deg, rgba(var(--accent), 0.16), rgba(10, 22, 20, 0.6));
  border: 1px solid rgba(255, 255, 255, 0.14);
  box-shadow:
    0 1px 0 rgba(255, 255, 255, 0.18) inset,
    0 -10px 20px rgba(0, 0, 0, 0.25) inset,
    0 14px 28px rgba(0, 0, 0, 0.4);
}

.heritage-tile.is-tilting .tile-card {
  transition: transform 0.08s linear, box-shadow 0.3s ease, border-color 0.3s ease;
}

.heritage-tile:hover .tile-card {
  border-color: rgba(var(--accent), 0.6);
  box-shadow:
    0 1px 0 rgba(255, 255, 255, 0.25) inset,
    0 -10px 20px rgba(0, 0, 0, 0.2) inset,
    0 24px 45px rgba(0, 0, 0, 0.45),
    0 0 30px rgba(var(--accent), 0.35);
}

/* glossy light that follows the pointer */
.tile-shine {
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: radial-gradient(circle at var(--mx) var(--my), rgba(255, 255, 255, 0.28), transparent 55%);
  opacity: 0;
  transition: opacity 0.35s ease;
  pointer-events: none;
}

.heritage-tile:hover .tile-shine {
  opacity: 1;
}

/* raised 3D gem holding the icon */
.tile-gem {
  position: relative;
  width: 58px;
  height: 58px;
  margin-bottom: 0.3rem;
  border-radius: 50%;
  display: grid;
  place-items: center;
  transform: translateZ(45px);
  background:
    radial-gradient(circle at 32% 28%, rgba(255, 255, 255, 0.55), transparent 42%),
    radial-gradient(circle at 50% 60%, rgba(var(--accent), 0.95), rgba(var(--accent), 0.35) 70%);
  box-shadow:
    0 10px 22px rgba(0, 0, 0, 0.45),
    0 0 0 4px rgba(255, 255, 255, 0.06),
    0 0 24px rgba(var(--accent), 0.45),
    inset 0 -6px 12px rgba(0, 0, 0, 0.25);
  transition: transform 0.45s cubic-bezier(0.23, 1, 0.32, 1);
}

.heritage-tile:hover .tile-gem {
  transform: translateZ(70px) scale(1.08);
}

.tile-icon {
  width: 28px;
  height: 28px;
  color: #10211d;
  filter: drop-shadow(0 1px 0 rgba(255, 255, 255, 0.35));
}

.tile-name {
  transform: translateZ(30px);
  font-size: 0.9rem;
  font-weight: 700;
  color: #fff;
  text-align: center;
  text-shadow: 0 2px 8px rgba(0, 0, 0, 0.4);
}

.tile-tag {
  transform: translateZ(20px);
  font-size: 0.7rem;
  font-weight: 500;
  letter-spacing: 0.02em;
  color: rgba(var(--accent), 0.95);
  text-align: center;
}

@media (prefers-reduced-motion: reduce) {
  .heritage-tile {
    animation: none;
  }

  .tile-card,
  .tile-gem {
    transition: none;
  }
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.85);
  backdrop-filter: blur(10px);
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  overflow-y: auto;
}

.modal-container {
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.95) 0%, rgba(248, 249, 250, 0.95) 100%);
  border-radius: 24px;
  max-width: 1200px;
  width: 100%;
  max-height: 90vh;
  overflow-y: auto;
  position: relative;
  box-shadow: 
    0 25px 50px rgba(0, 0, 0, 0.3),
    0 0 100px rgba(31, 122, 107, 0.2);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.modal-close {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  width: 48px;
  height: 48px;
  border-radius: 50%;
  background: linear-gradient(145deg, #1f7a6b, #4fbdb0);
  border: none;
  color: white;
  font-size: 1.5rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(31, 122, 107, 0.4);
}

.modal-close:hover {
  transform: rotate(90deg) scale(1.1);
  box-shadow: 0 6px 25px rgba(31, 122, 107, 0.6);
}

.modal-content {
  padding: 4rem;
}

.culture-content {
  display: grid;
  grid-template-columns: 1.2fr 0.8fr;
  gap: 4rem;
  align-items: start;
}

.culture-text .subtitle {
  color: #1f7a6b;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 0.9rem;
}

.culture-text h2 {
  margin-bottom: 1rem;
  font-size: 2.5rem;
  color: #1a202c;
}

.text-accent {
  color: #d97706;
}

.culture-text > p {
  color: #4a5568;
  font-size: 1.1rem;
  margin-bottom: 2rem;
  line-height: 1.8;
}

.culture-highlights {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1.5rem;
}

.culture-item {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
  opacity: 0;
  animation: slideInUp 0.6s ease forwards;
}

@keyframes slideInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.culture-icon {
  flex-shrink: 0;
  width: 44px;
  height: 44px;
  border-radius: 12px;
  display: grid;
  place-items: center;
  color: #1f7a6b;
  background: rgba(31, 122, 107, 0.1);
  border: 1px solid rgba(31, 122, 107, 0.18);
}

.culture-icon svg {
  width: 22px;
  height: 22px;
}

.culture-item h4 {
  font-size: 1rem;
  font-weight: 600;
  margin-bottom: 0.25rem;
  color: #1a202c;
}

.culture-item p {
  font-size: 0.85rem;
  color: #4a5568;
  margin: 0;
  line-height: 1.6;
}

.food-card {
  background: #ffffff;
  border-radius: 16px;
  padding: 2.5rem;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
  position: relative;
  overflow: hidden;
  animation: scaleIn 0.5s ease forwards;
}

@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

.food-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 4px;
  background: linear-gradient(90deg, #f59e0b, #d97706);
}

.food-badge {
  display: inline-block;
  background: linear-gradient(90deg, #f59e0b, #d97706);
  color: #1a202c;
  padding: 0.25rem 1rem;
  border-radius: 50px;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  margin-bottom: 1rem;
}

.food-card h3 {
  font-size: 1.75rem;
  margin-bottom: 0.5rem;
  color: #1a202c;
}

.food-intro {
  font-size: 0.95rem;
  color: #4a5568;
  font-style: italic;
  margin-bottom: 1.5rem;
}

.food-items {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.food-item {
  position: relative;
  padding: 0.75rem 1rem 0.75rem 2.1rem;
  background: #f7fafc;
  border-radius: 8px;
  font-size: 0.9rem;
  color: #1a202c;
  transition: all 0.3s ease;
  opacity: 0;
  animation: slideInRight 0.5s ease forwards;
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(-20px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.food-item::before {
  content: '';
  position: absolute;
  left: 1rem;
  top: 50%;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #f4c97a;
  transform: translateY(-50%);
}

.food-item:hover {
  background: #1f7a6b;
  color: #ffffff;
  transform: translateX(5px);
}

/* Modal Transitions */
.modal-enter-active {
  animation: modalFadeIn 0.4s ease;
}

.modal-leave-active {
  animation: modalFadeOut 0.3s ease;
}

@keyframes modalFadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes modalFadeOut {
  from { opacity: 1; }
  to { opacity: 0; }
}

.modal-enter-active .modal-container {
  animation: modalSlideIn 0.5s cubic-bezier(0.68, -0.55, 0.265, 1.55);
}

.modal-leave-active .modal-container {
  animation: modalSlideOut 0.3s ease;
}

@keyframes modalSlideIn {
  from {
    transform: scale(0.8) translateY(50px);
    opacity: 0;
  }
  to {
    transform: scale(1) translateY(0);
    opacity: 1;
  }
}

@keyframes modalSlideOut {
  from {
    transform: scale(1) translateY(0);
    opacity: 1;
  }
  to {
    transform: scale(0.8) translateY(50px);
    opacity: 0;
  }
}

@media (max-width: 968px) {
  .heritage-panel {
    grid-template-columns: 1fr;
    gap: 2rem;
    text-align: center;
  }

  .heritage-subtitle {
    margin-left: auto;
    margin-right: auto;
  }

  .modal-content {
    padding: 2rem;
  }

  .culture-content {
    grid-template-columns: 1fr;
    gap: 2rem;
  }

  .culture-highlights {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 480px) {
  .culture-discover-section {
    padding: 3.5rem 1rem;
  }

  .heritage-grid {
    gap: 0.6rem;
    transform: rotateX(6deg);
  }

  .tile-card {
    padding: 1rem 0.35rem 0.85rem;
  }

  .tile-gem {
    width: 44px;
    height: 44px;
  }

  .tile-icon {
    width: 22px;
    height: 22px;
  }

  .tile-name {
    font-size: 0.75rem;
  }

  .tile-tag {
    display: none;
  }

  .modal-overlay {
    padding: 1rem;
  }

  .modal-content {
    padding: 1.5rem;
  }

  .modal-close {
    width: 40px;
    height: 40px;
    top: 1rem;
    right: 1rem;
  }

  .culture-text h2 {
    font-size: 1.75rem;
  }

  .food-card {
    padding: 1.75rem;
  }
}
</style>
