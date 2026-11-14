<script setup>
const props = defineProps(['game'])
const emit = defineEmits(['edit', 'remove', 'toggle-completed', 'toggle-favorite'])
</script>

<template>
  <div>
    <h3>
      {{ game.title }}
      <span v-if="game.favorite">★</span>
    </h3>

    <p>Жанр: {{ game.genre }}</p>
    <p>Платформа: {{ game.platform }}</p>
    <p>Год: {{ game.year }}</p>
    <p>Оценка: {{ game.rating }} / 10</p>
    <p>Пройдена: {{ game.completed ? 'Да' : 'Нет' }}</p>

    <button @click="emit('toggle-completed', game.id)">
      {{ game.completed ? 'Не пройдена' : 'Пройдена' }}
    </button>

    <button @click="emit('toggle-favorite', game.id)">
      {{ game.favorite ? 'Убрать ★' : 'В избранное' }}
    </button>

    <button @click="emit('edit', game)">Редактировать</button>
    <button @click="emit('remove', game.id)">Удалить</button>
  </div>
</template>