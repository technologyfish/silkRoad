<template>
  <div class="engagement-page">
    <Header />
    <main>
      <section class="page-hero">
        <h1 class="page-title">
          <span class="title-sharing">SHARING</span>
          <span class="title-block">
            <span class="title-marks">
              <em class="title-mark">THE</em>
              <em class="title-mark">IN</em>
            </span>
            <span class="title-words">
              <span>PROJECT</span>
              <span>PUBLIC</span>
            </span>
          </span>
        </h1>
      </section>

      <section class="festival-section">
        <div class="container">
          <h2 class="section-title">
            <span>The 24th Annual</span>
            <span>Washington Chinese Culture Festival</span>
          </h2>
          <p class="section-subtitle">Cultural Outreach</p>

          <div class="festival-grid">
            <div class="grid-col grid-col-left">
              <img
                v-for="(src, index) in leftImages"
                :key="`left-${index}`"
                :src="src"
                :alt="`Washington Chinese Culture Festival photo ${index + 1}`"
                class="grid-photo"
              />
            </div>

            <div class="grid-col grid-col-center">
              <img
                :src="centerImage"
                alt="Open Theatre Voices Are Our Own poster"
                class="grid-photo grid-photo-center"
              />
            </div>

            <div class="grid-col grid-col-right">
              <img
                v-for="(src, index) in rightImages"
                :key="`right-${index}`"
                :src="src"
                :alt="`Washington Chinese Culture Festival photo ${index + 5}`"
                class="grid-photo"
                :class="{ 'grid-photo-tall': index === 0 }"
              />
            </div>
          </div>

          <div class="festival-copy">
            <div class="copy-card">
              <p>
                The Washington Chinese Culture Festival brought together performances, traditional
                arts, cultural activities, and public exhibitions celebrating Chinese culture. I
                presented my Manas Theatre Project, sharing how my research into the Epic of Manas
                gradually developed into experiments with retelling, scriptwriting, and youth
                performance. Through the exhibition, I wanted visitors to see oral tradition not
                simply as something preserved from the past, but as something that can continue to be
                interpreted and shared by a new generation.
              </p>
            </div>
            <div class="copy-card">
              <p>
                Presenting the project in a public festival made me think more carefully about how
                cultural research reaches people outside a classroom. Many visitors had never heard
                of Manas, so I could not begin with detailed history or unfamiliar terminology. I
                learned to begin with something visual and approachable, then let questions lead to
                deeper conversations. It made me realize that public engagement is not only about
                knowing a subject well. It is also about finding a way into that subject for someone
                encountering it for the first time.
              </p>
            </div>
          </div>
        </div>
      </section>

      <section class="hometown-section">
        <div class="container">
          <h2 class="hometown-title">Global Hometown Hero Exhibition</h2>
          <p class="hometown-subtitle">Honoring the People Who Keep Traditions Alive</p>

          <div class="hometown-layout">
            <div class="hometown-text hometown-text-left">
              <p>
                At the Global Hometown Hero Exhibition, I shifted the focus from the traditions
                themselves to the people who keep them alive. Through my research, I had met
                inheritors who have spent years learning, performing, teaching, and adapting oral
                traditions. I wanted the exhibition to show that intangible cultural heritage does
                not continue by itself. Behind every performance are individuals carrying years of
                memory, knowledge, and responsibility.
              </p>
            </div>

            <div class="hometown-photos">
              <img
                :src="hometown2"
                alt="Open Theatre banner at the exhibition"
                class="hometown-photo hometown-photo-main"
              />
              <img
                :src="hometown1"
                alt="Global Hometown Hero Exhibition hall"
                class="hometown-photo hometown-photo-sub"
              />
            </div>

            <div class="hometown-text hometown-text-right">
              <p>
                This experience changed the way I understood the word “preservation.” Recordings,
                written archives, and documentation are important, but they capture only part of a
                living tradition. What stays with me most are the people: a teacher passing a melody
                to a student line by line, a performer deciding how much a story can change, or an
                inheritor finding a way to reach younger audiences. I began to see preservation less
                as keeping something unchanged and more as sustaining the relationships that allow
                knowledge to move from one person to another.
              </p>
            </div>
          </div>
        </div>
      </section>

      <section class="summit-section">
        <div class="summit-inner">
          <h2 class="summit-title">2026 East Asia Youth Summit</h2>
          <p class="summit-subtitle">Moderating Public Dialogue</p>

          <a
            class="summit-video"
            href="https://youtu.be/8zE2ozi8eNg"
            target="_blank"
            rel="noopener noreferrer"
          >
            <img :src="summitCover" alt="2026 East Asia Youth Summit" class="summit-cover" />
            <span class="summit-play">
              <img src="../assets/images/engagement/icon-play.png" alt="play" />
            </span>
          </a>

          <div class="summit-copy">
            <p>
              I served as a Board Member of the 2026 East Asia Youth Summit and moderated Panel 2,
              “Business and Regional Economic Cooperation.” I led a live discussion with Professor
              Louis W. Pauly of the University of Toronto and Andrew Collier of Harvard Kennedy
              School on regional economic integration, trade and investment, China’s economic
              challenges, and the future of cooperation across East Asia. During the conversation, I
              introduced the speakers, guided the discussion, responded to their ideas with follow-up
              questions, and brought audience questions into the conversation.
            </p>
            <p>
              Moderating the panel made me realize that a meaningful discussion cannot be built
              entirely from prepared questions. I had to listen closely, recognize where the speakers
              agreed or disagreed, and decide when an answer was worth exploring further. Some of the
              most interesting moments came when the discussion moved beyond my original questions
              into broader issues such as political constraints, economic interdependence, and the
              relationship between national interests and regional cooperation. I came away
              understanding that public dialogue is not simply about asking good questions. It is
              also about creating space for different perspectives, responding to ideas in real time,
              and being willing to rethink the assumptions I brought into the conversation.
            </p>
          </div>
        </div>
      </section>
    </main>
    <Footer />
  </div>
