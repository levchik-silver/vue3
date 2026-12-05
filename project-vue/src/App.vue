<!-- <template>
  <div class="student-card">
    <h1>Страница студентов</h1>
    <ul>
      <li><strong>Имя:</strong> {{ name }}</li>
      <li><strong>Город:</strong> {{ city }}</li>
       <li><strong>Возраст:</strong> {{ age }}</li>
      <li><strong>Направление обучения:</strong> {{ direction }}</li>
    </ul>
    <br>
    <ul>
      <li><strong>Имя:</strong> {{ name1 }}</li>
      <li><strong>Возраст:</strong> {{ age1 }}</li>
      <li><strong>Город:</strong> {{ city1 }}</li>
      <li><strong>Направление обучения:</strong> {{ direction1 }}</li>
    </ul>
      <br>
    <ul>
      <li><strong>Имя:</strong> {{ name2 }}</li>
      <li><strong>Возраст:</strong> {{ age2 }}</li>
      <li><strong>Город:</strong> {{ city2 }}</li>
      <li><strong>Направление обучения:</strong> {{ direction2 }}</li>
    </ul>
    <br>
    <ul>
      <li><strong>Имя:</strong> {{ name3 }}</li>
      <li><strong>Возраст:</strong> {{ age3 }}</li>
      <li><strong>Город:</strong> {{ city3 }}</li>
      <li><strong>Направление обучения:</strong> {{ direction3 }}</li>
    </ul>
    <br>
    <ul>
      <li><strong>Имя:</strong> {{ name4 }}</li>
      <li><strong>Возраст:</strong> {{ age4 }}</li>
      <li><strong>Город:</strong> {{ city4 }}</li>
      <li><strong>Направление обучения:</strong> {{ direction4 }}</li>
    </ul>
    <br>
    <ul>
      <li><strong>Имя:</strong> {{ name5 }}</li>
      <li><strong>Возраст:</strong> {{ age5 }}</li>
      <li><strong>Город:</strong> {{ city5 }}</li>
      <li><strong>Направление обучения:</strong> {{ direction5 }}</li>
    </ul>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const name = ref('Антон Мухов')
const age = ref(21)
const city = ref('Краснодар')
const direction = ref('Прогромирования')

const name1 = ref('А G H')
const age1 = ref(21)
const city1 = ref('Краснодар')
const direction1 = ref('Прогромирования')

const name2 = ref('R SDG EW')
const age2 = ref(21)
const city2 = ref('Краснодар')
const direction2 = ref('Прогромирования')
</script>

<style scoped>
.student-card {
  max-width: 400px;
  margin: 40px auto;
  padding: 24px;
  border: 1px solid #fafafa;
  border-radius: 12px;
  font-family: sans-serif;
  background: #000000;
}
.student-card h1 {
  font-size: 1.4rem;
  margin-bottom: 16px;
}
.student-card ul {
  list-style: none;
  padding: 0;
}
.student-card li {
  padding: 8px 0;
  border-bottom: 1px solid #ffffff;
}
.student-card strong {
  display: inline-block;
  width: 200px;
}
</style> -->

<!-- <script setup>
 import {ref, reactive} from 'vue'
 const items = ref ([1,2,3,4,5])
</script>
<template>
  <ul>
    <li v-for="(item,index) in items" :key="item.id">
      {{ index }}:{{ item }}
    </li>
  </ul>
</template> -->

<!-- <script setup>
 import {ref, reactive} from 'vue'
 const task = ref ([
  {id:1,text:"fff",done:false},
  {id:2,text:"ggg",done:true},
  {id:3,text:"ddd",done:false},
  ])
</script>
<template>
  <h1>мои дела</h1>
  <ul>
    <li v-for="task in task" :key="task.id">
      {{task.done?"Ok":"No"}} {{ task.text }}
    </li>
  </ul>
</template> -->


<!-- 
<script setup>

import{ref} from 'vue'
const tasks=ref([])
const newTask=ref('')
const filter = ref('')
const visibleTasks = computed(()=>{
  if(filter.value==='active')return tasks.value.filter(t=>!t.done)
  if(filter.value==='done')return tasks.value.filter(t=>t.done)
})
const stats = computed(()=>({
  total:tasks.value.length,
  done:tasks.value.filter(t=>t.done).length
}))
function addTask(){
    if(newTask.value.trim()==='')return
    tasks.value.push({
        id:Date.now(),
        text:newTask.value,
        done:false,
    })
    newTask.value=''
}
function removeTask(id){
    tasks.value=tasks.value.filter(t=>t.id!==id)
}
</script>

<template>
    <h1>мои дела</h1>
    <input v-model="newTask" placeholder="новое задание" @keyup.enter="addTask"/>
    <button @click="addTask">добавить</button>
    <button @click="filter='all'">все</button>
    <button @click="filter='active'">активные</button>
    <button @click="filter='done'">выполненые</button>
    <p>Выполнено: {{ stats.done }} из {{ stats.total }}</p>
    <ul>
        <li v-for="task in visibleTasks" :key="task.id">
          <input type="checkbox" v-model="task.done">
            {{ task.text }} <button @click="removeTask(task.id)">Удалить</button>
        </li>
    </ul>

</template>
<style scoped>
h1{
    color: blueviolet;
}
</style> -->


<!-- <script setup>
import { ref, computed } from 'vue'

