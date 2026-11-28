<script setup>
const url = useRequestURL()

const title = 'Tech Stack | Jan Ferdie Almario'
const description =
  'Explore the programming languages, development tools, and technologies that Jan Ferdie Almario uses and continues to learn as a BSIT student.'


useHead({
  title,
  link: [{ rel: 'canonical', href: url.href }],
})


useSeoMeta({
  description,
  ogTitle: title,
  ogDescription: description,
  ogType: 'website',
  ogUrl: url.href,
})

const technologies = [
  { name: 'HTML', image: '/img/html.png' },
  { name: 'CSS', image: '/img/css.png' },
  { name: 'Git', image: '/img/git.png' },
  { name: 'GitHub', image: '/img/github.png' },
  { name: 'Java', image: '/img/javay.png' },
  { name: 'Android Studio', image: '/img/android.png' },
  { name: 'PostgreSQL', image: '/img/postgre.png' },
  { name: 'C', image: '/img/c.png' },
  { name: 'VS Code', image: '/img/vs.png' },
  { name: 'JavaScript', image: '/img/javascript.png' },
]
</script>
<template>
  <div>
    <AppNavbar />
    <div class="container2">
      <PageTitle title="Tech Stack" />
      <div class="grid">
        <TechStackCard
          v-for="technology in technologies"
          :key="technology.name"
          :name="technology.name"
          :image="technology.image"
        />
      </div>
    </div>
  </div>
</template>

