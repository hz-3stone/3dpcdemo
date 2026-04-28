<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import * as THREE from 'three'
import { OBJLoader } from 'three/addons/loaders/OBJLoader.js'
import { MTLLoader } from 'three/addons/loaders/MTLLoader.js'
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'

const container = ref(null)
const isLoading = ref(true)
let scene, camera, renderer, controls, animationId
let loadedModel
let screenPlane
let screenTextures = []
let currentTextureIndex = 0
let isBackFacing = false

const imagePaths = [
  '/images/site1.png',
  '/images/site2.png',
  '/images/site3.png',
  '/images/site4.png'
]

onMounted(() => {
  init()
  animate()
})

onUnmounted(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('resize', onWindowResize)
  
  if (controls) controls.dispose()
  
  screenTextures.forEach(t => t.dispose())
  
  if (screenPlane) {
    if (screenPlane.geometry) screenPlane.geometry.dispose()
    if (screenPlane.material) screenPlane.material.dispose()
  }

  if (loadedModel) {
    loadedModel.traverse((node) => {
// ...
    })
  }

  if (renderer) {
    renderer.dispose()
  }
})

function disposeMaterial(m) {
  m.dispose()
  if (m.map) m.map.dispose()
  if (m.normalMap) m.normalMap.dispose()
  if (m.specularMap) m.specularMap.dispose()
}

function init() {
  scene = new THREE.Scene()
  scene.background = new THREE.Color(0x222222)

  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
  camera.position.set(0, 1, 5)

  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  container.value.appendChild(renderer.domElement)

  const ambientLight = new THREE.AmbientLight(0xffffff, 0.8)
  scene.add(ambientLight)

  const directionalLight = new THREE.DirectionalLight(0xffffff, 1.5)
  directionalLight.position.set(5, 10, 7.5)
  scene.add(directionalLight)
  
  // 背面用ライトを追加
  const backLight = new THREE.DirectionalLight(0xffffff, 1.2)
  backLight.position.set(-5, 5, -10)
  scene.add(backLight)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.autoRotate = true // 自動回転
  controls.autoRotateSpeed = 10.0

  // ... (texture loading)
  const textureLoader = new THREE.TextureLoader()
  screenTextures = imagePaths.map(path => {
    const tex = textureLoader.load(path)
    tex.colorSpace = THREE.SRGBColorSpace
    return tex
  })

  const mtlLoader = new MTLLoader()
  mtlLoader.setPath('/model/')
  mtlLoader.load('Meshy_AI_Blank_Gray_Computer_M_0428013801_texture.mtl', (materials) => {
    materials.preload()
    
    const objLoader = new OBJLoader()
    // マテリアルローダーを使わず、自作の綺麗なマテリアルを適用
    objLoader.setPath('/model/')
    objLoader.load('Meshy_AI_Blank_Gray_Computer_M_0428013801_texture.obj', (object) => {
      loadedModel = object
      
      // 本体用マテリアル (光沢あり)
      const bodyMaterial = new THREE.MeshStandardMaterial({
        color: 0xdddddd, 
        metalness: 0.95,
        roughness: 0.1,
      })

      // スタンド用マテリアル (マットな白っぽいシルバー)
      const standMaterial = new THREE.MeshStandardMaterial({
        color: 0xeeeeee, 
        metalness: 0.3,
        roughness: 0.8,
      })

      object.traverse((node) => {
        if (node.isMesh) {
          const geometry = node.geometry
          const positions = geometry.attributes.position
          
          // 単一メッシュを高さで分けるために、面(Face)ごとのインデックスを分ける
          // 簡易的に高さを判定するためのグループ分け
          const vertexCount = positions.count
          const standIndices = []
          const bodyIndices = []
          
          // OBJがインデックス付きでない場合を考慮
          const indexAttribute = geometry.index
          if (indexAttribute) {
            for (let i = 0; i < indexAttribute.count; i += 3) {
              const v1 = indexAttribute.getX(i)
              const y = positions.getY(v1)
              // 基準値: 中心より下 (iMacのスタンド部分)
              if (y < 0.45) {
                standIndices.push(indexAttribute.getX(i), indexAttribute.getX(i+1), indexAttribute.getX(i+2))
              } else {
                bodyIndices.push(indexAttribute.getX(i), indexAttribute.getX(i+1), indexAttribute.getX(i+2))
              }
            }
            
            // 新しいジオメトリを作成してマテリアルを分ける
            geometry.clearGroups()
            const newIndices = [...standIndices, ...bodyIndices]
            geometry.setIndex(newIndices)
            geometry.addGroup(0, standIndices.length, 0) // Stand
            geometry.addGroup(standIndices.length, bodyIndices.length, 1) // Body
            node.material = [standMaterial, bodyMaterial]
          } else {
            // インデックスがない場合は全体に本体マテリアル
            node.material = bodyMaterial
          }
        }
      })
      
      const box = new THREE.Box3().setFromObject(object)
      const center = box.getCenter(new THREE.Vector3())
      object.position.sub(center)
      scene.add(object)
      
      const size = box.getSize(new THREE.Vector3())
      
      // 画面パネルの作成
      // 親(loadedModel)の子要素にするため、親のローカル座標系で配置
      const geometry = new THREE.PlaneGeometry(3.3, 1.9)
      const material = new THREE.MeshBasicMaterial({ 
        map: screenTextures[0],
        side: THREE.FrontSide
      })
      screenPlane = new THREE.Mesh(geometry, material)
      
      // 検証済みの最適な位置・サイズ・角度
      screenPlane.position.set(0, 0.14, .126)
      screenPlane.scale.set(0.53, 0.58, 1)
      screenPlane.rotation.x = -0.0401
      
      // モデルに直接追加
      loadedModel.add(screenPlane)
      
      const maxDim = Math.max(size.x, size.y, size.z)
      camera.position.set(0, 1, maxDim * 1.5)
      camera.lookAt(0, 1, 0)
      
      isLoading.value = false
    })
  })

  window.addEventListener('resize', onWindowResize)
}

function checkRotationAndSwitch() {
  if (!loadedModel || !screenPlane) return

  // 子要素にしたため、quaternionのコピーや位置の更新は不要になりました

  const forward = new THREE.Vector3(0, 0, 1)
  forward.applyQuaternion(loadedModel.quaternion)
  
  const cameraDir = new THREE.Vector3()
  camera.getWorldDirection(cameraDir)
  
  const dot = forward.dot(cameraDir)
  
  if (dot > 0.5 && !isBackFacing) {
    isBackFacing = true
    switchTexture()
  } else if (dot < -0.5 && isBackFacing) {
    isBackFacing = false
  }
}

function switchTexture() {
  if (!screenPlane) return
  currentTextureIndex = (currentTextureIndex + 1) % screenTextures.length
  screenPlane.material.map = screenTextures[currentTextureIndex]
}

function animate() {
  animationId = requestAnimationFrame(animate)
  if (controls) controls.update()
  checkRotationAndSwitch()
  renderer.render(scene, camera)
}

function onWindowResize() {
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
}
</script>

<template>
  <div ref="container" class="model-container">
    <div v-if="isLoading" class="loading-overlay">
      <div class="spinner"></div>
      <p>Loading 3D Model...</p>
    </div>
  </div>
</template>

<style scoped>
.model-container {
  width: 100vw;
  height: 100vh;
  display: block;
  position: relative;
}

.loading-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: #222;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: white;
  z-index: 10;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid rgba(255, 255, 255, 0.3);
  border-top-color: #fff;
  border-radius: 50%;
  animation: spin 1s ease-in-out infinite;
  margin-bottom: 10px;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