const games = ref([
  { title: 'Minecraft',     easy: true,  done: true,  rating: 9.0 },
  { title: 'Stalker', easy: true,  done: true,  rating: 9.5 },
  { title: 'Portal 2',       easy: true,  done: false, rating: 9.7 },
  { title: 'Rust',  easy: false, done: false, rating: 9.8 },
  { title: 'Standoff2',     easy: false, done: false, rating: 9.6 }
])

const onlyEasy = ref(false)

const list = computed(() =>
  games.value
    .filter(g => !onlyEasy.value || g.easy)
    .sort((a, b) => b.rating - a.rating)
)

const percent = computed(() => {
  const done = games.value.filter(g => g.done).length
  return Math.round(done / games.value.length * 100)
})
</script>

<template>
  <h1>Мои игры</h1>

  <p>Пройдено: {{ percent }}%</p>
  <progress :value="percent" max="100"></progress>

  <p>
    <label>
      <input type="checkbox" v-model="onlyEasy" />
      Только для новичков
    </label>
  </p>

  <ul>
    <li v-for="(g, i) in list" :key="g.title">
      {{ i + 1 }}. {{ g.title }} — ⭐ {{ g.rating }}
      <button @click="g.done = !g.done">
        {{ g.done ? 'да' : 'нет' }}
      </button>
    </li>
  </ul>
</template>

<style>
body { font-family: sans-serif; max-width: 500px; margin: 30px auto; }
li { margin: 6px 0; }
progress { width: 100%; height: 14px; }
</style> -->
<!-- <script setup>
 import{ref,computed} from 'vue'
 const isVisible=ref(true)
 function hide(){
  isVisible.value=!isVisible.value
 }
</script>
<template>
  <p v-if="isVisible">
   ff
  </p>
 <button @click="hide">

 </button>
</template> -->
<!-- <script setup>
 import{ref,computed} from 'vue'
const temp = ref(25)
</script>
<template>
  <h2 v-if="temp<=15">
    🥶
  </h2>
  <h2 v-else-if="temp>35 || temp<25">
    тепло
  </h2>
  <h2 v-else>
    жарко
  </h2>
</template> -->


<!-- <script setup>
import{ref,computed} from 'vue'
const fruits=["яблоко","банан","апельсин"]
</script>
<template>
    <h2>
        Фрукты
    </h2>
    <h4 v-for="(fruit,index) in fruits">
        {{ index +1 }}-{{ fruit }}
    </h4>
</template>
<style scoped>
h1{
    color: blueviolet;
}
</style> -->

<!-- <script setup>
import{ref,computed} from 'vue'
const students=[
  {
    id:1,
    name:'Cheese',
    price:58
  },
  {
    id:2,
    name:'Bread',
    price:79
  },
  {
    id:3,
    name:'Lemon',
    price:12
  }
]
</script>
<template>
 <div class="card" v-for="student in students":key="student.id">
  
  <h2 >
    {{ student.name }}
  </h2>
  
  <p class="e">
 Price:{{ student.price }}
  </p>
 </div>
</template>
<style scoped>
h1{
    color: blueviolet;
}
.card{
  display: flex;
  justify-content: space-between;
  border: 1px solid black ;
  width: 100px;
  height: 123px;
}
.e{
 display: flex;
 justify-content: space-between;
}

</style> -->
<!-- <script setup>
import{ref,computed} from 'vue'
const students=[
  {
    id:1,
    name:'Aboba',
    pos:true
  },
  {
    id:2,
    age:'Aboba2',
     pos:false
  }
]
function addStudent(){
  students.value.push({
    id:3,
    name:"Aboba3"
  })
}
function deleteStudent(id){
  students.value=students.value.filter(student=>student.id!==id)
}
</script>
<template>
 <div v-for="student in students":key="student.id">
  <span v-if="student.pos">{{ student.name }}</span>
  <button @click="deleteStudent(student.id)">delete</button>
  <p v-for="(value,key) in student">
  {{ key }}:{{ value }}
  </p>
 </div>
 <button @click="addStudent">add</button>
</template>
<style scoped>
h1{
    color: blueviolet;
}


</style> -->

<!-- <script setup>
import{ref,computed} from 'vue'
const name = ref ('')
function showName(){
  alert(name.value)
}
</script>

<template>
  <input v-model="name" type="text" placeholder="inputname">
  <button @click="showName">Show</button>
</template> -->

<!-- <script setup>
import{ref,computed} from 'vue'
const age = ref (0)
const text = ref ('')
function showName(){
  alert(age.value+1)
}
function showText(){
  alert(text.value)
}
</script>

<template>
  <input v-model="age" type="number" placeholder="input age">
  <button @click="showName">Show</button>
  <textarea v-model="text"></textarea>
  <p>{{ text }}</p>
  <button @click="showText">Show</button>
</template> -->
<!-- <script setup>
import{ref,computed} from 'vue'
const age=ref(0)
const text=ref('')
const agree=ref('')
function showName(){
    alert(age.value+1)
}
function showText(){
    alert(text.value)
}
</script>
<template>
<label>
    <input v-model="agree" type="radio" value="aboba">
    я согласен
</label>
<p>{{ agree }}</p>
</template>
<style scoped>
h1{
    color: blueviolet;
}
</style> -->

