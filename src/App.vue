<template>
  <div class="container" v-if="getFullWeather">
    <Navbar/>
    <Main/>
  </div>
  <div class="loading" v-else>
    <div class="loader"></div>
  </div>
  <Modal/>
</template>

<script>
import Navbar from "@/components/Navbar.vue";
import Main from "@/components/Main.vue";
import Modal from "@/components/Modal.vue";
import { mapActions, mapGetters } from "vuex";
export default {
  components: {
    Navbar,
    Main,
    Modal
  },
  methods: {
    ...mapActions(['getWeather'])
  },
  computed: {
    ...mapGetters(['getFullWeather'])
  },
  mounted(){
    this.getWeather('Tashkent')
  }
}
</script>

<style>
.loading{
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 25px;
  font-weight: 700;
}

.loader {
  width: 70px;
  aspect-ratio: 1;
  border-radius: 50%;
  border: 8px solid;
  border-color: rgba(71, 147, 255, 1) #0000;
  animation: l1 1s infinite;
}
@keyframes l1 {to{transform: rotate(.5turn)}}
</style>