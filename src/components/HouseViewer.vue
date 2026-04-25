<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { MTLLoader } from 'three/examples/jsm/loaders/MTLLoader.js'
import { OBJLoader } from 'three/examples/jsm/loaders/OBJLoader.js'

const props = defineProps({
  clusterId: {
    type: String,
    required: true,
  },
  selectedRoom: {
    type: String,
    default: '',
  },
  roomVisibility: {
    type: Object,
    default: () => ({}),
  },
})

const emit = defineEmits(['select-room'])

const containerEl = ref(null)

const isLoading = ref(false)
const loadError = ref('')

let renderer
let scene
let camera
let controls
let animationFrameId
let raycaster
let pointer
let houseRoot
let roomsIndex = new Map()
let roomPickMeshes = []
let selectionHelper
let rebuildSeq = 0

const roomsInCluster = computed(() => {
  return props.clusterId === 'A'
    ? []
    : ['Ruang Tamu', 'Kamar 1', 'Kamar 2', 'Dapur', 'Kamar Mandi', 'Garasi']
})

function toPublicUrl(pathFromPublicRoot) {
  const base = import.meta.env.BASE_URL || '/'
  return encodeURI(`${base}${pathFromPublicRoot}`)
}

function normalizeObjectToFit(object3d, { targetSize = 12 } = {}) {
  const box = new THREE.Box3().setFromObject(object3d)
  const size = new THREE.Vector3()
  box.getSize(size)
  const maxDim = Math.max(size.x, size.y, size.z)
  if (!Number.isFinite(maxDim) || maxDim <= 0) return

  const scale = targetSize / maxDim
  object3d.scale.multiplyScalar(scale)

  const box2 = new THREE.Box3().setFromObject(object3d)
  const center = new THREE.Vector3()
  box2.getCenter(center)

  object3d.position.x += -center.x
  object3d.position.z += -center.z
  object3d.position.y += -box2.min.y
}

function loadObjWithMtl({ mtlUrl, objUrl, resourceBaseUrl }) {
  return new Promise((resolve, reject) => {
    const mtlLoader = new MTLLoader()
    if (resourceBaseUrl) mtlLoader.setResourcePath(resourceBaseUrl)
    mtlLoader.load(
      mtlUrl,
      (materials) => {
        materials.preload()
        const objLoader = new OBJLoader()
        objLoader.setMaterials(materials)
        objLoader.load(objUrl, resolve, undefined, reject)
      },
      undefined,
      reject,
    )
  })
}

async function buildClusterAFromPublic() {
  const root = new THREE.Group()
  root.name = 'HouseCluster_A'

  const objDir = 'rumah/9sah6517agw0-All_Bambo_House/Bambo_House_obj/'
  const mtlUrl = toPublicUrl(`${objDir}Bambo_House.mtl`)
  const objUrl = toPublicUrl(`${objDir}Bambo_House.obj`)
  const resourceBaseUrl = toPublicUrl(objDir)

  const houseObj = await loadObjWithMtl({ mtlUrl, objUrl, resourceBaseUrl })
  houseObj.name = 'Rumah'
  houseObj.traverse((obj) => {
    if (!obj.isMesh) return
    obj.castShadow = true
    obj.receiveShadow = true
  })
  normalizeObjectToFit(houseObj, { targetSize: 13 })
  root.add(houseObj)

  const rooms = new Map()
  return { group: root, rooms }
}

function makeRoomMaterial(baseColorHex) {
  const mat = new THREE.MeshStandardMaterial({
    color: new THREE.Color(baseColorHex),
    roughness: 0.85,
    metalness: 0.0,
    emissive: new THREE.Color(0x000000),
    emissiveIntensity: 0.0,
  })
  mat.userData.__isRoomMaterial = true
  mat.userData.__baseColor = baseColorHex
  return mat
}