<!-- <template>
  <div>
    <p>Имя: <input v-model="name" /></p>

    <p>Возраст: <input v-model.number="age" type="number" /></p>

    <p>
      Город:
      <select v-model="city">
        <option v-for="c in cities" :key="c">{{ c }}</option>
      </select>
    </p>

    <p>
      Направление:
      <label v-for="d in dirs" :key="d">
        <input v-model="dir" type="radio" :value="d" /> {{ d }}
      </label>
    </p>

    <p>
      Технологии:
      <label v-for="t in techs" :key="t">
        <input v-model="tech" type="checkbox" :value="t" /> {{ t }}
      </label>
    </p>

    <p>О себе: <textarea v-model="about"></textarea></p>

    <p>
      <label>
        <input v-model="ok" type="checkbox" /> Согласен с правилами
      </label>
    </p>

    <button :disabled="!ok" @click="show = true">Зарегистрироваться</button>

    <pre v-if="show">{{ { name, age, city, dir, tech, about } }}</pre>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const cities = ['Москва', 'Казань', 'Сочи']
const dirs = ['Вперед', 'назад']
const techs = ['Vue', 'JS', 'сss']

const name = ref('')
const age = ref(null)
const city = ref('')
const dir = ref('')
const tech = ref([])
const about = ref('')
const ok = ref(false)
const show = ref(false)
</script> -->

<!-- <script setup>
import{ref, computed} from 'vue'
const name = ref('')
const number = ref()
</script>
<template>
  <label>
    Имя
  <input type="text" v-model="name">
  <br>
  </label>
<label>
  Возвраст
  <input type="number" v-model="number">
</label>
<button :disabled="!name || !number" >reply</button>
</template> -->
 <!-- <script setup>
import{ref, computed} from 'vue'
const isDisable= ref(false)
function dispinput(){
  isDisable.value=!isDisable.value
}
</script>
<template>
  <label>
    Имя
  <input type="text" :disabled="isDisable">
  <br>
  </label>
<input @click="dispinput" type="checkbox" >{{ isDisable?'unblock' : 'block' }}</input>
</template>  -->


<!-- <script setup>
import{ref,computed} from 'vue'
const items=ref(["Aboba","bOb"])
const text=ref('')
function addItems(){
    items.value.push(text.value)
}
function deleteItems(id){
  items.value=items.value.filter(i=>item.id!==id)
}
</script>
<template>
    <ul>
        <li v-for="(item,index) in items":key="index">
            {{ item }}
        </li>
    </ul>
    <label>
        <input type="text" v-model="text">
        имя
    </label>

<button @click="addItems">
    добавить
</button>

</template>
<style scoped>
h1{
    color: blueviolet;
}
</style> -->

<!-- 
<script setup>
import { ref, computed } from 'vue'

const items = ref(["Aboba", "bOb"])
const text = ref('')


const users = ref([
  { id: 1, name: 'name1', salary: 100, age: 30 },
  { id: 2, name: 'name2', salary: 200, age: 40 }, 
  { id: 3, name: 'name3', salary: 300, age: 50 },
])


const addItems = () => {
  if (text.value.trim()) {
    items.value.push(text.value)
    text.value = ''
  }
}


const removeUser = (id) => {
  users.value = users.value.filter(user => user.id !== id)
}
</script>

<template>

  <ul>
    <li v-for="(item, index) in items" :key="index" @click="items.splice(index, 1)">
      {{ item }}
    </li>
  </ul>

  <label>
    <input type="text" v-model="text">
    имя
  </label>
  

  <button @click="addItems">добавить</button>

  <hr>


  <h3>Список работников</h3>
  <table border = "1">
    <thead>
      <tr>
        <th>ID</th>
        <th>Имя</th>
        <th>Зарплата</th>
        <th>Возраст</th>
        <th>Действие</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="user in users" :key="user.id">
        <td>{{ user.id }}</td>
        <td>{{ user.name }}</td>
        <td>{{ user.salary }}</td>
        <td>{{ user.age }}</td>
        <td>
          <button @click="removeUser(user.id)">Удалить</button>
        </td>
      </tr>
    </tbody>
  </table>
</template>

<style scoped>
  h1 {
    color: blueviolet;
  }
  table {
    width: 100%;
    border-collapse: collapse;
  }
  th, td {
    padding: 8px;
    text-align: left;
    border: 1px solid #ccc;
  }
  th {
    background-color: #f5f5f5;
  }
</style> -->

<!-- <script setup>
import{ref,computed} from 'vue'
const active = ref(true)
</script>
<template>
  <div :class="{active}">
     user
  </div>
  <button @click="active=!active">
    change style
  </button>
</template>
<style scoped>
div{
  width:200px;
  padding: 20px;
  background: gray;
}
.active{
  background: greenyellow;
  color: aliceblue;
  font-weight: bold;
}
</style> -->

<!-- <script setup>
import{ref,computed} from 'vue'
const isActive = ref(true)
const hasError = ref(false)
</script>
<template>
  <p :class="isActive?'success':'error'">
  gg
  </p>


</template>
<style scoped>
.success{
  background: rgb(174, 255, 0);
}
.error{
  color: brown;
}
</style> -->

<!-- <script setup>
import{ref,computed} from 'vue';
const wokup = ref(true)
const disable = ref(false)
const employees=ref([
  {
    id:1,
    name:"aboba",
    active:true
  },
  {
    id:2,
    name:"aboba2",
    active:false
  }
])
</script>
<template>
  <div v-for="employye in employees":key="employye.id" class="employee" :class="{working:employye.active,nerab:!employye.active}">
    {{ employye.name }}
    <span v-if="employye.active">workig</span>
    <span v-else>leave</span>
     <button @click="employye.active=!employye.active">удалить:работать</button>
  </div>

  

