<template>
  <div class="networkError">
    <h1>Uh-Oh!</h1>

    <h3>
      It looks like you're experiencing some network issues, please take a breath and
      <a href="#" @click="$router.go(-1)">click here</a> to try again.
    </h3>
  </div>
</template>

<style scoped>
.networkError {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 50px 20px;
  text-align: center;
  min-height: 50vh;
}

h1 {
  color: #e74c3c;
  font-size: 3rem;
  margin-bottom: 20px;
}

h3 {
  color: #333;
  font-size: 1.2rem;
  line-height: 1.6;
  max-width: 600px;
}

a {
  color: #3498db;
  text-decoration: none;
  font-weight: bold;
  cursor: pointer;
}

a:hover {
  text-decoration: underline;
}
</style>