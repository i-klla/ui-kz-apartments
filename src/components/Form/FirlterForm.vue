<script setup lang="ts">
const modelValue = defineModel()

const emit = defineEmits(['onSearch', 'onReset'])

function handleSubmit() {
  emit('onSearch')
}

function handleReset() {
  emit('onReset')
}
</script>

<template>
<a-form layout="vertical" class="filterForm">
  <div class="filterForm__body">
    <a-form-item label="Площадь квартиры" >
      <div class="filterForm__range">
        <a-input-number
          v-model:value="modelValue.area_from"
          placeholder="От"
          :min="0"
          @press-enter="handleSubmit"
        />
        -
        <a-input-number
          v-model:value="modelValue.area_to"
          placeholder="До"
          :min="0"
          @press-enter="handleSubmit"
        />
      </div>
    </a-form-item>
    <a-form-item label="Кол-во комнат">
      <div class="filterForm__range">
        <a-input-number
          v-model:value="modelValue.rooms_from"
          placeholder="От"
          :min="0"
          @press-enter="handleSubmit"
        />
        -
        <a-input-number
          v-model:value="modelValue.rooms_to"
          placeholder="До"
          :min="0"
          @press-enter="handleSubmit"
        />
      </div>
    </a-form-item>
    <a-form-item label="Адрес">
      <div class="filterForm__range">
        <a-input
          v-model:value="modelValue.address"
          @press-enter="handleSubmit"
          placeholder="Введите адрес"
        />
      </div>
    </a-form-item>
  </div>
  <div class="filterForm__footer">
    <a-button
      @click="handleReset"
    >
     Сбрость фильтр
    </a-button>
    <a-button
      @click="handleSubmit"
      type="primary"
    >
      Применить фильтр
    </a-button>
  </div>
</a-form>
</template>

<style lang="scss">
.filterForm {
  display: flex;
  flex-direction: column;
  gap: 30px;
  border: 1px solid #eee;
  border-radius: 4px;
  padding: 16px;


  &__body {
    display: flex;
    gap: 30px;
  }

  &__range {
    display: flex;
    gap: 10px;
  }

  &__footer {
    display: flex;
    gap: 10px;
    justify-content: flex-end;
  }

}
</style>
