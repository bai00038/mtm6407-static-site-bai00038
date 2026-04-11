<template>
  <div>
    <nav>
      <NuxtLink to="/">Home</NuxtLink>
      <NuxtLink to="/about">About</NuxtLink>
      <NuxtLink to="/Photography">Photography</NuxtLink>
      <NuxtLink to="/blog">Blog</NuxtLink>
      <NuxtLink to="/contact">Contact</NuxtLink>
    </nav>

    <slot />
  </div>
</template>


<style>
nav a {
  text-decoration: none;
  color: #222;        
  font-weight: 600;
  transition: 0.3s;
   text-decoration: none;
  font-weight: bold;
  position: relative;
}
nav a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: -4px;
  width: 0%;
  height: 2px;
  background-color: #6c63ff; 
  transition: width 0.3s ease;
}

nav a:hover::after {
  width: 100%;
}
nav {
  display: flex;
  gap: 20px;
  padding: 20px;
  background: #f0f0f0;
}

@media (max-width: 768px) {
  nav {
    flex-direction: column;
  }
}
</style>