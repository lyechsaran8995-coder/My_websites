<template>
  <main class="about-page">
    <section class="about-hero">
      <p class="eyebrow">A little about us</p>
      <h1>Good coffee, made with care.</h1>
      <p class="intro">
        Roast &amp; Haven is a neighborhood coffee shop built around freshly
        roasted beans, thoughtful brewing, and making everyone feel at home.
      </p>
    </section>

    <section class="about-content">
      <div>
        <h2>Our approach</h2>
        <p>
          We choose expressive, responsibly sourced coffees and roast them in
          small batches to bring out their natural character. Every cup is made
          fresh by people who love sharing great coffee.
        </p>
      </div>
      <div>
        <h2>Room for everyone</h2>
        <p>
          Stop in for your morning espresso, settle in with a latte, or pick up
          something freshly baked. Whether it is your first visit or your daily
          ritual, there is always a place for you here.
        </p>
      </div>
    </section>

    <section class="about-note">
      <p>Fresh coffee. Warm welcomes. Your neighborhood, one cup at a time.</p>
    </section>
  </main>
</template>

<style scoped>
.about-page {
  min-height: 100vh;
  background: #faf6f0;
  color: #2c1e16;
  font-family: system-ui, sans-serif;
}

.about-hero {
  padding: 5rem 1.5rem;
  background: #2c1e16;
  color: #fff;
  text-align: center;
}

.eyebrow {
  margin: 0 0 0.75rem;
  color: #e4a77d;
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.about-hero h1 {
  margin: 0 auto 1rem;
  max-width: 700px;
  font-size: clamp(2.2rem, 6vw, 3.5rem);
  line-height: 1.1;
}

.intro {
  max-width: 620px;
  margin: 0 auto;
  color: #d6c8bc;
  line-height: 1.7;
}

.about-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 280px), 1fr));
  gap: 2rem;
  max-width: 900px;
  margin: 0 auto;
  padding: 3.5rem 1.5rem;
}

.about-content h2 {
  margin: 0 0 0.75rem;
  color: #2c1e16;
  font-size: 1.4rem;
}

.about-content p {
  margin: 0;
  color: #6b5b50;
  line-height: 1.7;
}

.about-note {
  padding: 1.75rem 1.5rem;
  background: #efe6d8;
  text-align: center;
  font-weight: 600;
}

.about-note p {
  margin: 0;
}
</style>