function createClusterHouse(clusterId) {
  const group = new THREE.Group()
  group.name = `HouseCluster_${clusterId}`

  const floorMaterial = new THREE.MeshStandardMaterial({ color: 0xe5e7eb, roughness: 0.95 })
  const wallMaterial = new THREE.MeshStandardMaterial({ color: 0xf3f4f6, roughness: 0.98 })
  const roofMaterial = new THREE.MeshStandardMaterial({ color: 0x9ca3af, roughness: 0.9 })
  const glassMaterial = new THREE.MeshStandardMaterial({
    color: 0x93c5fd,
    roughness: 0.1,
    metalness: 0.0,
    transparent: true,
    opacity: 0.35,
  })

  const baseW = clusterId === 'A' ? 10 : 14
  const baseD = clusterId === 'A' ? 8 : 10
  const wallH = 2.8

  const floor = new THREE.Mesh(new THREE.BoxGeometry(baseW, 0.2, baseD), floorMaterial)
  floor.position.set(0, 0, 0)
  floor.receiveShadow = true
  group.add(floor)

  // Outer walls (simple box frame)
  const wallThickness = 0.2
  const wallLong = new THREE.Mesh(new THREE.BoxGeometry(baseW, wallH, wallThickness), wallMaterial)
  wallLong.position.set(0, wallH / 2, baseD / 2)
  const wallLong2 = wallLong.clone()
  wallLong2.position.set(0, wallH / 2, -baseD / 2)

  const wallSide = new THREE.Mesh(new THREE.BoxGeometry(wallThickness, wallH, baseD), wallMaterial)
  wallSide.position.set(baseW / 2, wallH / 2, 0)
  const wallSide2 = wallSide.clone()
  wallSide2.position.set(-baseW / 2, wallH / 2, 0)

  for (const w of [wallLong, wallLong2, wallSide, wallSide2]) {
    w.castShadow = true
    group.add(w)
  }

  // Roof (low poly)
  const roof = new THREE.Mesh(
    new THREE.ConeGeometry(Math.max(baseW, baseD) * 0.62, 2.2, 4),
    roofMaterial,
  )
  roof.rotation.y = Math.PI / 4
  roof.position.set(0, wallH + 0.9, 0)
  roof.castShadow = true
  group.add(roof)

  // Window
  const window = new THREE.Mesh(new THREE.BoxGeometry(2.4, 1.2, 0.05), glassMaterial)
  window.position.set(0, 1.6, baseD / 2 + 0.01)
  group.add(window)

  // Rooms (colored blocks) — these represent zones you can click & focus
  const rooms = new Map()

  const roomHeight = 1.2
  const y = 0.2 + roomHeight / 2

  function addRoom(name, w, d, x, z, color) {
    const roomGroup = new THREE.Group()
    roomGroup.name = name
    roomGroup.userData.roomName = name

    const roomMesh = new THREE.Mesh(
      new THREE.BoxGeometry(w, roomHeight, d),
      makeRoomMaterial(color),
    )
    roomMesh.position.set(x, y, z)
    roomMesh.castShadow = true
    roomMesh.receiveShadow = true
    roomMesh.userData.roomName = name

    // Make a slightly transparent “ceiling” so the room still looks like a volume
    const capMat = new THREE.MeshStandardMaterial({
      color: 0xffffff,
      roughness: 0.95,
      transparent: true,
      opacity: 0.3,
    })
    const cap = new THREE.Mesh(new THREE.BoxGeometry(w, 0.05, d), capMat)
    cap.position.set(x, 0.2 + roomHeight + 0.03, z)

    roomGroup.add(roomMesh)
    roomGroup.add(cap)
    group.add(roomGroup)

    rooms.set(name, roomGroup)
    return { roomGroup, roomMesh }
  }

  if (clusterId === 'A') {
    addRoom('Ruang Tamu', 4.8, 3.4, -1.8, 1.4, 0x60a5fa)
    addRoom('Kamar 1', 3.2, 2.6, 2.6, 1.5, 0x34d399)
    addRoom('Dapur', 3.6, 2.2, -2.5, -2.2, 0xfbbf24)
    addRoom('Kamar Mandi', 2.2, 1.6, 2.8, -2.3, 0xf472b6)
  } else {
    addRoom('Ruang Tamu', 5.8, 3.8, -2.6, 1.8, 0x60a5fa)
    addRoom('Kamar 1', 3.2, 2.8, 3.2, 2.0, 0x34d399)
    addRoom('Kamar 2', 3.2, 2.6, 3.2, -0.8, 0x22c55e)
    addRoom('Dapur', 4.4, 2.6, -2.8, -2.5, 0xfbbf24)
    addRoom('Kamar Mandi', 2.4, 1.8, 3.8, -3.1, 0xf472b6)
    addRoom('Garasi', 4.0, 2.8, -4.6, -0.6, 0xa78bfa)
  }

  return { group, rooms }
}

function disposeObject3D(object3d) {
  object3d.traverse((obj) => {
    if (obj.geometry) obj.geometry.dispose()

    const material = obj.material
    if (Array.isArray(material)) {
      for (const m of material) m?.dispose?.()
    } else if (material?.dispose) {
      material.dispose()
    }

    if (obj.texture) obj.texture.dispose?.()
  })
}