</template>

<script setup>
import Header from '../components/Header.vue'
import Footer from '../components/Footer.vue'

import left1 from '../assets/images/engagement/festival-l1.jpg'
import left2 from '../assets/images/engagement/festival-l2.jpg'
import left3 from '../assets/images/engagement/festival-l3.jpg'
import left4 from '../assets/images/engagement/festival-l4.jpg'
import centerImage from '../assets/images/engagement/festival-center.jpg'
import right1 from '../assets/images/engagement/festival-r1.jpg'
import right2 from '../assets/images/engagement/festival-r2.jpg'
import right3 from '../assets/images/engagement/festival-r3.jpg'
import hometown1 from '../assets/images/engagement/hometown-1.jpg'
import hometown2 from '../assets/images/engagement/hometown-2.jpg'
import summitCover from '../assets/images/engagement/summit-cover.jpg'

const leftImages = [left1, right3, left3, left4]
const rightImages = [right1, right2, left2]
</script>

<style lang="scss" scoped>
@import '../assets/scss/_var.scss';
@import '../assets/scss/base/_function.scss';

.engagement-page {
  background: #f8f7ef;
  min-height: 100vh;
}

.page-hero {
  padding: 36px 24px 72px;
  text-align: center;
}

.page-title {
  margin: 0 auto;
  max-width: 1100px;
  font-family: $font-serif;
  font-size: 96px;
  font-weight: 700;
  font-style: italic;
  letter-spacing: normal;
  line-height: 1.02;
  color: #0d0a07;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 22px;
}

.title-sharing {
  letter-spacing: 0.42em;
  padding-right: 0.42em; // optically center with letter-spacing
}

.title-block {
  display: inline-flex;
  align-items: stretch;
  gap: 16px;
}

.title-marks {
  display: flex;
  flex-direction: column;
  gap: 12px; // THE / IN 行距加大，背景仍连成一块
  background: #adc3bb;
}

.title-mark {
  display: flex;
  align-items: center;
  justify-content: flex-start; // 图1：THE / IN 左对齐
  margin: 0;
  flex: 1;
  padding: 4px 28px 4px 16px;
  background: transparent;
  font-style: italic;
  font-weight: 400; // 与 PROJECT / PUBLIC 一致：不加粗
  letter-spacing: normal;
  line-height: 1.02;
  box-sizing: border-box;
  text-align: left;
}

.title-words {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 12px;

  span {
    display: flex;
    align-items: center;
    justify-content: flex-end; // PROJECT / PUBLIC 右对齐
    flex: 1;
    line-height: 1.02;
    letter-spacing: normal;
    font-weight: 400; // 不加粗
  }
}

.festival-section {
  padding: 56px 0 120px;
}

.container {
  max-width: 1180px;
  margin: 0 auto;
  padding: 0 24px;
}

.section-title {
  margin: 0;
  text-align: center;
  font-family: $font-serif;
  font-size: 34px;
  font-weight: 600;
  color: #0d0a07;
  line-height: 1.05;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;

  span {
    display: block;
  }
}

