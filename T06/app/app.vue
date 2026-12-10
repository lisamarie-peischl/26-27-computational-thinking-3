<script setup>

import {lonZuX, latZuY, zoomeAusschnitt} from './lib/projektion.js';
import orte from "./orte.json";

const AUSSCHNITT = { west: -180, ost: 180, nord: 90, sued: -90 };
const ZOOMPUNKT = { lat: 48.8, lon: 9.79 }; // Schwäbisch Gmünd

const breite = ref(720);
const hoehe = computed(() => breite.value / 2);


</script>

<template>
  <div>
     <h1>Kartenwerkzeug</h1>

     <label>
      Breite
      <input type="range" id="breite" min="200" max="1400" v-model.number="breite" />
    </label>

    <label>
      Zoom
      <input type="range" id="zoom" min="0" max="7" step="0.01" value="0" />
    </label>

    <label>
        Radius
        <input type="range" id="radius" min="0" max="20000" step="10" value="20000" />
        <span id="radiusAnzeige"></span> km
    </label>

    <div>
      <svg xmlns="http://www.w3.org/2000/svg" :width="breite" :height="hoehe">
        <rect :width="breite" :height="hoehe" fill="#dbdada" stroke="#909090"/>
      </svg>
    </div>

  </div>
</template>
