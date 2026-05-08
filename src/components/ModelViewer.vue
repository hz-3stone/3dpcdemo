<script setup>
import { onMounted, onUnmounted, ref } from 'vue'
import * as THREE from 'three'
import { OBJLoader } from 'three/addons/loaders/OBJLoader.js'
import { MTLLoader } from 'three/addons/loaders/MTLLoader.js'
import { OrbitControls } from 'three/addons/controls/OrbitControls.js'
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js'
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js'
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js'
import { SMAAPass } from 'three/addons/postprocessing/SMAAPass.js'
import { OutputPass } from 'three/addons/postprocessing/OutputPass.js'

const container = ref(null)
const isLoading = ref(true)
let scene, camera, renderer, controls, animationId, composer, grid
let loadedModel
let screenPlane
let screenTextures = []
let currentTextureIndex = 0
let textureInterval

const imagePaths = [
  '/images/site1.png',
  '/images/site2.png',
  '/images/site3.png',
  '/images/site4.png'
]

onMounted(() => {
  init()
  animate()
  textureInterval = setInterval(switchTexture, 3000)
})

onUnmounted(() => {
  cancelAnimationFrame(animationId)
  window.removeEventListener('resize', onWindowResize)
  if (textureInterval) clearInterval(textureInterval)
  
  if (controls) controls.dispose()
  
  screenTextures.forEach(t => t.dispose())
  
  if (screenPlane) {
    if (screenPlane.geometry) screenPlane.geometry.dispose()
    if (screenPlane.material) screenPlane.material.dispose()
  }

  if (grid) {
    grid.geometry.dispose()
    grid.material.dispose()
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
  scene.background = new THREE.Color(0x050505)

  camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000)
  camera.position.set(0, 1, 5)

  renderer = new THREE.WebGLRenderer({ antialias: true })
  renderer.setSize(window.innerWidth, window.innerHeight)
  renderer.setPixelRatio(window.devicePixelRatio)
  renderer.toneMapping = THREE.ReinhardToneMapping
  container.value.appendChild(renderer.domElement)

  // ポストプロセス設定 (Bloom + SMAA)
  const renderScene = new RenderPass(scene, camera)
  
  const bloomPass = new UnrealBloomPass(
    new THREE.Vector2(window.innerWidth, window.innerHeight),
    0.1, // 強度を下げて柔らかく
    1.0, // 半径を広げて光を拡散
    0.90 // 閾値
  )

  const smaaPass = new SMAAPass(
    window.innerWidth * window.devicePixelRatio,
    window.innerHeight * window.devicePixelRatio
  )
  
  const outputPass = new OutputPass()

  composer = new EffectComposer(renderer)
  composer.addPass(renderScene)
  composer.addPass(bloomPass)
  composer.addPass(smaaPass)
  composer.addPass(outputPass)

  const ambientLight = new THREE.AmbientLight(0xffffff, 0.5)
  scene.add(ambientLight)

  const directionalLight = new THREE.DirectionalLight(0xffffff, 1.5)
  directionalLight.position.set(5, 10, 7.5)
  scene.add(directionalLight)

  const backLight = new THREE.DirectionalLight(0xff00ff, 1.0)
  backLight.position.set(-5, 5, -10)
  scene.add(backLight)

  const spotLight = new THREE.SpotLight(0xffffff, 10)
  spotLight.position.set(5, 5, 5)
  spotLight.angle = Math.PI / 6
  spotLight.penumbra = 1
  spotLight.decay = 2
  spotLight.distance = 20
  scene.add(spotLight)

  // 画面からの照り返しをシミュレートするポイントライト
  const screenLight = new THREE.PointLight(0x00ffff, 1.0, 5)
  screenLight.position.set(0, 0.2, 0.5)
  scene.add(screenLight)

  // グラウンドグリッドの追加
  grid = new THREE.GridHelper(50, 50, 0x333333, 0x222222)
  grid.position.y = -1.1
  scene.add(grid)

  controls = new OrbitControls(camera, renderer.domElement)
  controls.enableDamping = true
  controls.autoRotate = false // 回転を停止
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
    objLoader.setPath('/model/')
    objLoader.load('Meshy_AI_Blank_Gray_Computer_M_0428013801_texture.obj', (object) => {
      loadedModel = object
      
      // 暗い場所での質感を重視
      const bodyMaterial = new THREE.MeshStandardMaterial({
        color: 0x999999,
        metalness: 0.9,
        roughness: 0.2,
      })

      const standMaterial = new THREE.MeshStandardMaterial({
        color: 0xeeeeee, 
        metalness: 0.5,
        roughness: 0.8,
      })

      object.traverse((node) => {
        if (node.isMesh) {
          const geometry = node.geometry
          const positions = geometry.attributes.position
          const indexAttribute = geometry.index
          if (indexAttribute) {
            const standIndices = []
            const bodyIndices = []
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
            geometry.addGroup(0, standIndices.length, 0)
            geometry.addGroup(standIndices.length, bodyIndices.length, 1)
            node.material = [standMaterial, bodyMaterial]
          } else {
            // インデックスがない場合は全体に本体マテリアル
            node.material = bodyMaterial
          }
        }
      })
      
      const box = new THREE.Box3().setFromObject(object)
      const center = box.getCenter(new THREE.Vector3())
      const size = box.getSize(new THREE.Vector3())
      
      object.position.sub(center)
      object.rotation.y = -0.5
      scene.add(object)

      if (grid) grid.position.y = -size.y / 2
      
      // 画面パネルの作成
      // 親(loadedModel)の子要素にするため、親のローカル座標系で配置
      const geometry = new THREE.PlaneGeometry(3.3, 1.9)
      const material = new THREE.ShaderMaterial({
        uniforms: {
          tDiffuse: { value: screenTextures[0] },
          uTime: { value: 0 },
          uGlitch: { value: 0 },
          uBrightness: { value: 1.1 }
        },
        vertexShader: `
          varying vec2 vUv;
          void main() {
            vUv = uv;
            gl_Position = projectionMatrix * modelViewMatrix * vec4(position, 1.0);
          }
        `,
        fragmentShader: `
          uniform sampler2D tDiffuse;
          uniform float uTime;
          uniform float uGlitch;
          uniform float uBrightness;
          varying vec2 vUv;

          float random(vec2 st) {
            return fract(sin(dot(st.xy, vec2(12.9898,78.233))) * 43758.5453123);
          }

          void main() {
            vec2 uv = vUv;
            
            if (uGlitch > 0.1) {
              float noise = random(vec2(floor(uv.y * 15.0), uTime));
              if (noise < uGlitch * 0.5) {
                uv.x += (random(vec2(uTime)) - 0.5) * uGlitch * 0.2;
              }
            }

            float r = texture2D(tDiffuse, uv + vec2(uGlitch * 0.02, 0.0)).r;
            float g = texture2D(tDiffuse, uv).g;
            float b = texture2D(tDiffuse, uv - vec2(uGlitch * 0.02, 0.0)).b;
            
            vec3 color = vec3(r, g, b) * uBrightness;

            if (uGlitch > 0.0) {
              float n = (random(uv + uTime) - 0.5) * uGlitch * 1.5;
              color += n;
            }

            gl_FragColor = vec4(color, 1.0);
          }
        `,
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

function switchTexture() {
  if (!screenPlane) return
  
  screenPlane.material.uniforms.uGlitch.value = 1.0
  
  setTimeout(() => {
    currentTextureIndex = (currentTextureIndex + 1) % screenTextures.length
    screenPlane.material.uniforms.tDiffuse.value = screenTextures[currentTextureIndex]
  }, 150)
}

function animate() {
  animationId = requestAnimationFrame(animate)
  if (controls) controls.update()
  
  if (screenPlane && screenPlane.material.uniforms) {
    screenPlane.material.uniforms.uTime.value += 0.05
    if (screenPlane.material.uniforms.uGlitch.value > 0) {
      screenPlane.material.uniforms.uGlitch.value *= 0.85
      if (screenPlane.material.uniforms.uGlitch.value < 0.01) {
        screenPlane.material.uniforms.uGlitch.value = 0
      }
    }
  }

  if (composer) {
    composer.render()
  } else {
    renderer.render(scene, camera)
  }
}

function onWindowResize() {
  camera.aspect = window.innerWidth / window.innerHeight
  camera.updateProjectionMatrix()
  renderer.setSize(window.innerWidth, window.innerHeight)
  if (composer) {
    composer.setSize(window.innerWidth, window.innerHeight)
  }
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
