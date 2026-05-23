<template>
  <main class="page">
    <section class="intro" aria-labelledby="feature-title">
      <h1 id="feature-title">
        <span class="intro--light">Reliable, efficient delivery</span>
        <span class="intro--strong">Powered by Technology</span>
      </h1>

      <p>
        Our Artificial Intelligence powered tools use millions of project data points
        to ensure that your project is successful
      </p>
    </section>

    <section class="feature-grid" aria-label="Feature cards">
      <article class="feature-card feature-card--cyan">
        <h2>Supervisor</h2>
        <p>Monitors activity to identify project roadblocks</p>
        <img src="../images/icon-supervisor.svg" alt="" aria-hidden="true" />
      </article>

      <article class="feature-card feature-card--red">
        <h2>Team Builder</h2>
        <p>Scans our talent network to create the optimal team for your project</p>
        <img src="../images/icon-team-builder.svg" alt="" aria-hidden="true" />
      </article>

      <article class="feature-card feature-card--orange">
        <h2>Karma</h2>
        <p>Regularly evaluates our talent to ensure quality</p>
        <img src="../images/icon-karma.svg" alt="" aria-hidden="true" />
      </article>

      <article class="feature-card feature-card--blue">
        <h2>Calculator</h2>
        <p>
          Uses data from past projects to provide better delivery estimates
        </p>
        <img src="../images/icon-calculator.svg" alt="" aria-hidden="true" />
      </article>
    </section>
  </main>
</template>

<script>
export default {
  name: 'App'
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@200;400;600&display=swap');

:root {
  --red: hsl(0, 78%, 62%);
  --cyan: hsl(180, 62%, 55%);
  --orange: hsl(34, 97%, 64%);
  --blue: hsl(212, 86%, 64%);
  --grey-500: hsl(234, 12%, 34%);
  --grey-400: hsl(212, 6%, 44%);
  --white: hsl(0, 0%, 100%);
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  font-family: 'Poppins', sans-serif;
  background-color: #fafafa;
}

#app {
  min-height: 100vh;
}

.page {
  width: min(100%, 71.875rem);
  margin: 0 auto;
  padding: 5.3125rem 2rem 4.875rem;
}

.intro {
  max-width: 33.75rem;
  margin: 0 auto 4.75rem;
  text-align: center;
}

.intro h1 {
  margin: 0;
  color: var(--grey-500);
  font-size: clamp(1.5rem, 2vw + 1rem, 2.25rem);
  line-height: 1.4;
  letter-spacing: 0.0125rem;
}

.intro--light,
.intro--strong {
  display: block;
}

.intro--light {
  font-weight: 200;
}

.intro--strong {
  font-weight: 600;
}

.intro p {
  margin: 1rem auto 0;
  max-width: 31.25rem;
  color: var(--grey-400);
  font-size: 0.9375rem;
  line-height: 1.7;
}

.feature-grid {
  display: grid;
  gap: 1.875rem;
}

.feature-card {
  position: relative;
  border-radius: 0.5rem;
  background: var(--white);
  box-shadow: 0 0.9375rem 1.875rem -0.6875rem hsl(213deg 47% 67% / 45%);
  padding: 1.75rem 1.875rem 2rem;
  overflow: hidden;
}

.feature-card::before {
  content: '';
  position: absolute;
  inset: 0 0 auto;
  height: 0.25rem;
}

.feature-card h2 {
  margin: 0;
  color: var(--grey-500);
  font-size: 1.25rem;
  font-weight: 600;
}

.feature-card p {
  margin: 0.5rem 0 2.1875rem;
  color: var(--grey-400);
  font-size: 0.8125rem;
  line-height: 1.75;
}

.feature-card img {
  display: block;
  margin-left: auto;
}

.feature-card--cyan::before {
  background-color: var(--cyan);
}

.feature-card--red::before {
  background-color: var(--red);
}

.feature-card--orange::before {
  background-color: var(--orange);
}

.feature-card--blue::before {
  background-color: var(--blue);
}

@media (min-width: 48rem) {
  .feature-grid {
    grid-template-columns: repeat(3, minmax(16.875rem, 1fr));
    align-items: center;
  }

  .feature-card {
    min-height: 15.625rem;
  }

  .feature-card--cyan,
  .feature-card--blue {
    grid-row: 1 / span 2;
  }

  .feature-card--red {
    grid-column: 2;
    grid-row: 1;
  }

  .feature-card--orange {
    grid-column: 2;
    grid-row: 2;
  }

  .feature-card--blue {
    grid-column: 3;
  }
}

@media (max-width: 47.9375rem) {
  .page {
    padding: 5.0625rem 2rem 4.875rem;
  }

  .intro {
    margin-bottom: 4.75rem;
  }

  .intro h1 {
    line-height: 1.35;
  }
}
</style>
