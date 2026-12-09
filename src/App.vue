<script setup>
import { ref } from 'vue'

let price = 120;
let quantity = ref(1);

function increase(){
  quantity.value++;
}

function decrease(){
  if (quantity.value > 1){
  quantity.value--;
  }
}

function reset(){
  quantity.value = 1;
}
</script>

<template>
  <main class="shop">
    <h1>Vue shop</h1>
    <article class="product-card">
      <img src="./assets/images/1.jpg" alt="earphones"></img>
      <h2>Earphones</h2>
      <p class="description"> Bluetooth 5.4, up to 40 hours of work</p>
      <p class="price">$120</p>
      <div class="quantity">
        <span>Quantity</span>
        <button type="button" @click = 'decrease'>-</button>
        <span class="number">{{quantity}}</span>
        <button type="button" @click = 'increase'>+</button>
      </div>
      <p class="total">Total price: ${{price * quantity}}</p>
      <button class='reset' type="button" @click = 'reset'>Reset quantity</button>
    </article>
  </main>
</template>

<style scoped>
*{
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body{
  background-color: #f5f5f5;
  color: darkcyan;
}

.shop{
  max-width: 420px;
  margin: 40px auto;
  padding: 0 15px;
}

h1{
  text-align: center;
  color: darkcyan;
}

.product-card{
  padding: 20px;
  background-color: #fff;
  border-radius: 15px;
  box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
}

.product-card img{
  width: 100%;
  height: 220px;
  object-fit: contain;
  border-radius: 15px;
}

h2{
  font-size: 25px;
  margin: 20px 0 10px 0;
}

.description{
  font-size: 18px;
  color: #666;
  margin-bottom: 20px;
}

.price{
  font-size: 25px;
  font-weight: bold;
}

.quantity{
  display: flex;
  align-items: center;
  gap: 15px;
}

.quantity span:first-child{
  margin-right: auto;
}

button{
  border: 0;
  background-color: darkcyan;
  color: #fff;
  font-size: 15px;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
}

button:hover{
  background-color: #04b5b5;
}

.number{
  min-width: 25px;
  text-align: center;
  font-weight: bold;
}

.total{
  border-top: 1px solid #ccc;
  padding: 15px 0;
  margin: 20px 0;
  font-weight: bold;
  color: #666;
}

.reset{
   background: #666;

}
</style>
