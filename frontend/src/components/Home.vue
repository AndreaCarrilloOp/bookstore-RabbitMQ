<template>
  <section class="hero">
    <h1>Bookstore</h1>
    <div class="cards">
      <router-link to="/book" class="link-card">
        <img src="../assets/books.svg" alt="" width="320" height="180" />
        <strong>Libros</strong>
      </router-link>
      <router-link to="/author" class="link-card">
        <img src="../assets/authors.svg" alt="" width="320" height="180" />
        <strong>Autores</strong>
      </router-link>
      <router-link to="/publisher" class="link-card">
        <img src="../assets/publishers.svg" alt="" width="320" height="180" />
        <strong>Editoriales</strong>
      </router-link>
    </div>
  </section>
</template>
