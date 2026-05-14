<template>
  <ion-page>

    <ion-header>
      <ion-toolbar color="primary">
        <ion-title>
          🌤 Cuaca Jakarta
        </ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content class="ion-padding bg">

      <div class="container">

        <div class="weather-card">

          <h1>🌤 Prakiraan Cuaca</h1>
          <p class="identity">
           Nama : Aminanto <br>
           NIM : 048332946
          </p>
          <p class="subtitle">
            Data suhu Jakarta per jam
          </p>

          <ion-button
            expand="block"
            color="primary"
            @click="ambilData"
          >
            Ambil Data Cuaca
          </ion-button>

        </div>

        <table class="weather-table">

          <tr>
            <th>No</th>
            <th>Waktu</th>
            <th>Suhu</th>
          </tr>

          <tr
            v-for="(item, index) in dataCuaca"
            :key="index"
          >
            <td>{{ index + 1 }}</td>

            <td>{{ item.time }}</td>

            <td>
              🌡 {{ item.temperature }} °C
            </td>
          </tr>

        </table>

      </div>

    </ion-content>

  </ion-page>
</template>

<script lang="ts">

import {
  IonContent,
  IonHeader,
  IonPage,
  IonTitle,
  IonToolbar,
  IonButton
} from '@ionic/vue';

import { defineComponent } from 'vue';

import EndPointAccess from '../services/EndPointAccess';

let resData: any;

export default defineComponent({

  name: 'Home',

  data() {
    return {
      dataCuaca: [] as any[]
    }
  },

  methods: {

    ambilData() {

      resData = new EndPointAccess(
        'https://api.open-meteo.com/v1/forecast?latitude=-6.2&longitude=106.8&hourly=temperature_2m'
      );

      resData.getRes()
      .then((response: any) => {

        const times =
          response.data.hourly.time;

        const temps =
          response.data.hourly.temperature_2m;

        this.dataCuaca =
          times.map((t: string, i: number) => ({
            time: t,
            temperature: temps[i]
          }));

      })

    }

  },

  components: {
    IonContent,
    IonHeader,
    IonPage,
    IonTitle,
    IonToolbar,
    IonButton
  }

});

</script>

<style scoped>

.bg {
  --background: linear-gradient(
    to bottom,
    #dfefff,
    #f5f9ff
  );
}

.container {
  max-width: 1000px;
  margin: auto;
}

.weather-card {
  background: white;
  padding: 25px;
  border-radius: 20px;
  text-align: center;
  margin-bottom: 25px;

  box-shadow:
    0 4px 12px rgba(0,0,0,0.1);
}

.weather-card h1 {
  font-size: 32px;
  margin-bottom: 10px;
}
.identity {
  font-size: 16px;
  font-weight: bold;
  color: #444;
  margin-bottom: 10px;
}
.subtitle {
  color: gray;
  margin-bottom: 20px;
}

.weather-table {
  width: 100%;
  border-collapse: collapse;
  background: white;

  border-radius: 15px;
  overflow: hidden;

  box-shadow:
    0 4px 12px rgba(0,0,0,0.1);
}

.weather-table th {
  background: #3880ff;
  color: white;
  padding: 15px;
}

.weather-table td {
  padding: 12px;
  text-align: center;
}

.weather-table tr:nth-child(even) {
  background: #f5f5f5;
}

.weather-table tr:hover {
  background: #e8f1ff;
}

</style>
