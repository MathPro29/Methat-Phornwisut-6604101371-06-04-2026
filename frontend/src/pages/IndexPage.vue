<template>
  <q-page padding class="bg-grey-1">
    <div class="container q-mx-auto" style="max-width: 800px">
      <div class="row items-center q-mb-xl">
        <div class="col">
          <div class="text-h3 text-weight-bold text-primary">My Tasks</div>
          <div class="text-subtitle1 text-grey-7">Fullstack Lab: Express + Prisma + Supabase</div>
        </div>
        <div class="col-auto">
          <q-btn
            round
            color="primary"
            icon="add"
            class="q-mr-sm"
            @click="showAddDialog = true"
          >
            <q-tooltip>Add New Task</q-tooltip>
          </q-btn>
          <q-btn
            round
            outline
            color="primary"
            icon="refresh"
            :loading="loading"
            @click="fetchTasks"
          >
            <q-tooltip>Reload Tasks</q-tooltip>
          </q-btn>
        </div>
      </div>

      <!-- Add Task Dialog -->
      <q-dialog v-model="showAddDialog" persistent>
        <q-card style="min-width: 350px; border-radius: 16px">
          <q-card-section class="bg-primary text-white row items-center">
            <div class="text-h6">Create New Task</div>
            <q-space />
            <q-btn icon="close" flat round dense v-close-popup />
          </q-card-section>

          <q-card-section class="q-pt-md">
            <q-form @submit="addTask" class="q-gutter-md">
              <q-input
                v-model="newTask.title"
                label="Task Title *"
                outlined
                dense
                :rules="[val => !!val || 'Title is required']"
              />
              <q-input
                v-model="newTask.description"
                label="Description"
                outlined
                dense
                type="textarea"
                rows="3"
              />
              <div class="row justify-end q-mt-md">
                <q-btn label="Cancel" flat color="grey-7" v-close-popup />
                <q-btn label="Save Task" type="submit" color="primary" :loading="addLoading" />
              </div>
            </q-form>
          </q-card-section>
        </q-card>
      </q-dialog>

      <div class="row q-col-gutter-md">
        <div v-if="loading" class="col-12 flex justify-center q-pa-xl">
          <q-spinner-dots color="primary" size="3em" />
        </div>

        <template v-else>
          <!-- Task Statistics -->
          <div class="col-12 q-mb-md">
            <q-chip color="primary" text-color="white" icon="list">
              Total Tasks: {{ tasks.length }}
            </q-chip>
          </div>

          <div v-if="tasks.length === 0" class="col-12 text-center q-pa-xl">
            <q-icon name="task_alt" size="4em" color="grey-4" />
            <div class="text-h6 text-grey-5 q-mt-md">No tasks found</div>
            <div class="text-caption text-grey-5">Try creating one using the button above</div>
          </div>

          <div v-for="task in tasks" :key="task.id" class="col-12">
            <q-card flat bordered class="task-card overflow-hidden">
              <q-card-section>
                <div class="row no-wrap items-center">
                  <div class="col">
                    <div class="text-h6 text-weight-medium">{{ task.title }}</div>
                    <div class="text-body2 text-grey-8 q-mt-xs">{{ task.description || 'No description' }}</div>
                  </div>
                  <div class="col-auto">
                    <q-btn flat round color="negative" icon="delete" size="sm" @click="confirmDelete(task.id)">
                      <q-tooltip>Delete Task</q-tooltip>
                    </q-btn>
                  </div>
                </div>
              </q-card-section>

              <q-separator />

              <q-card-section class="bg-grey-2 q-py-xs row items-center no-wrap">
                <q-icon name="schedule" size="xs" color="grey-7" class="q-mr-xs" />
                <div class="text-caption text-grey-7">
                  {{ formatDate(task.createdAt) }}
                </div>
                <q-space />
                <q-chip outline dense size="sm" color="blue-7" text-color="blue-7">
                  {{ task.id.split('-')[0] }}
                </q-chip>
              </q-card-section>
            </q-card>
          </div>
        </template>
      </div>
    </div>
  </q-page>
</template>

<style scoped>
.task-card {
  transition: all 0.3s ease;
  border-radius: 12px;
}
.task-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.05);
  border-color: var(--q-primary);
}
</style>

<script setup>
import { ref, onMounted } from 'vue';
import { api } from 'boot/axios';

const tasks = ref([]);
const loading = ref(false);
const errorMessage = ref('');

// Add Task Logic
const showAddDialog = ref(false);
const addLoading = ref(false);
const newTask = ref({
  title: '',
  description: '',
});

import { useQuasar } from 'quasar';
const $q = useQuasar();

const fetchTasks = async () => {
  loading.value = true;
  errorMessage.value = '';

  try {
    const res = await api.get('/tasks');
    tasks.value = res.data.data;
  } catch (err) {
    console.error('API Error:', err);
    errorMessage.value = 'Failed to load tasks. Please check your connection.';
  } finally {
    loading.value = false;
  }
};

const addTask = async () => {
  addLoading.value = true;
  try {
    await api.post('/tasks', newTask.value);
    $q.notify({
      color: 'positive',
      message: 'Task added successfully',
      icon: 'check',
    });
    showAddDialog.value = false;
    newTask.value = { title: '', description: '' };
    await fetchTasks();
  } catch (err) {
    console.error('Add Task Error:', err);
    $q.notify({
      color: 'negative',
      message: 'Failed to add task',
      icon: 'error',
    });
  } finally {
    addLoading.value = false;
  }
};

const confirmDelete = (id) => {
  $q.dialog({
    title: 'Confirm Delete',
    message: 'Are you sure you want to delete this task?',
    cancel: true,
    persistent: true,
  }).onOk(async () => {
    try {
      await api.delete(`/tasks/${id}`);
      $q.notify({
        color: 'positive',
        message: 'Task deleted successfully',
        icon: 'delete',
      });
      await fetchTasks();
    } catch (err) {
      console.error('Delete Error:', err);
      $q.notify({
        color: 'negative',
        message: 'Failed to delete task',
        icon: 'error',
      });
    }
  });
};

const formatDate = (dateStr) => {
  return new Date(dateStr).toLocaleString('th-TH', {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit',
  });
};

onMounted(fetchTasks);
</script>
