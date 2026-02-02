<script setup lang="ts">
import FirlterForm from '@/components/Form/FirlterForm.vue'
import MainCard from '@/components/Card/MainCard.vue'
import { onMounted, ref } from 'vue'

const cards = ref([])
const params = ref({
  area_from: null,
  area_to: null,
  rooms_from: null,
  rooms_to: null,
  address: null
})

onMounted(async () => {
  cards.value = await fetchData()
})

async function fetchData() {
  try {
    const response = await fetch('/data.json')
    return await response.json()
  }
  catch (error) {
    console.log(error)
  }
}

async function onSearch() {
  try {
    cards.value = await fetchData()
    if (params.value.area_from) {
      cards.value = cards.value.filter((item) => item.area >= params.value.area_from)
    }
    if (params.value.area_to) {
      cards.value = cards.value.filter((item) => item.area <= params.value.area_to)
    }
    if (params.value.rooms_from) {
      cards.value = cards.value.filter((item) => item.rooms >= params.value.rooms_from)
    }
    if (params.value.rooms_to) {
      cards.value = cards.value.filter((item) => item.rooms <= params.value.rooms_to)
    }
    if (params.value.address) {
      cards.value = cards.value.filter((item) => item.address.toLowerCase().includes(params.value.address.toLowerCase()))
    }
  }
  catch (error) {
    console.log(error)
  }
}

async function onReset() {
  params.value.area_from = null
  params.value.area_to = null
  params.value.rooms_from = null
  params.value.rooms_to = null
  params.value.address = null

  try {
    cards.value = await fetchData()
  }
  catch (error) {
    console.log(error)
  }
}

</script>

<template>
  <div class="home-view">
    <firlter-form
      v-model="params"
      @on-search="onSearch"
      @on-reset="onReset"
    >

    </firlter-form>
    <div class="home-view__list">
      <main-card
        v-for="card in cards"
        :key="card.id"
        :card="card"
      >

      </main-card>
    </div>
  </div>
</template>

<style lang="scss">
.home-view {
  display: flex;
  flex-direction: column;
  padding: 20px 0;
  gap: 24px;

  &__list {
    display: flex;
    flex-direction: column;
    gap: 12px;
  }
}
</style>
