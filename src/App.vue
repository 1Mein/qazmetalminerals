<script setup>
import { ref } from 'vue'
import { useHead } from '@unhead/vue'

const menuOpen = ref(false)
const email = 'info@qazmetalminerals.kz'

const closeMenu = () => {
  menuOpen.value = false
}

useHead({
  htmlAttrs: {
    lang: 'ru',
  },
  title: 'Qaz Metal Minerals — переработка минерального сырья',
  meta: [
    {
      name: 'description',
      content:
        'Изучаем и перерабатываем хвосты обогащения и золотосодержащее сырьё в Казахстане. Qaz Metal Minerals инвестирует в проекты и организует переработку.',
    },
    { property: 'og:type', content: 'website' },
    { property: 'og:locale', content: 'ru_KZ' },
    {
      property: 'og:title',
      content: 'Qaz Metal Minerals — переработка минерального сырья',
    },
    {
      property: 'og:description',
      content:
        'Перерабатываем хвосты обогащения и минеральное сырьё. Инвестируем в проекты в Казахстане.',
    },
    {
      property: 'og:url',
      content: 'https://qazmetalminerals.kz/',
    },
    { name: 'twitter:card', content: 'summary' },
  ],
  link: [
    {
      rel: 'canonical',
      href: 'https://qazmetalminerals.kz/',
    },
  ],
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'Organization',
        name: 'Qaz Metal Minerals',
        url: 'https://qazmetalminerals.kz/',
        email,
        description:
          'Переработка хвостов обогащения и минерального сырья в Казахстане.',
        address: {
          '@type': 'PostalAddress',
          addressCountry: 'KZ',
        },
      }),
    },
  ],
})
</script>

