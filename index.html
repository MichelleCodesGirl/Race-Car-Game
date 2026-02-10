<!DOCTYPE html>
<html>
<head>
    <title>CYBER-DRIFT: NEON RACER</title>
    <style>
        :root { --neon: #00f2ff; --speed: #ff00ff; --glass: rgba(10, 20, 35, 0.9); }
        body { margin: 0; overflow: hidden; background: #000; font-family: 'Orbitron', sans-serif; }
        
        #ui { 
            position: absolute; top: 0; left: 0; width: 100%; height: 100%; 
            pointer-events: none; color: white; 
        }
        #speedometer { 
            position: absolute; bottom: 40px; left: 40px; 
            padding: 20px; background: var(--glass); 
            border-left: 5px solid var(--speed);
        }
        #kmh { font-size: 48px; font-weight: 900; color: var(--speed); }
        #hint { position: absolute; top: 20px; width: 100%; text-align: center; color: var(--neon); letter-spacing: 2px; }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&display=swap" rel="stylesheet">
</head>
<body>

    <div id="ui">
        <div id="speedometer">
            <div style="font-size: 10px; opacity: 0.6;">VELOCITY</div>
            <span id="kmh">0</span> <span style="font-size: 14px;">KM/H</span>
        </div>
        <div id="hint">WASD TO DRIVE | SHIFT TO DRIFT</div>
    </div>

    <script type="importmap">
        { "imports": { "three": "https://unpkg.com/three@0.160.0/build/three.module.js" } }
    </script>

    <script type="module">
        import * as THREE from 'three';

        // --- ENGINE SETUP ---
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x020408);
        scene.fog = new THREE.Fog(0x020408, 50, 400);

        const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
        const renderer = new THREE.WebGLRenderer({ antialias: true });
        renderer.setSize(window.innerWidth, window.innerHeight);
        document.body.appendChild(renderer.domElement);

        // --- LIGHTING ---
        scene.add(new THREE.AmbientLight(0x4040ff, 0.5));
        const headLight = new THREE.SpotLight(0xffffff, 10);
        headLight.position.set(0, 5, 0);
        scene.add(headLight);

        // --- THE CAR (Realistic Aesthetic) ---
        const car = new THREE.Group();
        
        // Main Body
        const body = new THREE.Mesh(
            new THREE.BoxGeometry(2.5, 0.8, 5), 
            new THREE.MeshStandardMaterial({ color: 0x111111, metalness: 1, roughness: 0.2 })
        );
        
        // Cockpit (Glass)
        const glass = new THREE.Mesh(
            new THREE.BoxGeometry(2.2, 0.6, 2), 
            new THREE.MeshStandardMaterial({ color: 0x00f2ff, transparent: true, opacity: 0.5 })
        );
        glass.position.set(0, 0.6, 0);

        // Spoiler
        const spoiler = new THREE.Mesh(new THREE.BoxGeometry(2.5, 0.1, 0.8), new THREE.MeshStandardMaterial({color: 0x111111}));
        spoiler.position.set(0, 0.8, -2.1);
        
        // Underglow
        const glow = new THREE.PointLight(0xff00ff, 2, 10);
        glow.position.y = -0.5;

        car.add(body, glass, spoiler, glow);
        scene.add(car);

        // --- ENVIRONMENT: INFINITE ROAD ---
        const roadGroup = new THREE.Group();
        scene.add(roadGroup);

        function createRoadSegment(z) {
            const seg = new THREE.Group();
            const roadGeo = new THREE.PlaneGeometry(40, 100);
            const roadMat = new THREE.MeshStandardMaterial({ color: 0x050505 });
            const road = new THREE.Mesh(roadGeo, roadMat);
            road.rotation.x = -Math.PI / 2;
            
            // Side Neon Rails
            const railGeo = new THREE.BoxGeometry(0.5, 1, 100);
            const railMat = new THREE.MeshBasicMaterial({ color: 0x00f2ff });
            const r1 = new THREE.Mesh(railGeo, railMat);
            const r2 = new THREE.Mesh(railGeo, railMat);
            r1.position.set(-20, 0.5, 0);
            r2.position.set(20, 0.5, 0);

            seg.add(road, r1, r2);
            seg.position.z = z;
            roadGroup.add(seg);
            return seg;
        }

        let segments = [];
        for(let i=0; i<5; i++) {
            segments.push(createRoadSegment(-i * 100));
        }

        // --- PHYSICS & CONTROLS ---
        let velocity = 0;
        let steering = 0;
        const keys = {};
        window.onkeydown = (e) => keys[e.code] = true;
        window.onkeyup = (e) => keys[e.code] = false;

        function updatePhysics() {
            // Acceleration
            if (keys['KeyW']) velocity += 0.2;
            if (keys['KeyS']) velocity -= 0.15;
            
            // Friction/Drag
            velocity *= 0.98;
            
            // Steering
            if (Math.abs(velocity) > 0.1) {
                const steerDir = velocity > 0 ? 1 : -1;
                if (keys['KeyA']) steering += 0.005 * steerDir;
                if (keys['KeyD']) steering -= 0.005 * steerDir;
            }
            steering *= 0.92;

            car.position.z -= velocity;
            car.position.x += steering * velocity * 2;
            car.rotation.y = steering * 10;
            car.rotation.z = -steering * 5; // Banking tilt

            // UI Update
            document.getElementById('kmh').innerText = Math.abs(Math.round(velocity * 20));

            // Camera follow
            camera.position.lerp(new THREE.Vector3(car.position.x, car.position.y + 4, car.position.z + 12), 0.1);
            camera.lookAt(car.position.x, car.position.y + 2, car.position.z - 10);
            
            headLight.position.set(car.position.x, 5, car.position.z);
            headLight.target = car;

            // Endless Road Logic
            segments.forEach(seg => {
                if (car.position.z < seg.position.z - 100) {
                    seg.position.z -= 500;
                }
            });
        }

        function animate() {
            requestAnimationFrame(animate);
            updatePhysics();
            renderer.render(scene, camera);
        }
        animate();
    </script>
</body>
</html>
