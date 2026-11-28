
<script setup lang="ts">
import { ref } from 'vue'

const isModalOpen = ref(false)
const selectedImage = ref('')

const openModal = (imageSrc: string) => {
  selectedImage.value = imageSrc
  isModalOpen.value = true
}

const closeModal = () => {
  isModalOpen.value = false
  selectedImage.value = ''
}

const url = useRequestURL()

const title = 'Certifications | Jan Ferdie Almario'
const description =
  'Certifications earned by Jan Ferdie Almario: Word Associate, PowerPoint Associate'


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
  ogImage: `${url.origin}/img/powerpoint.jpg`, 
  ogImageAlt: 'Microsoft Office Specialist Word Associate badge',
})

const certifications = [
  {
    title: 'Word',
    image: '/img/word.jpg',
    verificationUrl: 'https://www.certiport.com/portal/pages/credentialverification.aspx',
  },
  {
    title: 'PowerPoint',
    image: '/img/powerpoint.jpg',
    verificationUrl: 'https://www.certiport.com/portal/pages/credentialverification.aspx',
  },
]
</script>

<template>
  <div>
    <AppNavbar />
    <PageTitle title="Certifications" />

    <div class="certifications-section flex flex-wrap justify-center gap-10">
      <CertificationCard
        v-for="certification in certifications"
        :key="certification.title"
        :title="certification.title"
        :image="certification.image"
        :verification-url="certification.verificationUrl"
        @preview="openModal"
      />
    </div>

    <CertificationModal
      :open="isModalOpen"
      :image="selectedImage"
      @close="closeModal"
    />
  </div>
</template>


