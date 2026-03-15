<script setup>
import { ref } from 'vue';

  const colors = ["red", 'greenyellow', 'blue','deeppink','mediumorchid','yellow','indigo']

 const getRandomColor =() =>
 {
   return colors[Math.floor(Math.random()* colors.length)]
 }

 const mouse =(event)=>{
  event.target.style.background = getRandomColor()
  setTimeout(()=>{
    event.target.style.background = "gray"
  },1000)
 }
   let openD = ref(false);


   //----------------------------------------
   let openP = ref (false)
  
   const fruits = ref(["Яблоко", "Груша", "Персик", "Киви"]) 
   let text  = ref("");
  
</script>

<template>
  <header class="header">
    <a href="#" @click="openD = !openD">диско поле</a>
    <a href="#" @click="openP = !openP">Поиск</a>
  </header>
<div class="grid" v-if="openD">

  <div  v-for="el in 500"
  @mouseenter="mouse"
  style="background: gray; height: 50px;"
>
   
  </div>
</div>

<div class="fruits" v-if="openP">
<input v-model="text" placeholder="Поиск">
<div v-if="text">
  <div v-for="fruit in fruits" >
    <div v-if="fruit.toLowerCase().includes(text.toLowerCase())">
      {{ fruit }}
    </div>
  </div>
</div>
</div>
</template>

<style>
*{
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
.grid{
  display: grid;
  grid-template-columns: repeat(20,1fr);
  gap: 2px;
}
.header{
  background-color: rgb(28, 45, 45);
  padding: 20px 80px;
  display: flex;
  justify-content: space-around;
}
a{
  font-size: 30px;
  text-decoration: none;
  color: white;
}
a:hover{
  color: bisque;
}
.fruits{
  margin: 0 auto;
  border-radius: 10px;
  background-color: darkseagreen;
  padding: 10px;
  max-width: 250px;
  margin-top: 50px;
}
input{
  padding: 5px 30px;
  
}

</style>
