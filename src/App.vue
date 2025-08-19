<template>
  <Navbar />
  <router-view />
</template>

<script>
import Navbar from './pages/Frontend/navbar.vue';
export default {
  components: { Navbar }
};
</script>