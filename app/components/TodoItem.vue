<script setup lang="ts">
import { ref } from "vue";
import type { TodoItem } from "../../shared/types/todo";

const props = defineProps<{ id: string; text: string; done: boolean }>();

const isOpen = ref(false);
const inputValue = ref("");

// 測試資料
// const props = ref({
//   id: "1",
//   text: "一個人走回家",
//   done: false,
// });

const openModal = () => {
  isOpen.value = true;
  inputValue.value = props.value.text;
};

const onSubmit = () => {
  props.value.text = inputValue.value;
  isOpen.value = false;
};

const emit = defineEmits<{
  delete: [id: string];
}>();
</script>
<template>
  <li :key="props.id" class="flex justify-between mt-5 items-center">
    <UCheckbox
      v-model="props.done"
      :label="props.text"
      :ui="{
        label: props.done ? 'line-through text-gray-300' : '',
      }"
    />
    <div>
      <button
        class="hover:bg-gray-200 hover:text-white cursor-pointer rounded-full p-2 px-3"
        @click="openModal"
      >
        <Icon name="tabler:pencil" class="size-6 mt-1" />
      </button>
      <button
        class="hover:bg-red-200 hover:text-white cursor-pointer rounded-full p-2 px-3 m-auto"
        @click="$emit('delete', props.id)"
      >
        <Icon name="tabler:trash" class="size-6 mt-1" />
      </button>
    </div>
  </li>
  <UModal v-model:open="isOpen" class="w-[300px]">
    <template #content>
      <UForm class="p-5 flex flex-col space-y-5" @submit="onSubmit">
        <UFormField label="待讀書籍">
          <UInput v-model="inputValue" class="w-full" />
        </UFormField>
        <div class="flex gap-x-2 justify-end">
          <UButton class="cursor-pointer" type="submit">送出</UButton>
          <UButton class="cursor-pointer" @click="isOpen = false">取消</UButton>
        </div>
      </UForm>
    </template>
  </UModal>
</template>
