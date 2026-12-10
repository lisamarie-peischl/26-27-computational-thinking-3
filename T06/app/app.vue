<script setup>

import {lonZuX, latZuY, zoomeAusschnitt} from './lib/projektion.js';
import { orteImUmkreis, nachEntfernung } from './lib/entfernung.js';
import orte from "./orte.json";

// Fester Radius der Kreise in Pixeln (nicht verwechseln mit radius = Umkreis in km)
const PUNKTRADIUS = 5;

const AUSSCHNITT = { west: -180, ost: 180, nord: 90, sued: -90 };
const ZOOMPUNKT = { lat: 48.8, lon: 9.79 }; // Schwäbisch Gmünd

const breite = ref(720);
const hoehe = computed(() => breite.value / 2);

const zoom = ref(0);
// -1 → 0,5× (Welt kleiner als die Karte), 0 → 1×, 1 → 2×, 7 → 128×
const ausschnitt = computed(() =>
  zoomeAusschnitt(AUSSCHNITT, ZOOMPUNKT, 2 ** zoom.value)
);

const radius = ref(20000);

const nah = computed(() => orteImUmkreis(orte, ZOOMPUNKT, radius.value));

const sortiert = computed(() => nachEntfernung(nah.value, ZOOMPUNKT));

// Name des ausgewählten Orts, null = nichts ausgewählt
const ausgewaehlt = ref(null);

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
      <input type="range" id="zoom" min="-1" max="7" step="0.01" v-model.number="zoom" />
    </label>

    <label>
        Radius
        <input type="range" id="radius" min="0" max="20000" step="10" v-model.number="radius" />
        <span>{{ radius }}</span> km
    </label>

    <div>
      <svg xmlns="http://www.w3.org/2000/svg" :width="breite" :height="hoehe">
        <rect :width="breite" :height="hoehe" fill="#dbdada" stroke="#909090"/>
        <g v-for="ort in nah" :key="ort.name">
          <circle
            :cx="lonZuX(ort.lon, breite, ausschnitt)"
            :cy="latZuY(ort.lat, hoehe, ausschnitt)"
            :r="PUNKTRADIUS"
            :fill="ausgewaehlt === ort.name ? '#DC651D' : ort.farbe"
            :stroke="ausgewaehlt === ort.name ? '#a64b00' : 'none'"
            stroke-width="1"
            class="klickbar"
            @click="ausgewaehlt = ort.name" />
          <!-- obere Zeile: Filmname, klein und grau -->
          <text
            :x="lonZuX(ort.lon, breite, ausschnitt) + PUNKTRADIUS + 3"
            :y="latZuY(ort.lat, hoehe, ausschnitt) - 1"
            font-family="sans-serif" font-size="8"
            :fill="ausgewaehlt === ort.name ? '#A63F08' : '#666666'"
            class="klickbar"
            @click="ausgewaehlt = ort.name">{{ ort.film }}</text>
          <!-- untere Zeile: Ortsname, dunkel -->
          <text
            :x="lonZuX(ort.lon, breite, ausschnitt) + PUNKTRADIUS + 3"
            :y="latZuY(ort.lat, hoehe, ausschnitt) + 9"
            font-family="sans-serif" font-size="10"
            :fill="ausgewaehlt === ort.name ? '#A63F08' : '#222222'"
            :font-weight="ausgewaehlt === ort.name ? 'bold' : 'normal'"
            class="klickbar"
            @click="ausgewaehlt = ort.name">{{ ort.name }}</text>
        </g>
      </svg>
    </div>

    <ol>
      <li
        v-for="ort in sortiert" :key="ort.name"
        :class="{ ausgewaehlt: ausgewaehlt === ort.name }"
        class="klickbar"
        @click="ausgewaehlt = ort.name">
        {{ ort.name }} – {{ ort.km.toFixed(1) }} km
      </li>
    </ol>

  </div>
</template>

<style>
.klickbar {
  cursor: pointer;
}

li.ausgewaehlt {
  color: #A63F08;
  font-weight: bold;
  background: #FCE8D9;
}
</style>
