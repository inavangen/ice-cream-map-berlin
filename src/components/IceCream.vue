<script setup lang="ts">
import { ref, onMounted, watch } from 'vue'
//import heroImg from '../assets/hero-rebecca.png'
import logoImg from '../assets/logo-3d-pink.png'

import "leaflet/dist/leaflet.css"
import { LMap, LTileLayer, LMarker, LPopup } from "@vue-leaflet/vue-leaflet"

import L from "leaflet"

import customMarker from '../assets/3d-marker.png'

// Create custom icon 
const customIcon = L.icon({
  iconUrl: customMarker,
  iconSize: [50, 99],
  iconAnchor: [25, 99],
  popupAnchor: [0, -53],
  shadowUrl: 'https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.7.1/images/marker-shadow.png',
  shadowSize: [50, 91],
  shadowAnchor: [25, 91]
})

import arcades from "./arcades.json"

let zoom = ref(5)
let center = ref<[number, number]>([55.607867,12.990962])  // Center of Denmark
const mapRef = ref<InstanceType<typeof LMap> | null>(null)
const activeMapArea = ref<string | null>(null)

type MapArea = {
  id: string
  label: string
  center: [number, number]
  mobileCenter?: [number, number]
  zoom: number
  mobileZoom: number
}

const mapAreas: MapArea[] = [
  { id: 'world', label: 'World', center: [20, 0], zoom: 2, mobileZoom: 0 },
  { id: 'europe', label: 'Europe', center: [53.5, 15], mobileCenter: [53, 6], zoom: 4, mobileZoom: 4 },
  { id: 'nordics', label: 'Nordics', center: [59.3293, 18.0686], mobileCenter: [57.5, 15], zoom: 5, mobileZoom: 5 },
  { id: 'berlin', label: 'Berlin', center: [52.5036165, 13.4071315], mobileCenter: [52.5105, 13.418], zoom: 12, mobileZoom: 11 }
]

const selectMapArea = (area: MapArea) => {
  if (showModal.value) closeModal()
  const leafletMap = mapRef.value?.leafletObject
  leafletMap?.closePopup()
  const isMobile = window.matchMedia('(max-width: 768px)').matches
  const targetCenter = isMobile ? area.mobileCenter ?? area.center : area.center
  const targetZoom = isMobile ? area.mobileZoom : area.zoom
  if (leafletMap) {
    leafletMap.setView(targetCenter, targetZoom)
  } else {
    center.value = targetCenter
    zoom.value = targetZoom
  }
  activeMapArea.value = area.id
}

// Modal state
const showModal = ref(false)
const selectedLocation = ref<any>(null)

// Placeholder image URL
const placeholderImage = "https://via.placeholder.com/400x200/4CAF50/ffffff?text=Ice+Cream+Shop"

// Open modal with selected location data
const openModal = (location: any) => {
  selectedLocation.value = location
  showModal.value = true
  // Prevent body scroll on mobile
  document.body.classList.add('modal-open')
}

// Close modal
const closeModal = () => {
  showModal.value = false
  selectedLocation.value = null
  // Re-enable body scroll
  document.body.classList.remove('modal-open')
}

// Get image URL from location properties or use placeholder
const getImageUrl = (location: any) => {
  if (location?.properties?.image_url) {
    return location.properties.image_url
  }
  return placeholderImage
}

// Helper function to convert coordinates to tuple
const getCoordinates = (coordinates: number[]): [number, number] => {
  const reversed = coordinates.slice()
  if (reversed.length !== 2) {
    console.error('Invalid coordinates:', coordinates)
    return [0, 0]
  }
  return [reversed[0], reversed[1]] as [number, number]
}

// Handle escape key to close modal
const handleEscapeKey = (event: KeyboardEvent) => {
  if (event.key === 'Escape' && showModal.value) {
    closeModal()
  }
}

// Watch for modal visibility to add/remove event listeners
watch(showModal, (newVal) => {
  if (newVal) {
    document.addEventListener('keydown', handleEscapeKey)
  } else {
    document.removeEventListener('keydown', handleEscapeKey)
  }
})

// Clean up event listeners on component unmount
onMounted(() => {
  console.log('Arcades data:', arcades)
  console.log('Number of ice cream reviews:', arcades.reviews?.length)
})
</script>

