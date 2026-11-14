<script setup>
import { ref, onMounted } from 'vue'

const props = defineProps({
  game: {
    type: Object,
    default: null,
  },
})

const emit = defineEmits(['save', 'cancel'])

const title = ref('')
const genre = ref('')
const platform = ref('')
const year = ref(new Date().getFullYear())
const rating = ref(5)
const completed = ref(false)
const favorite = ref(false)

onMounted(() => {
  if (props.game) {
    title.value = props.game.title
    genre.value = props.game.genre
    platform.value = props.game.platform
    year.value = props.game.year
    rating.value = props.game.rating
    completed.value = props.game.completed
    favorite.value = props.game.favorite
  }
})

function handleSubmit() {
  if (!title.value.trim()) {
    alert('Введите название игры')
    return
  }

  const data = {
    title: title.value.trim(),
    genre: genre.value.trim(),
    platform: platform.value.trim(),
    year: Number(year.value),
    rating: Number(rating.value),
    completed: completed.value,
    favorite: favorite.value,
  }

  if (props.game && props.game.id) {
    data.id = props.game.id
  }

  emit('save', data)
}
</script>

<template>
  <div>
    <h2>{{ props.game ? 'Редактировать игру' : 'Добавить игру' }}</h2>

    <form @submit.prevent="handleSubmit">
      <div>
        <label>Название</label>
        <input v-model="title" type="text" />
      </div>

      <div>
        <label>Жанр</label>
        <input v-model="genre" type="text" />
      </div>

      <div>
        <label>Платформа</label>
        <input v-model="platform" type="text" />
      </div>

      <div>
        <label>Год выпуска</label>
        <input v-model="year" type="number" min="1970" max="2100" />
      </div>

      <div>
        <label>Оценка (1–10)</label>
        <input v-model="rating" type="number" min="1" max="10" />
      </div>

      <div>
        <label>
          <input v-model="completed" type="checkbox" />
          Пройдена
        </label>
      </div>

      <div>
        <label>
          <input v-model="favorite" type="checkbox" />
          В избранном
        </label>
      </div>

      <div>
        <button type="submit">Сохранить</button>
        <button type="button" @click="emit('cancel')">Отмена</button>
      </div>
    </form>
  </div>
</template>