<script setup>
import { computed, reactive, ref, watch } from 'vue'
import HouseViewer from './components/HouseViewer.vue'

const clusterId = ref('A')
const selectedRoom = ref('')
const year = new Date().getFullYear()

const roomsForCluster = computed(() => {
  return clusterId.value === 'A'
    ? []
    : ['Ruang Tamu', 'Kamar 1', 'Kamar 2', 'Dapur', 'Kamar Mandi', 'Garasi']
})

const roomVisibility = reactive({})

function ensureRoomVisibilityDefaults() {
  for (const name of roomsForCluster.value) {
    if (!(name in roomVisibility)) roomVisibility[name] = true
  }
  // Drop keys that aren't in the current cluster (keeps UI tidy)
  for (const key of Object.keys(roomVisibility)) {
    if (!roomsForCluster.value.includes(key)) delete roomVisibility[key]
  }
}

ensureRoomVisibilityDefaults()
watch(roomsForCluster, ensureRoomVisibilityDefaults)

function onSelectRoom(roomName) {
  selectedRoom.value = roomName
  // If user picked a room that's hidden, reveal it.
  roomVisibility[roomName] = true
}

function setCluster(next) {
  clusterId.value = next
  selectedRoom.value = ''
}
</script>

<template>
  <div class="min-h-screen bg-base-100">
    <header class="navbar border-b border-base-300">
      <div class="navbar-start">
        <a class="btn btn-ghost text-lg">Landing Perumahan</a>
      </div>
      <div class="navbar-end gap-2">
        <a class="btn btn-sm btn-ghost" href="#cluster">Cluster</a>
        <a class="btn btn-sm btn-primary" href="#kontak">Hubungi</a>
      </div>
    </header>

    <main class="mx-auto max-w-6xl px-4 py-10">
      <section class="grid gap-8 lg:grid-cols-2 lg:items-center">
        <div class="space-y-5">
          <div class="badge badge-outline">Perumahan • 3D Interaktif</div>
          <h1 class="text-4xl font-bold leading-tight md:text-5xl">
            Lihat rumah impian Anda
            <span class="text-primary">dalam 3D</span>
          </h1>
          <p class="text-base-content/70">
            Pilih cluster, putar/geser model, lalu klik ruangan (kamar, ruang tamu, dapur, dll)
            untuk fokus melihat detailnya.
          </p>

          <div class="grid gap-3 sm:grid-cols-2">
            <div class="card border border-base-300">
              <div class="card-body p-4">
                <div class="text-sm font-semibold">Interaktif</div>
                <div class="text-sm text-base-content/70">Drag untuk rotate, wheel untuk zoom.</div>
              </div>
            </div>
            <div class="card border border-base-300">
              <div class="card-body p-4">
                <div class="text-sm font-semibold">Pilih Cluster</div>
                <div class="text-sm text-base-content/70">Bandingkan layout Cluster A vs B.</div>
              </div>
            </div>
          </div>

          <div class="flex flex-wrap gap-3" id="cluster">
            <button
              class="btn"
              :class="clusterId === 'A' ? 'btn-primary' : 'btn-outline'"
              @click="setCluster('A')"
            >
              Cluster A
            </button>
            <button
              class="btn"
              :class="clusterId === 'B' ? 'btn-primary' : 'btn-outline'"
              @click="setCluster('B')"
            >
              Cluster B
            </button>
          </div>
        </div>

        <div class="card border border-base-300">
          <div class="card-body gap-4">
            <div class="flex flex-wrap items-center justify-between gap-3">
              <div>
                <div class="text-sm text-base-content/60">Model 3D</div>
                <div class="text-lg font-semibold">Cluster {{ clusterId }}</div>
              </div>

              <div class="join">
                <button
                  class="btn btn-sm join-item"
                  :class="clusterId === 'A' ? 'btn-primary' : 'btn-outline'"
                  @click="setCluster('A')"
                >
                  A
                </button>
                <button
                  class="btn btn-sm join-item"
                  :class="clusterId === 'B' ? 'btn-primary' : 'btn-outline'"
                  @click="setCluster('B')"
                >
                  B
                </button>
              </div>
            </div>

            <div class="h-105 w-full">
              <HouseViewer
                :cluster-id="clusterId"
                :selected-room="selectedRoom"
                :room-visibility="roomVisibility"
                @select-room="onSelectRoom"
              />
            </div>

            <div v-if="roomsForCluster.length" class="grid gap-3 md:grid-cols-2">
              <div class="space-y-2">
                <div class="text-sm font-semibold">Fokus Ruangan</div>
                <div class="flex flex-wrap gap-2">
                  <button
                    v-for="room in roomsForCluster"
                    :key="room"
                    class="btn btn-xs"
                    :class="selectedRoom === room ? 'btn-primary' : 'btn-outline'"
                    @click="onSelectRoom(room)"
                  >
                    {{ room }}
                  </button>
                </div>
                <div v-if="selectedRoom" class="text-xs text-base-content/60">
                  Terpilih: <span class="font-semibold">{{ selectedRoom }}</span> (klik ruangan di
                  model juga bisa).
                </div>
                <div v-else class="text-xs text-base-content/60">Klik ruangan untuk fokus.</div>
              </div>

              <div class="space-y-2">
                <div class="text-sm font-semibold">Tampilkan / Sembunyikan</div>
                <div class="grid grid-cols-2 gap-2">
                  <label v-for="room in roomsForCluster" :key="room" class="label cursor-pointer">
                    <span class="label-text text-sm">{{ room }}</span>
                    <input
                      v-model="roomVisibility[room]"
                      type="checkbox"
                      class="toggle toggle-sm"
                    />
                  </label>
                </div>
              </div>
            </div>

            <div v-else class="text-sm text-base-content/60">
              Cluster A saat ini menampilkan model rumah saja.
            </div>
          </div>
        </div>
      </section>

      <section id="kontak" class="mt-12">
        <div class="card border border-base-300">
          <div class="card-body">
            <h2 class="card-title">Kontak & Jadwal Survey</h2>
            <p class="text-base-content/70">
              Ini placeholder. Tinggal ganti dengan nomor WhatsApp, alamat kantor marketing, dan CTA
              sesuai kebutuhan.
            </p>
            <div class="card-actions justify-end">
              <a class="btn btn-primary" href="#">Chat WhatsApp</a>
            </div>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-base-300">
      <div class="mx-auto max-w-6xl px-4 py-6 text-sm text-base-content/60">
        © {{ year }} Landing Perumahan
      </div>
    </footer>
  </div>
</template>