<!-- Header stuff -->
<template>
  <section id="center">
    <!--<div class="hero">
      <img :src="heroImg" class="base" alt="" style="padding-top: 50px;" />
    </div>-->
    <div class="logo">
      <img :src="logoImg" class="base" alt="eis eis baby logo" width="400" />
    </div>
    <div>
      <!--<h1 style="margin-top: -80px;">EIS EIS BABY!</h1> -->
  
      <p><b>A map over Rebecca's favorite Ice Creams</b></p>
    </div>
    
    <div class="map-shortcuts" role="group" aria-label="Map area shortcuts">
      <button
        v-for="area in mapAreas"
        :key="area.id"
        type="button"
        class="map-shortcut"
        :class="{ 'is-active': activeMapArea === area.id }"
        :aria-pressed="activeMapArea === area.id"
        @click="selectMapArea(area)"
      >
        {{ area.label }}
      </button>
    </div>

    <!-- Map view and pins -->
    <div class="map-frame">
      <l-map ref="mapRef" v-model:zoom="zoom" v-model:center="center" :useGlobalLeaflet="false" :options="{ scrollWheelZoom: false }">
        <l-tile-layer 
          url="https://tile.openstreetmap.org/{z}/{x}/{y}.png"
          layer-type="base"
          name="Open Free Map"
        ></l-tile-layer>
        
        <l-marker 
          v-for="(arcade, index) in arcades.reviews" 
          :key="index"
          :lat-lng="getCoordinates(arcade.geometry.coordinates)"
          :icon="customIcon"
        >
          <l-popup>
            <div class="popup-content">
              <div class="popup-thumbnail-wrapper">
                <img 
                  :src="getImageUrl(arcade)"
                  alt="Ice cream shop"
                  class="popup-circular-thumb"
                />
              </div>
              <div class="popup-details">
                <b class="popup-title">{{ arcade.properties.name }}</b>
                <span class="description">{{ arcade.properties.description }}</span>
                <p class="popup-rating"><b>Rating:</b> {{ arcade.properties.rating }}</p>
                <button class="popup-button" @click="openModal(arcade)">
                  Read full review
                </button>
              </div>
            </div>
          </l-popup>
        </l-marker>
      </l-map>
    </div>
  </section>

  <!-- Pop up Modal  -->
<div v-if="showModal" class="modal-overlay" @click.self="closeModal">
  <div class="modal-container">
    <div class="modal-content">
      <div class="modal-image-wrapper">
        <img
          :src="getImageUrl(selectedLocation)"
          alt="Location image"
          class="modal-large-image"
        />
      </div>
      <div class="modal-header">
        <h2>{{ selectedLocation?.properties?.name || 'Location Details' }}</h2>
        <button class="modal-close" @click="closeModal" aria-label="Close dialog">&times;</button>
      </div>
      
      <div class="modal-body">
        <p><strong>Date of visit:</strong> {{ selectedLocation?.properties?.date || 'Date not found' }}</p>
        <p><strong>Address:</strong> {{ selectedLocation?.properties?.address || 'Address not specified' }}</p>
        <p><strong>Description:</strong> {{ selectedLocation?.properties?.description || 'No description available' }}</p>
        <p><strong>Rating:</strong> {{ selectedLocation?.properties?.rating || 'Information coming soon' }}</p>
        
        <!-- Google Maps link -->
        <a 
          v-if="selectedLocation"
          :href="`https://www.google.com/maps?q=${selectedLocation.geometry.coordinates[0]},${selectedLocation.geometry.coordinates[1]}`" 
          target="_blank"
          class="modal-link"
        >
          Open in Google Maps
        </a>
      </div>
    </div>
  </div>
</div>

  <!-- Information, credits and links here -->
  <div class="ticks"></div>

  <section id="next-steps">
    <div id="docs">
    <img src="../assets/3dgif-pc.gif" alt="rotating ice cream gif" width="100" />
    <h2>Who's behind this?</h2>
    <p>This webpage is developed and designed by Ina and reviews are written by Rebecca. Got some feedback, or a suggestion for where we should go next?
    <br><br></p>

    <a href="https://docs.google.com/forms/d/e/1FAIpQLSfcuZ-BfYXPTlZ5Fmb_GV5JvcO1baCuWx48Cqc9Kof-3WPSNQ/viewform?usp=publish-editor"
    target="_blank"
    rel="noopener noreferrer"
    class="button_link">
    <button>
        <span class="button_top"> Let us know! </span>
    </button>
    </a>
    <br><br><br>
      <img src="../assets/emoji-smiley.gif" alt="rotating ice cream gif" width="50" />
  </div>

    
    <div id="social">
      <img src="../assets/3dgif-icecream.gif" alt="rotating ice cream gif" width="120" />
      <h2>Support the ice creams</h2>
      <p>Ice creams are expensive. If you like this webpage, and would like to support us on our ice cream adventures, you can can help us buy more ice creams with a small donation!
      <br><br></p>
      <a href="https://ko-fi.com/ina553388"
      target="_blank"
      rel="noopener noreferrer"
      class="button_link">
    <button>
        <span class="button_top"> Buy us an ice cream! </span>
    </button>
    </a>
    </div>
  </section>



  <div class="ticks"></div>
  <section id="spacer"></section>
</template>