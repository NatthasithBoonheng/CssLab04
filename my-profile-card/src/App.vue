<script setup>
import HelloWorld from './components/HelloWorld.vue'
import TheWelcome from './components/TheWelcome.vue'
import ProfileCard from './components/ProfileCard.vue';

function deleteLeft(){
  document.getElementById("left").remove()
}

function deleteRight(){
  document.getElementById("right").remove()
}

function deleteB(){
  document.getElementById("B").remove()
}



</script>

<template>
  <div class="flex flex-col items-center justify-center gap-8 min-h-screen bg-gray-950 pt-9 pb-30">
  <div id="left" class="fixed left-0 top-50"><img src="https://image.cdend.com/wp-content/uploads/2024/03/140x250-SEXYGAME66.gif" alt="HEllo"><button class=" bg-red-600 p-1 fixed top-50 left-0 text-white" @click="deleteLeft()">X</button></div> 
  <div id="right" class="fixed right-0 top-50"><img src="https://image.cdend.com/wp-content/uploads/2024/03/140x250-brazil999.gif" alt="HEllo"><button class=" bg-red-600 p-1 fixed top-50 right-0 text-white" @click="deleteRight()">X</button></div>
  <div class="z-1 fixed bottom-0"><img src="https://image.cdend.com/wp-content/uploads/2024/03/728x90-boston777.gif" alt="HEllo"></div>
  <div class="transition duration-300 hover:-translate-y-2 hover:shadow-2xl"><img src="https://image.cdend.com/wp-content/uploads/2024/03/728x200-lotto77.gif" alt="HEllo"></div>
  <div class="transition duration-300 hover:-translate-y-2 hover:shadow-2xl"><img src="https://image.cdend.com/wp-content/uploads/2024/03/728x200-ufazeed.gif" alt="HEllo"></div>
  <div class="transition duration-300 hover:-translate-y-2 hover:shadow-2xl"><img src="https://image.cdend.com/wp-content/uploads/2024/03/728x200-UFAC4.gif" alt="HEllo"></div>
  <ProfileCard 
  background="./src/assets/image.png"
  profileimg="./src/assets/mix.jpg"
  name="Natthasith Boonheng"
  subheading="Student, 20, SIT"
  Face="https://www.facebook.com/natthasith.boonheng.1/"
  Ig="https://www.instagram.com/mix_nsth_/"
  Git="https://github.com/NatthasithBoonheng" 
  />
  <ProfileCard 
  background="./src/assets/image.png"
  profileimg="./src/assets/ky.jpg"
  name="Jackkapong Karapinvong"
  subheading="Student, 20, SIT"
  Face="https://www.facebook.com/jackrapong.kornpinwong"
  Ig="https://www.instagram.com/lucky_.05._/"
  Git="https://github.com/Lucky265225" 
  />
  <ProfileCard 
  background="./src/assets/image.png"
  profileimg="./src/assets/fill.jpg"
  name="Pakin Siripat"
  subheading="Student, 20, SIT"
  Face="https://www.facebook.com/fil.pkf"
  Ig="https://www.instagram.com/imxfix_/"
  Git="https://github.com/filjukku"  
  />
  <div class=""><img src="https://image.cdend.com/wp-content/uploads/2024/03/728x200-SA1688.gif" alt="HEllo"></div>
  </div>
</template>

<style scoped>
header {
  line-height: 1.5;
}

.logo {
  display: block;
  margin: 0 auto 2rem;
}

@media (min-width: 1024px) {
  header {
    display: flex;
    place-items: center;
    padding-right: calc(var(--section-gap) / 2);
  }

  .logo {
    margin: 0 2rem 0 0;
  }

  header .wrapper {
    display: flex;
    place-items: flex-start;
    flex-wrap: wrap;
  }
}
</style>