<template>
  <div class="site-shell">
    <header class="site-header">
      <a class="brand" href="#top" aria-label="Qaz Metal Minerals — на главную" @click="closeMenu">
        <span class="brand-mark" aria-hidden="true">
          <svg viewBox="0 0 42 42" fill="none">
            <path d="M7 8h28v26H7z" stroke="currentColor" stroke-width="1.5" />
            <path d="M13 28V14h4l8 9v-9h4v14h-4l-8-9v9z" fill="currentColor" />
          </svg>
        </span>
        <span class="brand-name">
          <strong>QAZ METAL</strong>
          <span>MINERALS</span>
        </span>
      </a>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        :aria-label="menuOpen ? 'Закрыть меню' : 'Открыть меню'"
        @click="menuOpen = !menuOpen"
      >
        <span></span>
        <span></span>
      </button>

      <nav class="main-nav" :class="{ 'is-open': menuOpen }" aria-label="Главная навигация">
        <a href="#about" @click="closeMenu">О нас</a>
        <a href="#project" @click="closeMenu">Проект</a>
        <a href="#partners" @click="closeMenu">Партнёрам</a>
        <a href="#contact" @click="closeMenu">Контакты</a>
        <a class="nav-contact" :href="`mailto:${email}`">Связаться <span>↗</span></a>
      </nav>
    </header>

    <main id="top">
      <section class="hero">
        <div class="hero-grid"></div>
        <div class="hero-copy">
          <div class="eyebrow eyebrow-light">
            <span class="status-dot"></span>
            Казахстан <span class="eyebrow-divider">/</span> Минеральные ресурсы
          </div>
          <h1>Ценность<br />есть <span>внутри.</span></h1>
          <p class="hero-lead">
            Перерабатываем минеральное сырьё и возвращаем ценным металлам их значение.
          </p>
          <p class="hero-note">
            Qaz Metal Minerals готовит к запуску фабрику по переработке золотосодержащего сырья
            в Казахстане.
          </p>
          <a class="button button-lime" href="#contact">
            Обсудить сотрудничество
            <span class="button-arrow">↗</span>
          </a>
          <div class="hero-caption">
            <span class="caption-line"></span>
            Инженерная точность. Ответственное партнёрство.
          </div>
        </div>

        <div class="hero-art" aria-hidden="true">
          <div class="art-label art-label-top">QMM / 01</div>
          <div class="ore-orbit orbit-one"></div>
          <div class="ore-orbit orbit-two"></div>
          <div class="ore-orbit orbit-three"></div>
          <div class="ore-core">
            <div class="core-facet facet-one"></div>
            <div class="core-facet facet-two"></div>
            <div class="core-facet facet-three"></div>
            <div class="core-glint"></div>
          </div>
          <div class="art-cross cross-one"></div>
          <div class="art-cross cross-two"></div>
          <div class="art-coordinates">46°57' N<br />54°01' E</div>
          <div class="art-label art-label-bottom">
            <span class="art-label-dot"></span>
            НОВЫЙ ЦИКЛ РЕСУРСОВ
          </div>
        </div>
        <div class="hero-index">01 — 04</div>
      </section>

      <section class="metrics" aria-label="Ключевые направления">
        <div class="metric-item">
          <span class="metric-index">01</span>
          <div>
            <strong>Гидрометаллургия</strong>
            <span>Технологии извлечения металлов</span>
          </div>
        </div>
        <div class="metric-item">
          <span class="metric-index">02</span>
          <div>
            <strong>Хвосты обогащения</strong>
            <span>Вторичная переработка сырья</span>
          </div>
        </div>
        <div class="metric-item">
          <span class="metric-index">03</span>
          <div>
            <strong>Инвестиции в проект</strong>
            <span>Без капитальных вложений партнёра</span>
          </div>
        </div>
      </section>

      <section id="about" class="section about-section">
        <div class="section-kicker">
          <span class="section-number">01</span>
          <span>О нас</span>
        </div>
        <div class="about-content">
          <div class="about-heading">
            <p class="overline">КОМАНДА И ЭКСПЕРТИЗА</p>
            <h2>Инженерия,<br />которая <em>извлекает</em><br />возможности.</h2>
          </div>
          <div class="about-text">
            <p class="text-large">
              Qaz Metal Minerals специализируется на гидрометаллургии и переработке хвостов
              обогащения для извлечения ценных металлов.
            </p>
            <p>
              Наша команда объединяет инженеров, технологов и профессоров. Специалисты
              реализовывали крупные технологические проекты — от разработки процессов извлечения
              металлов до строительства и запуска промышленных установок.
            </p>
            <p>
              Мы сотрудничаем с зарубежными научно-исследовательскими институтами и привлекаем их
              экспертизу к работе со сложным минеральным сырьём.
            </p>
            <a class="text-link" href="#project">
              Как мы работаем <span aria-hidden="true">↘</span>
            </a>
          </div>
        </div>
        <div class="about-proof">
          <div class="proof-icon" aria-hidden="true">
            <svg viewBox="0 0 48 48" fill="none">
              <circle cx="24" cy="24" r="19" stroke="currentColor" />
              <path d="M15 30 22 17l5 8 4-5 5 10H15Z" stroke="currentColor" />
              <circle cx="30" cy="16" r="2" fill="currentColor" />
            </svg>
          </div>
          <div class="proof-copy">
            <span class="overline">ПИЛОТНЫЙ ПРОЕКТ · «КАЗАХМЫС»</span>
            <p>
              Разработали технологию переработки окисленных медных руд и хвостов обогащения,
              построили и запустили установку для получения катодной меди чистотой
              <strong>99,99&nbsp;%.</strong>
            </p>
          </div>
          <div class="proof-stat">
            <strong>99,99<span>%</span></strong>
            <span>чистота катодной меди</span>
          </div>
        </div>
      </section>

      <section id="project" class="project-section">
        <div class="project-inner">
          <div class="section-kicker section-kicker-light">
            <span class="section-number">02</span>
            <span>О проекте</span>
          </div>
          <div class="project-intro">
            <div>
              <p class="overline overline-light">ИЗВЛЕЧЕНИЕ МЕТАЛЛОВ ИЗ ХВОСТОВ</p>
              <h2>Не отходы.<br /><em>Новый ресурс.</em></h2>
            </div>
            <p class="project-description">
              В хвостах обогащения остаются ценные металлы. Мы рассматриваем такое сырьё для
              повторной переработки и получения золотосодержащего сплава доре.
            </p>
          </div>

          <div class="process-line">
            <article class="process-step">
              <span class="step-number">01</span>
              <div class="step-icon step-icon-sample" aria-hidden="true"></div>
              <h3>Изучаем сырьё</h3>
              <p>Анализируем состав материала и представительные пробы.</p>
            </article>
            <article class="process-step">
              <span class="step-number">02</span>
              <div class="step-icon step-icon-test" aria-hidden="true"></div>
              <h3>Проверяем технологию</h3>
              <p>Подбираем методы извлечения и проводим испытания.</p>
            </article>
            <article class="process-step">
              <span class="step-number">03</span>
              <div class="step-icon step-icon-design" aria-hidden="true"></div>
              <h3>Проектируем фабрику</h3>
              <p>Определяем оборудование и схему промышленной переработки.</p>
            </article>
            <article class="process-step">
              <span class="step-number">04</span>
              <div class="step-icon step-icon-launch" aria-hidden="true"></div>
              <h3>Запускаем проект</h3>
              <p>Согласуем поставки, строим и проводим пусконаладку.</p>
            </article>
          </div>
          <div class="project-footnote">
            <span class="footnote-marker">→</span>
            Компания зарегистрирована. Сейчас в плане — проектирование фабрики, согласование
            поставок сырья и сбыта продукции, строительство и пусконаладка.
          </div>
        </div>
        <div class="project-watermark" aria-hidden="true">QMM</div>
      </section>

      <section id="partners" class="section partners-section">
        <div class="section-kicker">
          <span class="section-number">03</span>
          <span>Партнёрам</span>
        </div>
        <div class="partners-head">
          <div>
            <p class="overline">ПАРТНЁРСКАЯ МОДЕЛЬ</p>
            <h2>Ваш материал.<br /><em>Наши инвестиции.</em></h2>
          </div>
          <p class="partners-lead">
            Переработка ваших хвостов обогащения — без капитальных вложений с вашей стороны.
          </p>
        </div>

        <div class="partner-offer">
          <div class="offer-visual" aria-hidden="true">
            <div class="offer-ring ring-a"></div>
            <div class="offer-ring ring-b"></div>
            <div class="offer-center">
              <span>QMM</span>
              <small>ПАРТНЁРСТВО</small>
            </div>
            <span class="offer-node node-left">МАТЕРИАЛ</span>
            <span class="offer-node node-right">ПЕРЕРАБОТКА</span>
          </div>
          <div class="offer-copy">
            <p>
              Если у вашего предприятия есть хвосты обогащения, наша команда изучит их состав и
              определит, какие металлы можно извлечь. По результатам испытаний мы разработаем
              регламент переработки именно вашего материала.
            </p>
            <p>
              Если проект подтвердит свою целесообразность, мы согласуем условия, привезём и
              установим собственное оборудование на согласованной площадке. Инвестиции в проект
              берёт на себя Qaz Metal Minerals.
            </p>
            <div class="offer-promise">
              <span class="promise-check">✓</span>
              <span><strong>От вас не требуется</strong> капитальных вложений.</span>
            </div>
            <a class="button button-dark" :href="`mailto:${email}?subject=${encodeURIComponent('Переработка хвостов обогащения')}`">
              Обсудить переработку хвостов
              <span class="button-arrow">↗</span>
            </a>
          </div>
        </div>
      </section>

      <section class="supply-section">
        <div class="supply-inner">
          <div class="section-kicker">
            <span class="section-number">04</span>
            <span>Поставки и сбыт</span>
          </div>
          <div class="supply-heading">
            <h2>Открыты к<br /><em>сотрудничеству.</em></h2>
            <p>Обсудим сырьё, технологические требования и условия поставок.</p>
          </div>
          <div class="supply-cards">
            <article class="supply-card">
              <span class="card-icon" aria-hidden="true">↘</span>
              <span class="overline">ПОСТАВЩИКАМ СЫРЬЯ</span>
              <h3>Есть материал<br />для переработки?</h3>
              <p>
                Для первого обсуждения подготовьте сведения о происхождении материала, доступном
                объёме, месте отгрузки и лабораторные анализы представительной пробы.
              </p>
              <a :href="`mailto:${email}?subject=${encodeURIComponent('Предложение по поставке сырья')}`">
                Предложить сырьё <span>↗</span>
              </a>
            </article>
            <article class="supply-card">
              <span class="card-icon" aria-hidden="true">↗</span>
              <span class="overline">ПОКУПАТЕЛЯМ ПРОДУКЦИИ</span>
              <h3>Планируете<br />закупку?</h3>
              <p>
                Готовы обсудить требования к составу сплава, порядок отбора проб, условия приёмки
                и расчётов за поставку.
              </p>
              <a :href="`mailto:${email}?subject=${encodeURIComponent('Запрос по закупке продукции')}`">
                Обсудить закупку <span>↗</span>
              </a>
            </article>
          </div>
        </div>
      </section>

      <footer id="contact" class="site-footer">
        <div class="footer-top">
          <div class="section-kicker section-kicker-light">
            <span class="section-number">05</span>
            <span>Контакты</span>
          </div>
          <div class="footer-callout">
            <div>
              <p class="overline overline-light">КОММЕРЧЕСКИЕ ВОПРОСЫ</p>
              <h2>Давайте обсудим<br /><em>ваш проект.</em></h2>
            </div>
            <a class="footer-email" :href="`mailto:${email}`">
              {{ email }} <span>↗</span>
            </a>
          </div>
          <div class="contact-person">
            <div class="person-avatar" aria-hidden="true">НГ</div>
            <div>
              <strong>Назим Гадаридзе</strong>
              <span>Переработка хвостов, закупка сырья и сбыт продукции</span>
            </div>
            <a :href="`mailto:${email}`" aria-label="Написать на электронную почту">Написать <span>↗</span></a>
          </div>
        </div>
        <div class="footer-bottom">
          <a class="brand brand-footer" href="#top" aria-label="Qaz Metal Minerals — наверх">
            <span class="brand-mark" aria-hidden="true">
              <svg viewBox="0 0 42 42" fill="none">
                <path d="M7 8h28v26H7z" stroke="currentColor" stroke-width="1.5" />
                <path d="M13 28V14h4l8 9v-9h4v14h-4l-8-9v9z" fill="currentColor" />
              </svg>
            </span>
            <span class="brand-name">
              <strong>QAZ METAL</strong>
              <span>MINERALS</span>
            </span>
          </a>
          <span>© {{ new Date().getFullYear() }} Qaz Metal Minerals</span>
          <a class="footer-domain" href="https://qazmetalminerals.kz">qazmetalminerals.kz <span>↗</span></a>
        </div>
      </footer>
    </main>
  </div>
</template>
