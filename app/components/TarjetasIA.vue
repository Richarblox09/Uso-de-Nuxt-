<template>
  <div class="ai-card">
    <NuxtLink to="/page1">
      <img src="/Chat.png" alt="ChatGPT AI" width="300" />
    </NuxtLink>
    <div class="ai-info">
      <h2>ChatGPT AI</h2>
      <ul>
        <li>
          <p>Haz Click en la Imagen para Acceder a la Informacion</p>
        </li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
.ai-card {
  background-color: rgb(0, 0, 0);
  color: rgb(0, 0, 0);
  width: 300px;
  height: 150px;
  flex-direction: row;
  display: flex;
  align-items: center;
  gap: 20px;
  margin-bottom: 40px;
  border: 5px solid #A855F7;
  border-radius: 15px;
}

.ai-card:hover {
  background-color: #330363;
  border-color: #C084FC;
  transform: scale(1.03);
  box-shadow: 0px 1px 35px #A855F7;
}

.ai-info {
  min-width: 785px;
  min-height: 120px;
  padding: 20px;
  background-color: #000000;
  border: 1px solid #B9B6CA;
  border-radius: 15px;
}

.ai-info h2 {
  color: white;
  white-space: nowrap;
}
</style>