</template>
<style scoped>
.employee{
  width: 200px;
  padding: 15px;
  margin: 10px;
  border: 1px border black;
  
}
.working{
  background-color: brown;
  color: black;
}
.nerab{
  background-color: aqua;
  color:aliceblue
}
</style> -->
<!-- <script setup>
import {ref,computed} from 'vue'
const name=ref('')
const age= ref (0)
function Send (){
  console.log(name.value)
  console.log(age.value)
}
</script>
<template>
  <form @submit.prevent="Send">
   <input
   v-model="name"
   type="text"
   placeholder="Enter name"
   >
    <input
   v-model="age"
   type="number"
   placeholder="Enter age"
   >
   <input type="checkbox" v-model="agree">
   <button type="submit">Press</button>
  </form>
</template> -->


<!-- <script setup>
import { ref, computed } from 'vue'
const num=ref('')
const result=ref(0)
function calc(){
  result.value=num.value*num.value
}
</script>
<template>
  <input type="number"
  v-model.number="num"
  placeholder="введите число">
      <button @click="calc">
        Вычислить квадрат
      </button>
      <p>
         результат: {{ result }}
      </p>
  </template>
<style scoped>

</style> -->


<!-- <script setup>
import { ref, computed } from 'vue'
const city=ref('')
</script>
<template>
 <select v-model="city">
  <option value="">choose your city</option>
  <option value="Krasnodar">Krasnodar</option>
  <option value="Moscow">Moscow</option>
  <option value="Sochy">Sochy</option>
 </select>
 <p>
  you're choose:{{ city }}
 </p>
  </template>
<style scoped>

</style> -->

<!--  <script setup>
import { ref, computed } from 'vue'
const cities=[
  "Krasnodar",
  "sochi",
  "Moscow",
  "peter"
]
const month=[
  'Январь',
  'Февраль',
  'Март',
  ''
]
const city=ref('')
</script>
<template>
  <select v-model="city">
    <option value="">choose your city</option>
    <option v-for="item in cities":key='item':value="item">{{ item }}</option>
  </select>
   <p>
    you're choose: {{city}} 
  </p>
  </template>
 
<style scoped>

</style>-->

<!-- <script setup>
import { ref, computed } from 'vue'
import GameCard from './GameCard.vue'
import GameForm from './GameForm.vue'
const games = ref([
  {
    id: 1,
    title: 'Minecraft',
    genre: 'Sandbox',
    platform: 'PC',
    year: 2011,
    rating: 9,
    completed: true,
    favorite: true,
  },
  {
    id: 2,
    title: 'The Witcher 3: Wild Hunt',
    genre: 'RPG',
    platform: 'PC',
    year: 2015,
    rating: 10,
    completed: false,
    favorite: true,
  },
  {
    id: 3,
    title: 'God of War',
    genre: 'Action-Adventure',
    platform: 'PlayStation',
    year: 2018,
    rating: 9,
    completed: false,
    favorite: false,
  },
  {
    id: 4,
    title: 'Hades',
    genre: 'Roguelike',
    platform: 'PC',
    year: 2020,
    rating: 8,
    completed: true,
    favorite: false,
  },
  {
    id: 5,
    title: 'Zelda: Breath of the Wild',
    genre: 'Adventure',
    platform: 'Nintendo Switch',
    year: 2017,
    rating: 10,
    completed: false,
    favorite: true,
  },
])

const searchQuery = ref('')
const filterMode = ref('all')
const showForm = ref(false)
const editingGame = ref(null)

function nextId() {
  if (games.value.length === 0) return 1
  return Math.max(...games.value.map((g) => g.id)) + 1
}

function openAddForm() {
  editingGame.value = null
  showForm.value = true
}

function openEditForm(game) {
  editingGame.value = { ...game }
  showForm.value = true
}

function saveGame(data) {
  if (data.id) {
    const index = games.value.findIndex((g) => g.id === data.id)
    if (index !== -1) {
      games.value[index] = { ...data }
    }
  } else {
    games.value.push({ ...data, id: nextId() })
  }
  showForm.value = false
  editingGame.value = null
}

function removeGame(id) {
  if (confirm('Удалить игру из библиотеки?')) {
    games.value = games.value.filter((g) => g.id !== id)
  }
}

function toggleCompleted(id) {
  const game = games.value.find((g) => g.id === id)
  if (game) game.completed = !game.completed
}

function toggleFavorite(id) {
  const game = games.value.find((g) => g.id === id)
  if (game) game.favorite = !game.favorite
}

const filteredGames = computed(() => {
  const query = searchQuery.value.trim().toLowerCase()

  return games.value.filter((g) => {
    const matchSearch =
      query === '' ||
      g.title.toLowerCase().includes(query) ||
      g.genre.toLowerCase().includes(query) ||
      g.platform.toLowerCase().includes(query)

    const matchFilter =
      filterMode.value === 'all' ||
      (filterMode.value === 'completed' && g.completed) ||
      (filterMode.value === 'uncompleted' && !g.completed) ||
      (filterMode.value === 'favorite' && g.favorite)

    return matchSearch && matchFilter
  })
})

const stats = computed(() => {
  return {
    total: games.value.length,
    completed: games.value.filter((g) => g.completed).length,
    favorite: games.value.filter((g) => g.favorite).length,
  }
})
</script>

