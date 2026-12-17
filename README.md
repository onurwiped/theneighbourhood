<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>The Neighbourhood - 3D Christmas Tree</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      overflow: hidden;
      background-color: #a81018;
      font-family: 'Helvetica Neue', Arial, sans-serif;
    }
    canvas { display: block; }
    .label {
      position: absolute;
      top: 28px;
      left: 32px;
      color: #f4f1ea;
      letter-spacing: 0.12em;
      font-size: 16px;
      font-weight: 700;
      line-height: 1.2;
      pointer-events: none;
      text-transform: uppercase;
      opacity: 0.92;
    }
    .hint {
      position: absolute;
      bottom: 20px;
      width: 100%;
      text-align: center;
      color: rgba(255, 255, 255, 0.55);
      font-size: 12px;
      letter-spacing: 0.08em;
      pointer-events: none;
    }
  </style>
</head>
<body>
  <div class="label">THE<br>NEIGHBOURHOOD</div>
  <div class="hint">Döndürmek için sürükle • Yakınlaştırmak için kaydır</div>

  <script type="importmap">
    {
      "imports": {
        "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
        "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
      }
    }
  </script>

  <script type="module">
    import * as THREE from 'three';
    import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

    // Sahne & Kamera
    const scene = new THREE.Scene();
    scene.background = new THREE.Color('#a81018');
    scene.fog = new THREE.Fog('#a81018', 16, 36);

    const camera = new THREE.PerspectiveCamera(42, window.innerWidth / window.innerHeight, 0.1, 100);
    camera.position.set(0, 3.8, 12.5);

    const renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(window.innerWidth, window.innerHeight);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    renderer.shadowMap.enabled = true;
    document.body.appendChild(renderer.domElement);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.target.set(0, 2.7, 0);
    controls.minDistance = 6;
    controls.maxDistance = 20;
    controls.maxPolarAngle = Math.PI / 1.9;

    // Işıklar
    const ambient = new THREE.AmbientLight('#ffe8e8', 0.85);
    scene.add(ambient);

    const keyLight = new THREE.DirectionalLight('#fff5e6', 1.4);
    keyLight.position.set(6, 10, 8);
    keyLight.castShadow = true;
    scene.add(keyLight);

    const rimLight = new THREE.DirectionalLight('#ff6b6b', 0.6);
    rimLight.position.set(-7, 5, -6);
    scene.add(rimLight);

    // Ana grup
    const treeGroup = new THREE.Group();
    scene.add(treeGroup);

    // Zemin
    const floor = new THREE.Mesh(
      new THREE.CylinderGeometry(4.5, 4.8, 0.15, 40),
      new THREE.MeshStandardMaterial({ color: '#8a0c13', roughness: 0.9 })
    );
    floor.position.y = -0.08;
    floor.receiveShadow = true;
    scene.add(floor);

    // Gövde
    const trunk = new THREE.Mesh(
      new THREE.CylinderGeometry(0.32, 0.45, 1.4, 12),
      new THREE.MeshStandardMaterial({ color: '#6b3e26', roughness: 0.9 })
    );
    trunk.position.y = 0.7;
    trunk.castShadow = true;
    treeGroup.add(trunk);

    // Ağaç katmanları
    const foliageMat = new THREE.MeshStandardMaterial({
      color: '#1b6e42',
      roughness: 0.75,
      flatShading: true
    });

    const layers = [
      { r: 2.35, h: 2.0, y: 2.0 },
      { r: 1.95, h: 1.9, y: 3.1 },
      { r: 1.5,  h: 1.75, y: 4.15 },
      { r: 1.05, h: 1.55, y: 5.1 },
      { r: 0.6,  h: 1.2,  y: 5.95 }
    ];

    layers.forEach((l, i) => {
      const cone = new THREE.Mesh(new THREE.ConeGeometry(l.r, l.h, 11), foliageMat);
      cone.position.y = l.y;
      cone.rotation.y = i * 0.4;
      cone.castShadow = true;
      cone.receiveShadow = true;
      treeGroup.add(cone);
    });

    // Gümüş Koli Bantları
    const tapeMat = new THREE.MeshStandardMaterial({
      color: '#bfc5c9',
      roughness: 0.45,
      metalness: 0.35
    });

    const tapes = [
      { pos: [-0.95, 2.75, 1.15], rot: [0.25, -0.5, 0.65], scale: [1.1, 0.24, 0.08] },
      { pos: [0.75, 2.45, 1.35],  rot: [0.2, 0.4, -0.5],  scale: [1.0, 0.22, 0.08] },
      { pos: [0.15, 3.85, 1.05],  rot: [0.15, 0.15, 0.35], scale: [0.95, 0.2, 0.08] },
      { pos: [-0.35, 4.75, 0.72], rot: [0.2, -0.25, -0.4], scale: [0.75, 0.18, 0.08] }
    ];

    tapes.forEach(t => {
      const strip = new THREE.Mesh(new THREE.BoxGeometry(1, 1, 1), tapeMat);
      strip.position.set(...t.pos);
      strip.rotation.set(...t.rot);
      strip.scale.set(...t.scale);
      treeGroup.add(strip);
    });

    // Süsler ve Işıklar
    const ornamentColors = ['#ff3b7f', '#ffd23f', '#4ecdc4', '#ff595e', '#f4f1ea'];
    const lights = [];

    for (let i = 0; i < 42; i++) {
      const t = Math.random();
      const y = 1.4 + t * 4.4;
      const maxR = (1 - t) * 2.15 + 0.22;
      const angle = Math.random() * Math.PI * 2;
      const x = Math.cos(angle) * maxR;
      const z = Math.sin(angle) * maxR;

      const isBulb = i % 2 === 0;
      const color = ornamentColors[i % ornamentColors.length];

      if (isBulb) {
        const bulbMat = new THREE.MeshStandardMaterial({
          color,
          emissive: color,
          emissiveIntensity: 1.6
        });
        const bulb = new THREE.Mesh(new THREE.SphereGeometry(0.065, 10, 10), bulbMat);
        bulb.position.set(x, y, z);
        treeGroup.add(bulb);
        lights.push({ mat: bulbMat, speed: 1.5 + Math.random() * 2.5, offset: Math.random() * 10 });
      } else {
        const ball = new THREE.Mesh(
          new THREE.SphereGeometry(0.13, 16, 16),
          new THREE.MeshStandardMaterial({ color, metalness: 0.55, roughness: 0.2 })
        );
        ball.position.set(x, y, z);
        treeGroup.add(ball);
      }
    }

    // Tepedeki Ters Ev (The Neighbourhood Logosu)
    const topper = new THREE.Group();
    topper.position.set(0, 7.0, 0);
    topper.rotation.z = Math.PI - 0.12; // Ters duruş

    const houseBody = new THREE.Mesh(
      new THREE.BoxGeometry(0.85, 0.72, 0.72),
      new THREE.MeshStandardMaterial({ color: '#f4f1ea', roughness: 0.4 })
    );
    topper.add(houseBody);

    const roof = new THREE.Mesh(
      new THREE.ConeGeometry(0.75, 0.55, 4),
      new THREE.MeshStandardMaterial({ color: '#d91620', roughness: 0.4 })
    );
    roof.rotation.y = Math.PI / 4;
    roof.position.y = 0.62;
    topper.add(roof);

    // Pencereler
    const winMat = new THREE.MeshStandardMaterial({ color: '#d91620' });
    [-0.18, 0.18].forEach(wx => {
      const win = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.18, 0.75), winMat);
      win.position.set(wx, 0.05, 0);
      topper.add(win);
    });

    treeGroup.add(topper);

    // Stilize Siyah Kediler
    function createCat() {
      const cat = new THREE.Group();
      const fur = new THREE.MeshStandardMaterial({ color: '#111111', roughness: 0.65 });
      const eyeMat = new THREE.MeshBasicMaterial({ color: '#ffd93d' });

      // Gövde
      const body = new THREE.Mesh(new THREE.CapsuleGeometry(0.18, 0.42, 8, 12), fur);
      cat.add(body);

      // Kafa
      const head = new THREE.Mesh(new THREE.SphereGeometry(0.19, 14, 14), fur);
      head.position.set(0, 0.36, 0.08);
      cat.add(head);

      // Kulaklar
      [-0.1, 0.1].forEach(ex => {
        const ear = new THREE.Mesh(new THREE.ConeGeometry(0.07, 0.16, 4), fur);
        ear.position.set(ex, 0.54, 0.06);
        ear.rotation.z = ex < 0 ? 0.25 : -0.25;
        cat.add(ear);
      });

      // Gözler
      [-0.07, 0.07].forEach(ex => {
        const eye = new THREE.Mesh(new THREE.SphereGeometry(0.032, 8, 8), eyeMat);
        eye.position.set(ex, 0.38, 0.25);
        cat.add(eye);
      });

      // Kuyruk
      const tail = new THREE.Mesh(new THREE.CylinderGeometry(0.035, 0.045, 0.48, 8), fur);
      tail.position.set(0, -0.05, -0.25);
      tail.rotation.x = -0.9;
      cat.add(tail);

      return cat;
    }

    const catPlacements = [
      { pos: [-0.9, 0.38, 1.85], rot: [0, 0.35, 0] },      // Yerde oturan
      { pos: [1.35, 0.38, 1.2],  rot: [0, -0.6, 0] },      // Sağ alt
      { pos: [1.45, 3.3, 0.85],  rot: [0.3, -0.9, 0.65] }, // Sağda tırmanan
      { pos: [-1.75, 2.25, 0.9], rot: [0.2, 0.9, -0.6] },  // Solda tutunan
      { pos: [-0.85, 5.2, 0.4],  rot: [0.15, 0.5, -0.35] } // Üstte duran
    ];

    catPlacements.forEach(c => {
      const cat = createCat();
      cat.position.set(...c.pos);
      cat.rotation.set(...c.rot);
      treeGroup.add(cat);
    });

    // Animasyon Döngüsü
    const clock = new THREE.Clock();
    function animate() {
      requestAnimationFrame(animate);
      const t = clock.getElapsedTime();

      treeGroup.rotation.y = Math.sin(t * 0.25) * 0.35;
      topper.rotation.y = t * 0.6;

      lights.forEach(l => {
        l.mat.emissiveIntensity = 1.1 + Math.sin(t * l.speed + l.offset) * 0.8;
      });

      controls.update();
      renderer.render(scene, camera);
    }
    animate();

    window.addEventListener('resize', () => {
      camera.aspect = window.innerWidth / window.innerHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(window.innerWidth, window.innerHeight);
    });
  </script>
</body>
</html>