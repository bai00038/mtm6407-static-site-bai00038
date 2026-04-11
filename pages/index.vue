<template>
  <div class="home-page">

    <section class="hero">
      <h1>Creative Life & Learning Journey</h1>
      <p>
        Hello, I'm Bing Bai. I am passionate about photography,
        creative design, and exploring new skills. 
        This website is a collection of my personal interests
        and creative experiments.
      </p>
    </section>
    <section class="profile-section">
</section>
    <section class="overview">
      <div class="card">
        <h2>Photography</h2>
        <p>
          Capturing light, texture, and emotion through everyday moments.
        </p>
      </div>

      <div class="card">
        <h2>Creative Works</h2>
        <p>
          Design experiments, digital visuals, and creative projects.
        </p>
      </div>

      <div class="card">
        <h2>Hobbies</h2>
        <p>
          Knitting, learning, and small activities that bring balance to life.
        </p>
      </div>
    </section>

  </div>
</template>

<style>
.home-page {
  padding: 60px 40px;
}
.profile-section {
  height: 400px;  
  background-image: url('/public/images/art.jpg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
  margin: 40px 0;
  border-radius: 20px;
}

.profile-image {
  width: 260px;
}

.hero h1 {
  font-size: 36px;
  margin-bottom: 20px;
}

.hero p {
  font-size: 18px;
  color: #555;
}

.overview {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
}

.card {
  padding: 20px;
  border: 1px solid #eee;
  border-radius: 10px;
}

.card h2 {
  margin-bottom: 10px;
}
</style>