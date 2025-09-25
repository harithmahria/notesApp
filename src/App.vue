<script setup>
import {ref}from "vue";

const showModal = ref(false)
const newNote = ref("")
const errorMessage = ref("")
const notes = ref([]);


function getRandomColor() {
  return "hsl(" + Math.random() * 360 + ", 100%, 75%)";
  return color;
}


const addNote = () => {
  if(newNote.value.length<10){
    return errorMessage.value = "Note need to be 10 charachters or more"
  }
  notes.value.push({
    id: Math.value,
    Text:newNote.value,
    date: new Date(),
    backgroundColor:getRandomColor()
  });

  showModal.value = false;
  newNote.value = ""
  errorMessage.value= ""
}
</script>
<template>
  <main>
    <div v-if="showModal" class="overlay">
    <div class="modal">
     
    <textarea v-model.trim="newNote" name="note" id="note" cols="30" rows="10"></textarea>
    <p v-if="errorMessage">{{ errorMessage }}</p>
     <button @click="addNote">Add Note</button>
       <button class="close"@click="showModal=false">close</button>
     </div>
     </div>
    <div class="container">
      <header>
        
        <h1>Notes {{showModal}}</h1>
        <button @click="showModal = true">+</button>
      </header>

      <div class="cards-container">
        <div v-for="note in notes"
        :key="note.id"
         class="card" 
         :style="{backgroundColor: note.backgroundColor}">
          <p class="main-text">{{ note.Text }}</p>
          <p class="date">{{ note.date.toLocaleDateString("en-US") }}</p>
        </div>

        
      </div>
    </div>
  </main>
</template>

<style>
/* ----------- Basis layout ----------- */
main {
  height: 100vh;
  width: 100vw;
}

.container {
  max-width: 1100px;
  margin: 0 auto;
  padding: 40px;
}

/* ----------- Header ----------- */
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

h1 {
  font-weight: bold;
  margin-bottom: 25px;
  font-size: 75px;
}

/* ----------- Knop ----------- */
header button {
  border: none;
  width: 60px;
  height: 60px;
  cursor: pointer;
  background-color: black;
  border-radius: 100%;
  color: white;
  font-size: 28px;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* ----------- Kaarten container ----------- */
.cards-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px; /* ruimte tussen kaarten */
}

/* ----------- Kaart ----------- */
.card {
  width: 250px;
  min-height: 180px;
  background-color: rgb(237, 182, 44);
  padding: 20px;
  border-radius: 15px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  box-shadow: 0px 5px 15px rgba(0,0,0,0.1);
}

/* ----------- Tekst & Datum ----------- */
.main-text {
  font-size: 14px;
  line-height: 1.4;
  margin-bottom: 10px;
}

.date {
  font-size: 14px;
  font-weight: bold;
}

.overlay{
  position: absolute;
  width: 100%;
  height: 100%;
  background-color: rgba(0,0,0,0.77);
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: center;
}
.modal{
  width: 750px;
  background-color: white;
  border-radius: 10px;
  padding: 30px;
  position: relative;
  display: flex;
  flex-direction: column;
}
.modal button{
  padding: 10px 20px;
  font-size: 20px;
  width: 100%;
  background-color: blueviolet;
  border: none;
  color: white;
  cursor: pointer;
  margin-top: 15px;
}
.modal .close{
  background-color: red;
  margin-top: 7px;
}
.modal p {
  color: red;
}
</style>
