<template>
  <ion-page>
    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>Cuaca Jakarta</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding">

      <!-- Loading -->
      <div v-if="loading" class="ion-text-center ion-padding">
        <ion-spinner name="crescent"></ion-spinner>
        <p>Mengambil data cuaca...</p>
      </div>

      <!-- Error -->
      <div v-else-if="error" class="ion-text-center ion-padding">
        <ion-icon :icon="cloudOfflineOutline" size="large" color="danger"></ion-icon>
        <p color="danger">{{ error }}</p>
      </div>

      <!-- Data Cuaca -->
      <div v-else>
        <ion-card>
          <ion-card-header>
            <ion-card-subtitle>Prakiraan Suhu per Jam</ion-card-subtitle>
            <ion-card-title>Jakarta, Indonesia</ion-card-title>
          </ion-card-header>
        </ion-card>

        <ion-list>
          <ion-item v-for="(item, index) in weatherData" :key="index">
            <ion-icon :icon="thermometerOutline" slot="start" color="warning"></ion-icon>
            <ion-label>
              <h2>{{ formatTime(item.time) }}</h2>
              <p>{{ item.temperature }} °C</p>
            </ion-label>
            <ion-badge slot="end" :color="getBadgeColor(item.temperature)">
              {{ item.temperature }} °C
            </ion-badge>
          </ion-item>
        </ion-list>
      </div>

    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import {
  IonPage, IonHeader, IonToolbar, IonTitle, IonContent,
  IonList, IonItem, IonLabel, IonBadge, IonSpinner,
  IonCard, IonCardHeader, IonCardTitle, IonCardSubtitle,
  IonIcon
} from '@ionic/vue';
import { thermometerOutline, cloudOfflineOutline } from 'ionicons/icons';

interface WeatherItem {
  time: string;
  temperature: number;
}

const loading = ref(true);
const error = ref('');
const weatherData = ref<WeatherItem[]>([]);

const API_URL =
  'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m';

async function fetchWeather() {
  try {
    const response = await fetch(API_URL);
    if (!response.ok) throw new Error('Gagal mengambil data dari server.');

    const data = await response.json();
    const times: string[] = data.hourly.time;
    const temps: number[] = data.hourly.temperature_2m;

    weatherData.value = times.map((time, i) => ({
      time,
      temperature: temps[i],
    }));
  } catch (err: any) {
    error.value = err.message || 'Terjadi kesalahan.';
  } finally {
    loading.value = false;
  }
}

function formatTime(raw: string): string {
  const date = new Date(raw);
  return date.toLocaleString('id-ID', {
    weekday: 'short',
    day: 'numeric',
    month: 'short',
    hour: '2-digit',
    minute: '2-digit',
  });
}

function getBadgeColor(temp: number): string {
  if (temp >= 35) return 'danger';
  if (temp >= 30) return 'warning';
  if (temp >= 25) return 'success';
  return 'primary';
}

onMounted(() => {
  fetchWeather();
});
</script>

<style scoped>
ion-item {
  --border-radius: 8px;
  margin-bottom: 4px;
}

ion-badge {
  font-size: 14px;
  padding: 6px 10px;
}
</style>