.section-subtitle {
  margin: 8px 0 28px;
  text-align: center;
  font-family: $font-serif;
  font-size: 20px;
  font-weight: 500;
  color: #ffffff;
  // Photoshop Drop Shadow: Multiply / black / 14% / angle 90 / distance 0 / spread 11% / size 6
  text-shadow:
    0 0 2px rgba(0, 0, 0, 0.14),
    0 0 4px rgba(0, 0, 0, 0.14),
    0 0 6px rgba(0, 0, 0, 0.12),
    0 1px 0 rgba(0, 0, 0, 0.08);
}

.festival-grid {
  display: grid;
  grid-template-columns: 0.82fr 1.45fr 0.82fr;
  gap: 18px;
  align-items: stretch; // 左右总高度与中间对齐
}

.grid-col {
  display: flex;
  flex-direction: column;
  gap: 14px;
  min-width: 0;
  min-height: 0;
}

.grid-photo {
  width: 100%;
  flex: 1 1 0;
  min-height: 0;
  height: 0; // 让 flex 分配高度，总高贴齐中间
  object-fit: cover;
  display: block;
  border-radius: 2px;
}

.grid-col-left,
.grid-col-right {
  width: 92%;
  margin: 0 auto;
  height: 100%;
  align-self: stretch;
}

.grid-col-center {
  display: flex;
  height: auto;
}

.grid-photo-center {
  width: 100%;
  height: auto;
  min-height: 0;
  flex: none;
  object-fit: contain;
  object-position: top center;
}

.grid-col-right .grid-photo-tall {
  flex: 1.35 1 0;
}

.festival-copy {
  margin-top: 36px;
  display: flex;
  flex-direction: column;
  gap: 36px;
  max-width: 920px;
  margin-left: auto;
  margin-right: auto;
}

.copy-card {
  background: #adc3bb;
  border-radius: 18px;
  padding: 28px 34px;
  box-sizing: border-box;

  p {
    margin: 0;
    color: #ffffff;
    font-family: $font-serif;
    font-size: 17px;
    line-height: 1.75;
    text-align: left;
  }
}

.hometown-section {
  padding: 40px 0 120px;
}

.hometown-section .container {
  max-width: 1360px;
  padding: 0 12px;
}

.hometown-title {
  margin: 0;
  text-align: center;
  font-family: $font-serif;
  font-size: 34px;
  font-weight: 600;
  letter-spacing: 0.04em;
  color: #0d0a07;
}

.hometown-subtitle {
  margin: 8px 0 48px;
  text-align: center;
  font-family: $font-serif;
  font-size: 18px;
  letter-spacing: 0.12em;
  color: #4a4a4a;
}

.hometown-layout {
  display: grid;
  width: max-content;
  max-width: 100%;
  margin: 0 auto;
  grid-template-columns: 220px 473px 220px;
  gap: 28px;
  align-items: start;
  justify-content: center;
}

.hometown-text {
  p {
    margin: 0;
    font-family: $font-serif;
    font-size: 15px;
    line-height: 1.75;
    letter-spacing: 0.01em;
    color: #0d0a07;
    text-align: justify;
  }
}