<template>
  <div>
    <h1>GameHub — Моя библиотека игр</h1>

    <div>
      <p>Всего игр: {{ stats.total }}</p>
      <p>Пройдено: {{ stats.completed }}</p>
      <p>В избранном: {{ stats.favorite }}</p>
    </div>

    <div>
      <input v-model="searchQuery" type="text" placeholder="Поиск по названию, жанру, платформе" />

      <select v-model="filterMode">
        <option value="all">Все игры</option>
        <option value="completed">Пройденные</option>
        <option value="uncompleted">Непройденные</option>
        <option value="favorite">Избранные</option>
      </select>

      <button @click="openAddForm">+ Добавить игру</button>
    </div>

    <div v-if="filteredGames.length === 0">
      <p>Игр не найдено</p>
    </div>

    <div v-else>
      <GameCard
        v-for="game in filteredGames"
        :key="game.id"
        :game="game"
        @edit="openEditForm"
        @remove="removeGame"
        @toggle-completed="toggleCompleted"
        @toggle-favorite="toggleFavorite"
      />
    </div>

    <GameForm
      v-if="showForm"
      :game="editingGame"
      @save="saveGame"
      @cancel="showForm = false"
    />
  </div>
</template>

-->
<!--<script setup>
import { ref, computed } from 'vue'

const notes = ref([])
const currentId = ref(null)
const currentText = ref('')
const search = ref('')

const filteredNotes = computed(() => {
  return notes.value.filter(n => 
    n.text.toLowerCase().includes(search.value.toLowerCase())
  )
})

function addNote() {
  const id = Date.now()
  notes.value.push({ id, text: '' })
  currentId.value = id
  currentText.value = ''
}

function openNote(note) {
  currentId.value = note.id
  currentText.value = note.text
}

function updateNote() {
  const note = notes.value.find(n => n.id === currentId.value)
  if (note) note.text = currentText.value
}

function deleteNote() {
  notes.value = notes.value.filter(n => n.id !== currentId.value)
  currentId.value = null
  currentText.value = ''
}
</script>

<template>
  <div>
    <h2>Блокнот</h2>

    <div>
      <input v-model="search" placeholder="Поиск...">
      <button @click="addNote">+ Новая запись</button>
    </div>

    <ul>
      <li 
        v-for="note in filteredNotes" 
        :key="note.id" 
        @click="openNote(note)"
      >
        {{ note.text || "Без названия" }}
      </li>
    </ul>

    <textarea 
      v-model="currentText" 
      @input="updateNote"
      placeholder="Текст записи..."
    ></textarea>
    <br>
    <button v-if="currentId" @click="deleteNote">Удалить</button>
  </div>
</template> бллокнот дх -->
<script setup>
import { ref, computed, onMounted, onBeforeUnmount } from 'vue'

const navLinks = ['Главная', 'Традиции', 'Подарки', 'Галерея', 'Пожелания']
const activeLink = ref('Главная')


const now = ref(new Date())
let timerId = null
onMounted(() => {
  timerId = setInterval(() => (now.value = new Date()), 1000)
})
onBeforeUnmount(() => clearInterval(timerId))

const diff = computed(() => {
  const target = new Date(2027, 0, 1, 0, 0, 0)
  let s = Math.max(0, Math.floor((target - now.value) / 1000))
  const days = Math.floor(s / 86400); s %= 86400
  const hours = Math.floor(s / 3600); s %= 3600
  const minutes = Math.floor(s / 60)
  const seconds = s % 60
  return [
    { value: days, label: 'Дней' },
    { value: hours, label: 'Часов' },
    { value: minutes, label: 'Минут' },
    { value: seconds, label: 'Секунд' },
  ].map(t => ({ ...t, value: String(t.value).padStart(2, '0') }))
})


const traditions = [
  {
    title: 'Украшение ёлки',
    text: 'Создаём атмосферу праздника',
   
    img: 'https://masterpiecer-images.s3.yandex.net/3993bccfb7a311efbc892652804b2160:1'
  },
  {
    title: 'Праздничный стол',
    text: 'Любимые блюда на Новый год',
   
    img: 'https://i.pinimg.com/originals/e2/ac/48/e2ac48d564f2ebef2e2378687dc60630.jpg?nii=t'
  },
  {
    title: 'Новогодние развлечения',
    text: 'Игры, фильмы и весёлые идеи',
   
    img: 'https://cdnn1.img.sputnik.tj/img/07e9/0c/0a/1073682135_414:0:2462:2048_1920x0_80_0_0_daae834689ffd5b1c8c314fe16f3870e.jpg'
  },
]

const gifts = [
  {
    title: 'Для дома',
    text: 'Уют и тепло',
   
    img: 'https://goods-photos.static1-sima-land.com/items/4379225/2/1600.jpg?v=1635148509'
  },
  {
    title: 'Гаджеты',
    text: 'Современные подарки',
    
    img: 'https://avatars.mds.yandex.net/get-mpic/12841286/2a000001967e4f4ee646592cce2191e3bb50/orig'
  },
  {
    title: 'Своими руками',
    text: 'Подарки с душой',
   
    img: 'https://ir.ozone.ru/s3/multimedia-p/6844233625.jpg'
  },
  {
    title: 'Для близких',
    text: 'Приятные сюрпризы',
    // Флакон духов и декор — как на макете
    img: 'https://ir.ozone.ru/s3/multimedia-m/c600/6236304814.jpg'
  },
]

