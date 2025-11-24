<script setup>

</script>

<template>
  <div>
    <h1>To Do <span>Application</span></h1>


    <nav>

    <!-- <a href="">Home</a> -->

    <router-link to="/">
      Home
    </router-link>
     |
    <router-link to="/about">
      About
    </router-link>

    </nav>

    <main>
      <router-view></router-view>
    </main>

  </div>
</template>

<style scoped>

div {
  max-width: 800px;
  margin: 0 auto;
  padding-top: 20px;
  border: 1px solid cadetblue;
  border-radius: 8px;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}

nav {
   text-align: center;
  margin-bottom: 10px;

  
}

span {
  color: cadetblue;
  font-weight: bold;
}

</style>
