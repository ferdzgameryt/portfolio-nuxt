<script setup>
const url = useRequestURL()


const title = 'Home | Jan Ferdie Almario'
const description =
  'Explore the personal portfolio of Jan Ferdie Almario, featuring his background, technical skills, and certifications as a Bachelor of Science in Information Technology student.'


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
  ogImage: `${url.origin}/img/myface.jpg`, 
  ogImageAlt: 'Jan Ferdie Almario personal portfolio website preview',
})
</script>

<template>
  <div class="home-page">
    <AppNavbar />

    <div class="container">
      <HomeProfile />
      <HomeNavigation />
    </div>
  </div>
</template>