async function rebuildHouse() {
  if (!scene) return

  const mySeq = ++rebuildSeq
  isLoading.value = true
  loadError.value = ''

  if (houseRoot) {
    scene.remove(houseRoot)
    disposeObject3D(houseRoot)
  }

  if (selectionHelper) {
    scene.remove(selectionHelper)
    selectionHelper.geometry?.dispose?.()
    selectionHelper.material?.dispose?.()
    selectionHelper = undefined
  }

  roomsIndex = new Map()
  roomPickMeshes = []

  let group
  let rooms

  try {
    if (props.clusterId === 'A') {
      ;({ group, rooms } = await buildClusterAFromPublic())
    } else {
      ;({ group, rooms } = createClusterHouse(props.clusterId))
    }
  } catch (err) {
    loadError.value = err?.message ? String(err.message) : 'Gagal memuat model dari public.'
    ;({ group, rooms } = createClusterHouse(props.clusterId))
  }

  if (mySeq !== rebuildSeq) return

  houseRoot = group

  // Index rooms for picking & focusing
  for (const [name, roomGroup] of rooms.entries()) {
    roomsIndex.set(name, roomGroup)
    roomGroup.traverse((obj) => {
      if (obj.isMesh && obj.userData.roomName) roomPickMeshes.push(obj)
    })
  }

  scene.add(houseRoot)

  // frame camera to the whole house
  focusOnObject(houseRoot, { padding: 1.6 })
  applyRoomVisibility()
  applyRoomHighlight()

  isLoading.value = false
}

function focusOnObject(object3d, { padding = 1.4 } = {}) {
  if (!camera || !controls) return

  const box = new THREE.Box3().setFromObject(object3d)
  const size = new THREE.Vector3()
  const center = new THREE.Vector3()
  box.getSize(size)
  box.getCenter(center)

  const maxDim = Math.max(size.x, size.y, size.z)
  const fov = (camera.fov * Math.PI) / 180
  let distance = maxDim / (2 * Math.tan(fov / 2))
  distance *= padding

  const direction = new THREE.Vector3(1, 0.75, 1).normalize()
  const newPos = center.clone().add(direction.multiplyScalar(distance))

  camera.position.copy(newPos)
  camera.near = Math.max(0.1, distance / 100)
  camera.far = Math.max(200, distance * 10)
  camera.updateProjectionMatrix()

  controls.target.copy(center)
  controls.update()
}

function applyRoomVisibility() {
  for (const roomName of roomsInCluster.value) {
    const roomGroup = roomsIndex.get(roomName)
    if (!roomGroup) continue

    const visible = props.roomVisibility[roomName] !== false
    roomGroup.visible = visible
  }
}

function applyRoomHighlight() {
  const active = props.selectedRoom

  if (selectionHelper && scene) {
    scene.remove(selectionHelper)
    selectionHelper.geometry?.dispose?.()
    selectionHelper.material?.dispose?.()
    selectionHelper = undefined
  }

  const activeGroup = roomsIndex.get(active)
  if (activeGroup && scene) {
    selectionHelper = new THREE.BoxHelper(activeGroup, 0x0ea5e9)
    selectionHelper.material.depthTest = false
    selectionHelper.material.transparent = true
    selectionHelper.material.opacity = 0.95
    scene.add(selectionHelper)
  }

  for (const [roomName, roomGroup] of roomsIndex.entries()) {
    roomGroup.traverse((obj) => {
      if (!obj.isMesh) return
      const mat = obj.material
      if (!mat || Array.isArray(mat) || !mat.userData?.__isRoomMaterial) return

      if (roomName === active) {
        mat.emissive = new THREE.Color(0xffffff)
        mat.emissiveIntensity = 0.25
      } else {
        mat.emissive = new THREE.Color(0x000000)
        mat.emissiveIntensity = 0.0
      }
      mat.needsUpdate = true
    })
  }
}

function onPointerDown(event) {
  if (!containerEl.value || !camera) return

  const rect = containerEl.value.getBoundingClientRect()
  const x = ((event.clientX - rect.left) / rect.width) * 2 - 1
  const y = -(((event.clientY - rect.top) / rect.height) * 2 - 1)
  pointer.set(x, y)
  raycaster.setFromCamera(pointer, camera)

  const hits = raycaster.intersectObjects(roomPickMeshes, false)
  if (hits.length === 0) return

  const hit = hits[0]
  const roomName = hit.object?.userData?.roomName
  if (roomName) emit('select-room', roomName)
}