.hometown-photos {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.hometown-photo {
  width: 100%;
  display: block;
  object-fit: cover;
  border-radius: 2px;
}

.hometown-photo-main {
  width: 473px;
  height: 487px;
  max-width: 100%;
  margin: 0;
  aspect-ratio: auto;
}

.hometown-photo-sub {
  width: 473px;
  max-width: 100%;
  aspect-ratio: 16 / 9;
  height: auto;
}

.summit-section {
  background: #e2e1d9;
  padding: 96px 24px 90px;
}

.summit-inner {
  max-width: 820px;
  margin: 0 auto;
  text-align: center;
}

.summit-title {
  margin: 0;
  font-family: $font-serif;
  font-size: 34px;
  font-weight: 600;
  color: #0d0a07;
}

.summit-subtitle {
  margin: 12px 0 36px;
  font-family: $font-serif;
  font-size: 18px;
  color: #4a4a4a;
}

.summit-video {
  position: relative;
  display: block;
  width: min(640px, 100%);
  margin: 0 auto 40px;
  text-decoration: none;
}

.summit-cover {
  width: 100%;
  height: auto;
  display: block;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}

.summit-play {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 72px;
  height: 72px;
  display: flex;
  align-items: center;
  justify-content: center;

  img {
    width: 72px;
    height: 72px;
    display: block;
  }
}

.summit-copy {
  text-align: left;

  p {
    margin: 0 0 22px;
    font-family: $font-serif;
    font-size: 16px;
    line-height: 1.75;
    color: #0d0a07;

    &:last-child {
      margin-bottom: 0;
    }
  }
}

@media (max-width: 768px) {
  .page-hero {
    padding: pxToVw(36) pxToVw(28) pxToVw(72);
  }

  .page-title {
    font-size: pxToVw(80);
    max-width: 100%;
    letter-spacing: normal;
    gap: pxToVw(20);
    line-height: 1;
  }

  .title-sharing {
    letter-spacing: 0.24em;
    padding-right: 0.24em;
  }

  .title-block {
    gap: pxToVw(14);
  }

  .title-marks {
    gap: pxToVw(14);
  }

  .title-mark {
    padding: pxToVw(8) pxToVw(18) pxToVw(8) pxToVw(12);
    letter-spacing: normal;
    justify-content: flex-start;
    text-align: left;
  }

  .title-words {
    gap: pxToVw(14);

    span {
      letter-spacing: normal;
      justify-content: flex-end;
      font-weight: 400;
    }
  }

  .festival-section {
    padding: pxToVw(56) 0 pxToVw(90);
  }

  .container {
    padding: 0 pxToVw(30);
  }

  .section-title {
    font-size: pxToVw(44);
    line-height: 1.15;
  }

  .section-subtitle {
    margin: pxToVw(12) 0 pxToVw(32);
    font-size: pxToVw(26);
  }

  // 手机端也三列并排：中间主海报，左右缩略侧图
  .festival-grid {
    display: grid;
    grid-template-columns: 0.72fr 1.56fr 0.72fr;
    gap: pxToVw(10);
    align-items: stretch;
  }

  .grid-col {
    display: flex;
    flex-direction: column;
    gap: pxToVw(8);
    height: auto;
    min-height: 0;
  }

  .grid-col-center {
    order: 0;
    width: 100%;
    height: auto;
  }

  .grid-col-left,
  .grid-col-right {
    display: flex;
    flex-direction: column;
    width: 100%;
    height: 100%;
    margin: 0;
    align-self: stretch;
  }

  .grid-col-left .grid-photo,
  .grid-col-right .grid-photo,
  .grid-col-right .grid-photo-tall {
    width: 100%;
    height: 0;
    flex: 1 1 0;
    aspect-ratio: auto;
    object-fit: cover;
  }

  .grid-col-right .grid-photo-tall {
    flex: 1.35 1 0;
  }

  .grid-photo-center {
    width: 100%;
    min-height: 0;
    height: auto;
    object-fit: contain;
    object-position: top center;
  }

  .festival-copy {
    margin-top: pxToVw(28);
    gap: pxToVw(28);
  }

  .copy-card {
    border-radius: pxToVw(18);
    padding: pxToVw(28) pxToVw(26);

    p {
      font-size: pxToVw(24);
      line-height: 1.7;
    }
  }

  .hometown-section {
    padding: pxToVw(30) 0 pxToVw(90);
  }

  .hometown-section .container {
    padding: 0 pxToVw(24);
  }

  .hometown-title {
    font-size: pxToVw(34);
  }

  .hometown-subtitle {
    margin: pxToVw(8) 0 pxToVw(40);
    font-size: pxToVw(22);
  }

  .hometown-layout {
    grid-template-columns: 1fr;
    gap: pxToVw(20);
  }

  .hometown-text p {
    font-size: pxToVw(24);
  }

  .hometown-photos {
    order: -1;
    gap: pxToVw(10);
  }

  .hometown-photo-main {
    width: 100%;
    height: auto;
    aspect-ratio: 473 / 487;
  }

  .hometown-photo-sub {
    width: 100%;
    aspect-ratio: 16 / 9;
  }

  .summit-section {
    padding: pxToVw(80) pxToVw(30) pxToVw(80);
  }

  .summit-title {
    font-size: pxToVw(34);
  }

  .summit-subtitle {
    margin: pxToVw(12) 0 pxToVw(32);
    font-size: pxToVw(22);
  }

  .summit-video {
    margin-bottom: pxToVw(36);
  }

  .summit-play {
    width: pxToVw(100);
    height: pxToVw(100);

    img {
      width: pxToVw(100);
      height: pxToVw(100);
    }
  }

  .summit-copy p {
    font-size: pxToVw(24);
    line-height: 1.7;
    margin-bottom: pxToVw(24);
  }
}
</style>
