<template>
  <div class="photo-page">
    <h1>Photography</h1>
    <p class="intro">
      Photography allows me to observe light, texture, and emotion.
      These images reflect moments that caught my attention.
    </p>

    <div class="gallery">

      <div class="photo-card">
        <img src="/public/images/sunset-1.jpg" alt="Sunset">
        <p>Golden winter light filtering through the forest in Ottawa.</p>
      </div>

      <div class="photo-card">
        <img src="/public/images/sunset-2.jpg" alt="Forest Light">
         <p>Sunlight piercing through the trees, creating warmth and contrast.</p>
      </div>

      <div class="photo-card">
        <img src="/public/images/forest.jpg" alt="Squirrel">
        <p>Textures and depth in nature, captured in monochrome tones.</p>
      </div>

      <div class="photo-card">
        <img src="/public/images/christmas.jpg" alt="Lake">
        <p>Festive lights illuminating the night during the holiday season.</p>
      </div>

    </div>
  </div>
</template>

<style>
.photo-page {
  padding: 40px;
}

.intro {
  margin-bottom: 30px;
  color: #555;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 20px;
}

.photo-card img {
  width: 100%;
  border-radius: 8px;
}

.photo-card p {
  margin-top: 8px;
  font-size: 14px;
  color: #444;
}
</style>