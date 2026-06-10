<template>
  <v-app>
    <v-container class="mt-6" style="max-width: 600px">
      <v-card class="pa-4">
        <v-text-field
          v-model="newTask"
          label="Новая задача"
          placeholder="Что нужно сделать?"
          hide-details
          clearable
          @keyup.enter="addTask"
        />
        <v-btn color="primary" block class="mt-3" @click="addTask">
          Добавить задачу
        </v-btn>
      </v-card>

      <v-divider class="my-4" />

      <!-- Пустое состояние -->
      <v-alert
        v-if="tasks.length === 0"
        type="info"
        variant="tonal"
        icon="mdi-clipboard-text-outline"
      >
        Список задач пуст. Добавьте первую задачу!
      </v-alert>

      <!-- Список задач -->
      <v-card
        v-for="task in tasks"
        :key="task.id"
        class="mb-2 pa-2"
        :class="{ 'bg-grey-lighten-4': task.done }"
      >
        <v-row align="center" no-gutters>
          <v-col cols="auto" class="mr-2">
            <!-- v-checkbox-btn лучше подходит для компактных списков -->
            <v-checkbox-btn v-model="task.done" color="primary" hide-details />
          </v-col>

          <v-col>
            <span
              :style="{
                textDecoration: task.done ? 'line-through' : 'none',
                color: task.done ? 'grey' : 'inherit',
                transition: 'all 0.3s ease',
              }"
            >
              {{ task.text }}
            </span>
          </v-col>

          <v-col cols="auto">
            <v-btn
              icon="mdi-delete"
              color="error"
              variant="text"
              size="small"
              @click="removeTask(task.id)"
            />
          </v-col>
        </v-row>
      </v-card>
    </v-container>
  </v-app>
</template>

<script setup lang="ts">
import { ref } from "vue";

type Task = {
  id: number;
  text: string;
  done: boolean;
};

const newTask = ref<string>("");
const tasks = ref<Task[]>([]);

function addTask() {
  const trimmed = newTask.value.trim();
  if (!trimmed) return;

  tasks.value.push({
    id: Date.now(),
    text: trimmed,
    done: false,
  });

  newTask.value = "";
}

function removeTask(id: number) {
  tasks.value = tasks.value.filter((t) => t.id !== id);
}
</script>
