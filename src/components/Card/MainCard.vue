<script setup lang="ts">
import { HeartOutlined, EditOutlined } from '@ant-design/icons-vue'

const props = defineProps<{ card: any }>()
</script>

<template>
  <div class="mainCard" v-if="card">
    <div class="mainCard__left">
      <img class="mainCard__img" :src="card.image" alt="" />
    </div>
    <div class="mainCard__info">
      <div class="mainCard__info-header">
        <h3 class="mainCard__title">
          {{ card.rooms }}-комнт. кв. {{ card.area }}кв.м. {{ card.floor }}/{{
            card.totalFloor
          }}
          этаж
        </h3>
        <p>от {{ card.price }}тг</p>
      </div>
      <p class="mainCard__subTitle">{{ card.address }}</p>
      <p class="mainCard__text">{{ card.description }}</p>
      <div class="mainCard__info-footer">
        <a-button>
          <template #icon>
            <HeartOutlined />
          </template>
          В Избранное
        </a-button>
        <a-button>
          <template>
            <EditOutlined />
          </template>
          Оставить заметку
        </a-button>
      </div>
    </div>
  </div>
</template>

<style scoped lang="scss">
.mainCard {
  height: 220px;
  display: flex;
  gap: 12px;
  border: 1px solid #eee;
  border-radius: 10px;
  box-shadow:
    0 2px 4px 0 rgba(0, 0, 0, 0.02),
    0 1px 6px -1px rgba(0, 0, 0, 0.02),
    0px 1px 2px 0px rgba(0, 0, 0, 0.03);
  cursor: pointer;

  &:hover {
    box-shadow:
      0 5px 12px 4px rgba(0, 0, 0, 0.09),
      0 3px 6px 0 rgba(0, 0, 0, 0.12),
      0 1px 2px -2px rgba(0, 0, 0, 0.16);
  }

  &__img {
    width: 304px;
    height: 100%;
    border-radius: 10px;
  }

  &__info {
    padding: 10px;
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  &__info-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-weight: 700;
  }

  &__title {
    color: #1677ff;
    cursor: pointer;

    &:hover {
      opacity: 0.7;
    }
  }

  &__subTitle {
    font-weight: 600;
  }

  &__text {
  }

  &__info-footer {
    display: flex;
    gap: 12px;
  }
}
</style>
