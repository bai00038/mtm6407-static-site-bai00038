<template>
  <div>
    <header class="blog-header">
      <h2>My Blog Section</h2>
    </header>

    <slot />
  </div>
</template>

<style>
.blog-header {
  background: black;
  color: white;
  padding: 30px;
}
</style>