const gallery = [
  'https://i.pinimg.com/originals/7d/78/9e/7d789e1149c81d4d1ca0e2efcb5d560e.jpg?nii=t',
  'https://i.pinimg.com/originals/5e/30/00/5e30002d9d3d4a2d819c10eee793ed49.jpg',
  'https://i.pinimg.com/474x/8b/b5/ea/8bb5ea750bcfc32a1412b862d2dc4d66.jpg?nii=t',
  'https://i.pinimg.com/736x/70/98/a4/7098a43cb22746d5cc390c04121c202e.jpg',
  'https://i.pinimg.com/originals/02/d5/00/02d50099379ead47f9151bb475148e50.jpg?nii=t',
  'https://i.pinimg.com/originals/22/c5/fe/22c5fef67c95b73cebf46bc55f043e51.jpg?nii=t',
  'https://i.pinimg.com/originals/3e/e2/9a/3ee29acfb530a751736414291729524e.jpg?nii=t',
  'https://avatars.mds.yandex.net/i?id=a98f2b73d78c60fa595c10e0dbf99250_l-4405396-images-thumbs&n=13',
  'https://i.pinimg.com/736x/e1/b2/82/e1b2821889b86822974f2f6e02b538f7.jpg',
  'https://i.pinimg.com/736x/7f/1e/0a/7f1e0a57a7f00ccf7822082615cdd0f4.jpg',
]
const galleryStart = ref(0)
const visibleCount = 5
const pages = computed(() => Math.max(1, gallery.length - visibleCount + 1))
const visibleGallery = computed(() => {
  const visibleGallery = computed(() => {
  const out = []
  for (let i = 0; i < visibleCount; i++) out.push(gallery[(galleryStart.value + i) % gallery.length])
  return out
})
})
const move = dir => {
  galleryStart.value = (galleryStart.value + dir + pages.value) % pages.value
}


const wishes = [
  'Пусть 2027 год принесёт яркие события, счастье и исполнение самых заветных желаний!',
  'Желаю, чтобы каждый день нового года был наполнен теплом, улыбками близких и удачей!',
  'Пусть в новом году всё задуманное сбудется, а дом всегда будет полон уюта и смеха!',
  'Здоровья, вдохновения и смелых мечтаний! Новый год — время новых возможностей!',
  'Желаю, чтобы 2027 стал годом, когда всё сложилось именно так, как вы хотите!',
  'Пусть все твои планы и цели реализуются легко и успешно.',
  'В 2027 году пусть твои близкие всегда будут рядом и поддерживают во всех начинаниях.',
  'Желаю, чтобы в твоей жизни было больше ярких моментов и незабываемых впечатлений.',
  'Желаю, чтобы 2027 год стал годом новых открытий и достижений!',
  'Пусть каждый день будет наполнен радостью и позитивом.'
]
const wish = ref(wishes)
const newWish = () => {
  wish.value = wishes[Math.floor(Math.random() * wishes.length)]
}


const goTo = id => {
  document.getElementById(id)?.scrollIntoView({ behavior: 'smooth' })
}
</script>

<template>
  <div class="page">

    <header class="header">
      <div class="container header-inner">
        <a class="logo" href="#" @click.prevent="goTo('hero')">
          <span class="logo-icon">🎄</span> Новый год
        </a>
        <nav class="nav">
          <a
            v-for="link in navLinks"
            :key="link"
            href="#"
            :class="{ active: activeLink === link }"
            @click.prevent="activeLink = link; goTo(link.toLowerCase())"
          >{{ link }}</a>
        </nav>
        <div class="header-actions">
          <button class="icon-btn" aria-label="Поиск">
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="11" cy="11" r="7"/><path d="m20 20-3.5-3.5"/></svg>
          </button>
          <button class="btn-gift">🎁 Подарки</button>
        </div>
      </div>
    </header>


    <section id="главная" class="hero">
      <div class="container hero-content">
        <p class="hero-eyebrow"><span class="line"></span> С НАСТУПАЮЩИМ!</p>
        <h1 class="hero-title">Новый год —
время новых
возможностей</h1>
        <p class="hero-text">Пусть 2027 год принесёт яркие события,