function animate() {
  animationFrameId = requestAnimationFrame(animate)
  controls?.update()
  selectionHelper?.update?.()
  renderer?.render(scene, camera)
}

function setupThree() {
  const container = containerEl.value
  if (!container) return

  scene = new THREE.Scene()
  scene.background = new THREE.Color(0xf8fafc)

  const width = container.clientWidth
  const height = container.clientHeight

  camera = new THREE.PerspectiveCamera(45, width / height, 0.1, 500)

  renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false })
  renderer.setSize(width, height)
  renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))
  renderer.shadowMap.enabled = true
  container.appendChild(renderer.domElement)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.dampingFactor = 0.07
  controls.enablePan = true
  controls.minDistance = 6
  controls.maxDistance = 40
  controls.maxPolarAngle = Math.PI * 0.49

  raycaster = new THREE.Raycaster()
  pointer = new THREE.Vector2()

  // Lights
  const hemi = new THREE.HemisphereLight(0xffffff, 0x94a3b8, 0.9)
  scene.add(hemi)

  const dir = new THREE.DirectionalLight(0xffffff, 1.1)
  dir.position.set(8, 12, 6)
  dir.castShadow = true
  dir.shadow.mapSize.set(1024, 1024)
  scene.add(dir)

  const ambient = new THREE.AmbientLight(0xffffff, 0.2)
  scene.add(ambient)

  // Ground for context
  const ground = new THREE.Mesh(
    new THREE.PlaneGeometry(80, 80),
    new THREE.MeshStandardMaterial({ color: 0xe2e8f0, roughness: 1.0 }),
  )
  ground.rotation.x = -Math.PI / 2
  ground.position.y = -0.01
  ground.receiveShadow = true
  scene.add(ground)

  // Events
  container.addEventListener('pointerdown', onPointerDown)

  const onResize = () => {
    if (!containerEl.value) return
    const w = containerEl.value.clientWidth
    const h = containerEl.value.clientHeight
    camera.aspect = w / h
    camera.updateProjectionMatrix()
    renderer.setSize(w, h)
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2))
  }

  window.addEventListener('resize', onResize)

  rebuildHouse()
  animate()

  return () => {
    window.removeEventListener('resize', onResize)
    container.removeEventListener('pointerdown', onPointerDown)
  }
}

let teardown

onMounted(() => {
  teardown = setupThree()
})

onBeforeUnmount(() => {
  if (animationFrameId) cancelAnimationFrame(animationFrameId)

  teardown?.()

  if (houseRoot && scene) {
    scene.remove(houseRoot)
    disposeObject3D(houseRoot)
  }

  if (selectionHelper && scene) {
    scene.remove(selectionHelper)
    selectionHelper.geometry?.dispose?.()
    selectionHelper.material?.dispose?.()
    selectionHelper = undefined
  }

  if (renderer) {
    renderer.dispose()
    renderer.domElement?.remove?.()
  }

  scene = undefined
  camera = undefined
  controls = undefined
  renderer = undefined
  raycaster = undefined
  pointer = undefined
  houseRoot = undefined
  roomsIndex = new Map()
  roomPickMeshes = []
})

watch(
  () => props.clusterId,
  () => {
    rebuildHouse()
  },
)

watch(
  () => props.roomVisibility,
  () => {
    applyRoomVisibility()
  },
  { deep: true },
)

watch(
  () => props.selectedRoom,
  (room) => {
    applyRoomHighlight()

    const roomGroup = roomsIndex.get(room)
    if (roomGroup) focusOnObject(roomGroup, { padding: 2.1 })
  },
)
</script>

<template>
  <div
    ref="containerEl"
    class="relative h-full w-full overflow-hidden rounded-box border border-base-300"
  >
    <div class="pointer-events-none absolute left-3 top-3 flex flex-col gap-1">
      <div class="badge badge-neutral">3D View</div>
      <div class="badge badge-ghost">Drag: rotate • Wheel: zoom • Shift+drag: pan</div>
    </div>

    <div class="pointer-events-none absolute right-3 top-3 flex flex-col items-end gap-2">
      <div v-if="isLoading" class="badge badge-primary gap-2">
        <span class="loading loading-spinner loading-xs"></span>
        Loading model…
      </div>
      <div v-else-if="loadError" class="badge badge-error">Model gagal dimuat</div>
    </div>
  </div>
</template>