счастье, успех и исполнение желаний!</p>
        <div class="hero-buttons">
          <button class="btn-red" @click="goTo('пожелания')">Загадать желание →</button>
        </div>
      </div>
    </section>


    <section class="countdown" :style="{ backgroundImage: `url(\${gallery})` }">
      <div class="countdown-overlay">
        <div class="container">
          <h2 class="countdown-title">До Нового года 2027 осталось</h2>
          <div class="countdown-row">
            <span class="flake">❄</span>
            <div v-for="t in diff" :key="t.label" class="time-box">
              <div class="time-value">{{ t.value }}</div>
              <div class="time-label">{{ t.label }}</div>
            </div>
            <span class="flake">❄</span>
          </div>
        </div>
      </div>
    </section>

    <section id="традиции" class="section container">
      <h2 class="section-title">Новогодние традиции</h2>
      <p class="section-sub">Идеи, которые создают праздничное настроение</p>
      <div class="cards-3">
        <article v-for="t in traditions" :key="t.title" class="card dark">
          <img :src="t.img" :alt="t.title" loading="lazy">
          <div class="card-overlay">
            <div>
              <h3>{{ t.title }}</h3>
              <p>{{ t.text }}</p>
            </div>
            <span class="arrow">→</span>
          </div>
        </article>
      </div>
    </section>


    <section id="подарки" class="section container">
      <h2 class="section-title">Идеи подарков</h2>
      <p class="section-sub">Подборка универсальных подарков для родных и друзей</p>
      <div class="cards-4">
        <article v-for="g in gifts" :key="g.title" class="card light">
          <img :src="g.img" :alt="g.title" loading="lazy">
          <div class="card-body">
            <div>
              <h3>{{ g.title }}</h3>
              <p>{{ g.text }}</p>
            </div>
            <span class="arrow">→</span>
          </div>
        </article>
      </div>
    </section>


    <section id="галерея" class="section container">
      <h2 class="section-title">Зимняя галерея</h2>
      <p class="section-sub">Атмосферные кадры зимы и новогоднего настроения</p>
      <div class="gallery">
        <button class="gal-btn" aria-label="Назад" @click="move(-1)">‹</button>
        <div class="gallery-track">
          <img v-for="(src, i) in visibleGallery" :key="src + i" :src="src" alt="Зимний кадр" loading="lazy">
        </div>
        <button class="gal-btn" aria-label="Вперёд" @click="move(1)">›</button>
      </div>
      <div class="dots">
        <span v-for="p in pages" :key="p" class="dot" :class="{ on: p - 1 === galleryStart }" />
      </div>
    </section>


    <section id="пожелания" class="section container">
      <div class="wish-banner">
        <img class="wish-img" src="https://avatars.mds.yandex.net/i?id=99e2e6b3f378fe5e361d2d86ce7affb1_l-16455430-images-thumbs&n=13" alt="Подарок">
        <div class="wish-content">
          <h2>Новогоднее пожелание</h2>
          <p class="wish-sub">Получи своё уникальное пожелание на 2027 год</p>
          <p class="wish-text">{{ wish }}</p>
          <button class="btn-white" @click="newWish">✨ Сгенерировать пожелание</button>
        </div>
        <span class="wish-flake big">❄</span>
        <span class="wish-flake small">❄</span>
      </div>
    </section>


    <footer class="footer">
      <div class="container footer-grid">
        <div>
          <p class="logo footer-logo"><span class="logo-icon">🎄</span> Новый год</p>
          <p class="footer-text">Тематический сайт о празднике,
 традициях и новогоднем настроении.</p>
        </div>
        <div>
          <h4>Навигация</h4>
          <a v-for="l in ['Главная', 'Традиции', 'Подарки']" :key="l" href="#" @click.prevent="goTo(l.toLowerCase())">{{ l }}</a>
        </div>
        <div>
          <h4>Разделы</h4>
          <a v-for="l in ['Галерея', 'Пожелания', 'О проекте']" :key="l" href="#" @click.prevent="goTo(l.toLowerCase())">{{ l }}</a>
        </div>
        <div>
          <h4>Мы в соцсетях</h4>
          <div class="socials">
            <a href="#" aria-label="ВКонтакте">VK</a>
            <a href="#" aria-label="Telegram">✈</a>
            <a href="#" aria-label="YouTube">▶</a>
          </div>
        </div>
      </div>
      <div class="container footer-bottom">
        <span>© 2026 Новый год. Все права защищены.</span>
        <span>С наступающим 2027 годом! ❄</span>
      </div>
    </footer>
  </div>
</template>

<style scoped>

* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'Segoe UI', Roboto, Arial, sans-serif; }
img { display: block; width: 100%; height: 100%; object-fit: cover; }
button { font: inherit; cursor: pointer; border: none; }
a { text-decoration: none; color: inherit; }
.container { max-width: 1180px; margin: 0 auto; padding: 0 20px; }
.page { color: #22262b; background: #f5f5f2; }


.header { position: sticky; top: 0; z-index: 50; background: #1d1f24; color: #fff; }
.header-inner { display: flex; align-items: center; justify-content: space-between; height: 60px; }
.logo { font-size: 18px; font-weight: 700; display: flex; align-items: center; gap: 8px; }
.nav { display: flex; gap: 28px; }
.nav a { font-size: 14px; color: #cfd2d8; padding: 6px 0; border-bottom: 2px solid transparent; transition: .2s; }
.nav a:hover, .nav a.active { color: #fff; border-color: #c22a3a; }
.header-actions { display: flex; align-items: center; gap: 12px; }
.icon-btn { background: none; color: #fff; display: grid; place-items: center; padding: 6px; }
.btn-gift { background: #b8243a; color: #fff; font-size: 14px; padding: 9px 18px; border-radius: 8px; transition: .2s; }
.btn-gift:hover { background: #d33149; }


.hero {
  min-height: 440px; display: flex; align-items: center;
  background:
    linear-gradient(90deg, rgba(18,24,34,.88) 0%, rgba(18,24,34,.55) 45%, rgba(18,24,34,.15) 100%),
    url('https://i.pinimg.com/originals/d1/fe/77/d1fe7719ebdc8e0743918e954ba85fea.jpg') center/cover;
  color: #fff;
}
.hero-content { padding: 70px 20px; }
.hero-eyebrow { display: flex; align-items: center; gap: 12px; font-size: 12px; letter-spacing: 2px; color: #e3b7bd; margin-bottom: 18px; }
.hero-eyebrow .line { width: 44px; height: 2px; background: #c22a3a; }
.hero-title { font-size: 44px; line-height: 1.15; margin-bottom: 18px; }
.hero-text { color: #cfd2d8; margin-bottom: 28px; line-height: 1.6; }
.hero-buttons { display: flex; gap: 14px; flex-wrap: wrap; }
.btn-red { background: #b8243a; color: #fff; padding: 13px 26px; border-radius: 8px; font-size: 15px; transition: .2s; }
.btn-red:hover { background: #d33149; }
.btn-outline { background: rgba(255,255,255,.08); color: #fff; padding: 13px 26px; border-radius: 8px; font-size: 15px; border: 1px solid rgba(255,255,255,.35); transition: .2s; }
.btn-outline:hover { background: rgba(255,255,255,.18); }


.countdown { background: url('https://images.unsplash.com/photo-1481444984036-c45a43b59b3a?w=1600&q=80') center/cover; }
.countdown-overlay { background: rgba(238,242,246,.88); padding: 42px 0 50px; }
.countdown-title { text-align: center; font-size: 26px; margin-bottom: 26px; font-family: Georgia, 'Times New Roman', serif; }
.countdown-row { display: flex; justify-content: center; align-items: center; gap: 22px; flex-wrap: wrap; }
.flake { color: #c22a3a; font-size: 20px; }
.time-box { background: rgba(255,255,255,.85); border-radius: 12px; padding: 18px 28px; text-align: center; min-width: 96px; box-shadow: 0 4px 14px rgba(30,40,60,.08); }
.time-value { font-family: Georgia, serif; font-size: 34px; font-weight: 700; color: #b8243a; }
.time-label { font-size: 13px; color: #6b7077; margin-top: 4px; }


.section { padding: 52px 20px 20px; }
.section-title { text-align: center; font-family: Georgia, serif; font-size: 30px; margin-bottom: 6px; }
.section-sub { text-align: center; color: #6b7077; margin-bottom: 30px; font-size: 15px; }


.cards-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
.cards-4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; }
.card { border-radius: 14px; overflow: hidden; position: relative; min-height: 220px; transition: transform .25s, box-shadow .25s; }
.card:hover { transform: translateY(-4px); box-shadow: 0 12px 26px rgba(20,25,35,.18); }
.card.dark::after { content: ''; position: absolute; inset: 0; background: linear-gradient(180deg, transparent 30%, rgba(10,14,20,.85)); }
.card-overlay, .card-body { position: absolute; left: 0; right: 0; bottom: 0; display: flex; justify-content: space-between; align-items: flex-end; padding: 16px; z-index: 1; }
.card.dark h3, .card.dark p { color: #fff; }
.card.dark h3 { font-size: 18px; margin-bottom: 4px; }
.card.dark p, .card-body p { font-size: 13px; color: #6b7077; }
.card-body h3 { font-size: 16px; margin-bottom: 4px; }
.arrow { width: 34px; height: 34px; border-radius: 50%; display: grid; place-items: center; flex-shrink: 0; transition: .2s; }
.card.dark .arrow { border: 1px solid rgba(255,255,255,.6); color: #fff; }
.card.light { background: #fff; box-shadow: 0 4px 14px rgba(30,40,60,.08); }
.card.light .arrow { border: 1px solid #d6d9de; color: #444; }
.card.light:hover .arrow, .card.dark:hover .arrow { background: #b8243a; border-color: #b8243a; color: #fff; }
.card.light img { height: 170px; }
.card-body { position: static; padding: 14px 16px; }


.gallery { display: flex; align-items: center; gap: 12px; }
.gallery-track { display: grid; grid-template-columns: repeat(5, 1fr); gap: 14px; flex: 1; }
.gallery-track img { height: 170px; border-radius: 12px; transition: transform .25s; }
.gallery-track img:hover {

transform: scale(1.03); }
.gal-btn { width: 38px; height: 38px; border-radius: 50%; background: #fff; color: #444; border: 1px solid #dfe2e6; font-size: 20px; flex-shrink: 0; transition: .2s; }
.gal-btn:hover { background: #b8243a; color: #fff; border-color: #b8243a; }
.dots { display: flex; justify-content: center; gap: 8px; margin-top: 20px; }
.dot { width: 8px; height: 8px; border-radius: 50%; background: #cfd2d8; }
.dot.on { background: #b8243a; }


.wish-banner { position: relative; border-radius: 18px; overflow: hidden; background: linear-gradient(100deg, #7a1220, #b8243a); color: #fff; display: flex; align-items: center; min-height: 230px; padding-left: 40%; }
.wish-img { position: absolute; left: 0; top: 0; bottom: 0; width: 40%; object-fit: cover; -webkit-mask-image: linear-gradient(90deg, #000 70%, transparent); mask-image: linear-gradient(90deg, #000 70%, transparent); }
.wish-content { position: relative; z-index: 1; padding: 34px; max-width: 520px; }
.wish-content h2 { font-family: Georgia, serif; font-size: 28px; margin-bottom: 6px; }
.wish-sub { color: #f2d4d8; margin-bottom: 12px; }
.wish-text { margin-bottom: 20px; font-size: 15px; line-height: 1.5; min-height: 44px; }
.btn-white { background: #fff; color: #7a1220; font-weight: 600; padding: 12px 24px; border-radius: 8px; font-size: 15px; transition: .2s; }
.btn-white:hover { background: #f6e7e9; }
.wish-flake { position: absolute; color: rgba(255,255,255,.35); }
.wish-flake.big { right: 40px; top: 30px; font-size: 56px; }
.wish-flake.small { right: 120px; bottom: 30px; font-size: 28px; }


.footer { background: #1d1f24; color: #cfd2d8; margin-top: 50px; }
.footer-grid { display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 30px; padding: 44px 20px; }
.footer-logo { color: #fff; margin-bottom: 12px; }
.footer-text { font-size: 14px; line-height: 1.6; }
.footer h4 { color: #fff; font-size: 14px; margin-bottom: 14px; }
.footer a { display: block; font-size: 14px; margin-bottom: 10px; transition: .2s; }
.footer a:hover { color: #fff; }
.socials { display: flex; gap: 10px; }
.socials a { width: 36px; height: 36px; border-radius: 50%; background: #2c2f36; display: grid !important; place-items: center; margin: 0; font-size: 13px; }
.socials a:hover { background: #b8243a; }
.footer-bottom { display: flex; justify-content: space-between; gap: 16px; flex-wrap: wrap; padding: 18px 20px; border-top: 1px solid #2c2f36; font-size: 13px; color: #8b9098; }


</style>
