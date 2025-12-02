<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>wkwkkwkwk ngakak</title>
    <!-- Credits to the owner "Tommy Ho" -->
    <style>
      * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
      }
    </style>
  </head>
  <body>
    <div id="root"></div>

    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://cdn.jsdelivr.net/npm/three/build/three.min.js"></script>

    <script>
      const { useEffect, useRef } = React;
      const THREE = window.THREE;

      const GhostScene = () => {
        const containerRef = useRef(null);

        useEffect(() => {
          if (!containerRef.current) return;

          const scene = new THREE.Scene();
          scene.fog = new THREE.FogExp2(0x111111, 0.08);

          const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
          camera.position.z = 3.5;

          const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
          renderer.setSize(window.innerWidth, window.innerHeight);
          renderer.setClearColor(0x0a0a0a);
          containerRef.current.appendChild(renderer.domElement);

          const ghostVertexShader = `
            uniform float time;
            varying vec2 vUv;
            varying vec3 vNormal;
            varying vec3 vPosition;
            
            void main() {
              vUv = uv;
              vNormal = normalize(normalMatrix * normal);
              
              vec3 pos = position;
              float wave = sin(pos.y * 3.0 + time * 2.0) * 0.1;
              pos.x += wave * 0.3;
              pos.z += cos(pos.y * 2.0 + time * 1.5) * 0.1;
              
              vPosition = pos;
              gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
            }
          `;

          const ghostFragmentShader = `
            uniform float time;
            uniform vec3 ghostColor;
            varying vec2 vUv;
            varying vec3 vNormal;
            varying vec3 vPosition;
            
            void main() {
              vec3 viewDir = normalize(cameraPosition - vPosition);
              float fresnel = pow(1.0 - max(dot(viewDir, vNormal), 0.0), 3.0);
              
              float pulse = sin(time * 2.0) * 0.2 + 0.8;
              float glow = fresnel * pulse;
              
              float noise = fract(sin(dot(vUv * 10.0 + time * 0.5, vec2(12.9898, 78.233))) * 43758.5453);
              glow += noise * 0.1;
              
              float fadeBottom = smoothstep(-1.5, 0.5, vPosition.y);
              float alpha = (glow * 0.6 + 0.2) * fadeBottom;
              
              vec3 color = ghostColor * (1.0 + glow * 0.5);
              
              gl_FragColor = vec4(color, alpha * 0.7);
            }
          `;

          const ghostMaterial = new THREE.ShaderMaterial({
            uniforms: {
              time: { value: 0 },
              ghostColor: { value: new THREE.Color(0.4, 0.4, 0.6) }
            },
            vertexShader: ghostVertexShader,
            fragmentShader: ghostFragmentShader,
            transparent: true,
            side: THREE.DoubleSide,
            blending: THREE.AdditiveBlending,
            depthWrite: false
          });

          const ghostGeometry = new THREE.SphereGeometry(1, 32, 32);
          ghostGeometry.scale(1, 1.5, 1);

          const ghost = new THREE.Mesh(ghostGeometry, ghostMaterial);
           ghost.position.set(0, 0.5, 0);
        ghost.scale.set(1.3, 1.3, 1.3);
        scene.add(ghost);

          /* ============================
               GHOST 2 (TAMBAHAN)
          ============================ */
          const ghost2Material = ghostMaterial.clone();
          ghost2Material.uniforms = {
            time: { value: 0 },
            ghostColor: { value: new THREE.Color(1.0, 0.85, 0.2) }
          };

          const ghost2 = new THREE.Mesh(ghostGeometry.clone(), ghost2Material);
                  ghost2.position.set(-3, 0.5, 0);
        ghost2.scale.set(1.2, 1.3, 1.2);
        scene.add(ghost2);


          /* ============================
               GHOST 3 (TAMBAHAN)
          ============================ */
          const ghost3Material = ghostMaterial.clone();
          ghost3Material.uniforms = {
            time: { value: 0 },
            ghostColor: { value: new THREE.Color(0.1, 0.5, 0.15) }
          };

          const ghost3 = new THREE.Mesh(ghostGeometry.clone(), ghost3Material);
          ghost3.position.set(3, 0.5, 0);
        ghost3.scale.set(1.2, 1.3, 1.2);
        scene.add(ghost3);

          /* === Mata (Ditingkatkan untuk ekspresi) === */

          const eyeVertexShader = `
            uniform float time;
            varying vec2 vUv;
            
            void main() {
              vUv = uv;
              vec3 pos = position;
              gl_Position = projectionMatrix * modelViewMatrix * vec4(pos, 1.0);
            }
          `;

          // eye fragment now supports pupilSize uniform (controls pupil radius)
          const eyeFragmentShader = `
            uniform float time;
            uniform float pupilSize; // controls pupil radius threshold
            varying vec2 vUv;
            
            void main() {
              vec2 center = vUv - vec2(0.5);
              float dist = length(center);
              
              // outer glow
              float outerGlow = smoothstep(0.5, 0.2, dist);
              
              // pupil controlled by uniform
              float pupil = smoothstep(pupilSize + 0.03, pupilSize, dist);
              
              // blinking effect (time-based subtle default)
              float blink = step(0.5, sin(time * 0.3) * 0.5 + 0.5);
              float blinkMask = smoothstep(0.2, 0.5, abs(vUv.y - 0.5));
              
              float alpha = outerGlow * (1.0 - pupil * 0.7) * mix(blinkMask, 1.0, blink);
              
              vec3 color = mix(vec3(0.1, 0.1, 0.3), vec3(0.4, 0.4, 0.6), outerGlow);
              
              gl_FragColor = vec4(color, alpha * 0.95);
            }
          `;

          // base eye material (we will clone for each eye and set pupilSize)
          const baseEyeMaterial = new THREE.ShaderMaterial({
            uniforms: { time: { value: 0 }, pupilSize: { value: 0.12 } },
            vertexShader: eyeVertexShader,
            fragmentShader: eyeFragmentShader,
            transparent: true,
            blending: THREE.AdditiveBlending,
            depthWrite: false
          });

          const eyeGeometry = new THREE.PlaneGeometry(0.3, 0.3);

          // Ghost 1 eyes (original)
          const leftEye = new THREE.Mesh(eyeGeometry, baseEyeMaterial);
          leftEye.position.set(-0.25, 0.3, 0.95);
          ghost.add(leftEye);

          const rightEye = new THREE.Mesh(eyeGeometry.clone(), baseEyeMaterial.clone());
          rightEye.material.uniforms.time = { value: 0 };
          rightEye.material.uniforms.pupilSize = { value: 0.12 };
          rightEye.position.set(0.25, 0.3, 0.95);
          ghost.add(rightEye);

          // Ghost 2 eyes (added) - clone materials so each eye can have different pupilSize & transforms
          const leftEye2 = new THREE.Mesh(eyeGeometry.clone(), baseEyeMaterial.clone());
          leftEye2.material.uniforms.time = { value: 0 };
          leftEye2.material.uniforms.pupilSize = { value: 0.12 };
          leftEye2.position.set(-0.25, 0.3, 0.95);
          ghost2.add(leftEye2);

          const rightEye2 = new THREE.Mesh(eyeGeometry.clone(), baseEyeMaterial.clone());
          rightEye2.material.uniforms.time = { value: 0 };
          rightEye2.material.uniforms.pupilSize = { value: 0.12 };
          rightEye2.position.set(0.25, 0.3, 0.95);
          ghost2.add(rightEye2);

          // Ghost 3 eyes (added)
          const leftEye3 = new THREE.Mesh(eyeGeometry.clone(), baseEyeMaterial.clone());
          leftEye3.material.uniforms.time = { value: 0 };
          leftEye3.material.uniforms.pupilSize = { value: 0.12 };
          leftEye3.position.set(-0.25, 0.3, 0.95);
          ghost3.add(leftEye3);

          const rightEye3 = new THREE.Mesh(eyeGeometry.clone(), baseEyeMaterial.clone());
          rightEye3.material.uniforms.time = { value: 0 };
          rightEye3.material.uniforms.pupilSize = { value: 0.12 };
          rightEye3.position.set(0.25, 0.3, 0.95);
          ghost3.add(rightEye3);

          /* Hujan, kabut, lampu — tetap seperti aslinya */

          const rainVertexShader = `
            attribute float speed;
            attribute float offset;
            uniform float time;
            varying float vAlpha;
            
            void main() {
              vec3 pos = position;
              float t = mod(time * speed + offset, 10.0);
              pos.y = 10.0 - t;
              
              vAlpha = smoothstep(0.0, 1.0, t) * smoothstep(10.0, 8.0, t);
              
              vec4 mvPosition = modelViewMatrix * vec4(pos, 1.0);
              gl_PointSize = 2.0;
              gl_Position = projectionMatrix * mvPosition;
            }
          `;

          const rainFragmentShader = `
            varying float vAlpha;
            
            void main() {
              vec2 center = gl_PointCoord - vec2(0.5);
              float dist = length(center);
              if (dist > 0.5) discard;
              
              gl_FragColor = vec4(0.7, 0.8, 0.9, vAlpha * 0.6);
            }
          `;

          const rainCount = 2000;
          const rainGeometry = new THREE.BufferGeometry();
          const positions = new Float32Array(rainCount * 3);
          const speeds = new Float32Array(rainCount);
          const offsets = new Float32Array(rainCount);

          for (let i = 0; i < rainCount; i++) {
            positions[i * 3] = (Math.random() - 0.5) * 20;
            positions[i * 3 + 1] = Math.random() * 10;
            positions[i * 3 + 2] = (Math.random() - 0.5) * 20;
            speeds[i] = Math.random() * 2 + 3;
            offsets[i] = Math.random() * 10;
          }

          rainGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
          rainGeometry.setAttribute('speed', new THREE.BufferAttribute(speeds, 1));
          rainGeometry.setAttribute('offset', new THREE.BufferAttribute(offsets, 1));

          const rainMaterial = new THREE.ShaderMaterial({
            uniforms: { time: { value: 0 } },
            vertexShader: rainVertexShader,
            fragmentShader: rainFragmentShader,
            transparent: true,
            blending: THREE.AdditiveBlending,
            depthWrite: false
          });

          const rain = new THREE.Points(rainGeometry, rainMaterial);
          scene.add(rain);

          const fogGeometry = new THREE.BufferGeometry();
          const fogCount = 300;
          const fogPositions = new Float32Array(fogCount * 3);
          const fogSizes = new Float32Array(fogCount);

          for (let i = 0; i < fogCount; i++) {
            const radius = Math.pow(Math.random(), 0.6) * 12;
            const theta = Math.random() * Math.PI * 2;
            const phi = Math.acos(2 * Math.random() - 1);

            fogPositions[i * 3] = radius * Math.sin(phi) * Math.cos(theta);
            fogPositions[i * 3 + 1] = radius * Math.sin(phi) * Math.sin(theta) * 0.6;
            fogPositions[i * 3 + 2] = radius * Math.cos(phi);

            fogSizes[i] = Math.random() * 1.5 + 0.5;
          }

          fogGeometry.setAttribute('position', new THREE.BufferAttribute(fogPositions, 3));
          fogGeometry.setAttribute('size', new THREE.BufferAttribute(fogSizes, 1));

          const fogVertexShader = `
            attribute float size;
            varying float vDepth;
            
            void main() {
              vDepth = (modelViewMatrix * vec4(position, 1.0)).z;
              vec4 mvPosition = modelViewMatrix * vec4(position, 1.0);
              gl_PointSize = size * (300.0 / -mvPosition.z);
              gl_Position = projectionMatrix * mvPosition;
            }
          `;

          const fogFragmentShader = `
            varying float vDepth;
            
            void main() {
              vec2 center = gl_PointCoord - vec2(0.5);
              float dist = length(center);
              
              float alpha = smoothstep(0.5, 0.0, dist);
              
              float depthFade = smoothstep(-15.0, -5.0, vDepth);
              
              gl_FragColor = vec4(0.3, 0.3, 0.35, alpha * 0.15 * depthFade);
            }
          `;

          const fogMaterial = new THREE.ShaderMaterial({
            vertexShader: fogVertexShader,
            fragmentShader: fogFragmentShader,
            transparent: true,
            blending: THREE.NormalBlending,
            depthWrite: false
          });

          const fog = new THREE.Points(fogGeometry, fogMaterial);
          scene.add(fog);

          const ambientLight = new THREE.AmbientLight(0x222244, 0.5);
          scene.add(ambientLight);

          const pointLight = new THREE.PointLight(0xff8844, 1.5, 10);
          pointLight.position.set(0, 1, 2);
          scene.add(pointLight);

          // -----------------------
          // Expression control state
          // -----------------------
          // Expressions: 0 = normal, 1 = U (squint-smile), 2 = melotot (big), 3 = wink (one-eye closed)
          let ghostExpr = [0, 0, 0]; // ghost1, ghost2, ghost3
          let lastSwitch = [0, 0, 0]; // last switch times (seconds)
          const exprInterval = 5.0; // seconds

          // helper: pick random expression index 0..3
          function randExpr() {
            return Math.floor(Math.random() * 4); // 0,1,2,3
          }

          // set initial random expr for ghost2 & ghost3
          ghostExpr[0] = 0; // keep ghost1 usually normal (but can be randomized too)
          ghostExpr[1] = randExpr();
          ghostExpr[2] = randExpr();

          // utility to apply expression to a pair of eyes (left,right) and a ghost root
          function applyExprToEyes(expr, leftEyeMesh, rightEyeMesh, ghostMesh, isRightOrLeftWink=false) {
            // Reset transforms first
            leftEyeMesh.scale.set(1,1,1);
            rightEyeMesh.scale.set(1,1,1);
            leftEyeMesh.rotation.set(0,0,0);
            rightEyeMesh.rotation.set(0,0,0);

            // default pupil size
            let pupil = 0.12;

            if (expr === 0) { // normal
              leftEyeMesh.scale.set(1,1,1);
              rightEyeMesh.scale.set(1,1,1);
              pupil = 0.12;
            } else if (expr === 1) { // U (squint smiling)
              // compress vertical (give "U" smile impression) and slightly tilt
              leftEyeMesh.scale.set(1.05, 0.55, 1);
              rightEyeMesh.scale.set(1.05, 0.55, 1);
              leftEyeMesh.rotation.z = -0.05;
              rightEyeMesh.rotation.z = 0.05;
              pupil = 0.08;
            } else if (expr === 2) { // melotot (big eyes)
              leftEyeMesh.scale.set(1.35, 1.35, 1);
              rightEyeMesh.scale.set(1.35, 1.35, 1);
              pupil = 0.18;
            } else if (expr === 3) { // wink: randomly close left or right eye
              // close left
              leftEyeMesh.scale.set(1, 0.12, 1); // squashed
              rightEyeMesh.scale.set(1.2, 1.2, 1);
              pupil = 0.10;
              // if isRightOrLeftWink true, swap closing side for variety
              if (isRightOrLeftWink) {
                // swap: close right instead
                leftEyeMesh.scale.set(1.2, 1.2, 1);
                rightEyeMesh.scale.set(1, 0.12, 1);
              }
            }

            // Apply pupil uniform to each eye material (their shader uses pupilSize uniform)
            if (leftEyeMesh.material && leftEyeMesh.material.uniforms && leftEyeMesh.material.uniforms.pupilSize) {
              leftEyeMesh.material.uniforms.pupilSize.value = pupil;
            }
            if (rightEyeMesh.material && rightEyeMesh.material.uniforms && rightEyeMesh.material.uniforms.pupilSize) {
              rightEyeMesh.material.uniforms.pupilSize.value = pupil;
            }
          }

          /* animate & expression switching */
          let time = 0;
          const animate = () => {
            requestAnimationFrame(animate);
            time += 0.016;

            // update time uniforms for all shader materials
            ghostMaterial.uniforms.time.value = time;
            ghost2Material.uniforms.time.value = time;
            ghost3Material.uniforms.time.value = time;
            rainMaterial.uniforms.time.value = time;

            // update eye time uniforms (all eyes)
            // ghost1
            if (leftEye.material.uniforms) leftEye.material.uniforms.time.value = time;
            if (rightEye.material.uniforms) rightEye.material.uniforms.time.value = time;
            // ghost2
            if (leftEye2.material.uniforms) leftEye2.material.uniforms.time.value = time;
            if (rightEye2.material.uniforms) rightEye2.material.uniforms.time.value = time;
            // ghost3
            if (leftEye3.material.uniforms) leftEye3.material.uniforms.time.value = time;
            if (rightEye3.material.uniforms) rightEye3.material.uniforms.time.value = time;

            // base ghost movement
            ghost.position.y = 0.5 + Math.sin(time * 0.8) * 0.3;
            ghost.rotation.y = Math.sin(time * 0.3) * 0.2;

            // ghost2 movement
            ghost2.position.y = 0.5 + Math.sin(time * 1.2) * 0.25;
            ghost2.rotation.y = Math.sin(time * 0.4) * 0.15;

            // ghost3 movement
            ghost3.position.y = 0.5 + Math.sin(time * 1.0) * 0.35;
            ghost3.rotation.y = Math.sin(time * 0.5) * 0.1;

            // Expression switching every exprInterval seconds for each ghost (independent)
            // ghost1: keep it mostly normal but we still allow changes sometimes
            if (time - lastSwitch[0] > exprInterval) {
              ghostExpr[0] = randExpr();
              lastSwitch[0] = time;
            }
            if (time - lastSwitch[1] > exprInterval) {
              ghostExpr[1] = randExpr();
              lastSwitch[1] = time;
            }
            if (time - lastSwitch[2] > exprInterval) {
              ghostExpr[2] = randExpr();
              lastSwitch[2] = time;
            }

            // Apply expressions (use a random wink side per change)
            applyExprToEyes(ghostExpr[0], leftEye, rightEye, ghost, Math.random() > 0.5);
            applyExprToEyes(ghostExpr[1], leftEye2, rightEye2, ghost2, Math.random() > 0.5);
            applyExprToEyes(ghostExpr[2], leftEye3, rightEye3, ghost3, Math.random() > 0.5);

            // small fog rotation and camera follow center ghost
            fog.rotation.y += 0.0005;
            camera.position.x = Math.sin(time * 0.1) * 0.5;
            camera.lookAt(ghost.position);

            renderer.render(scene, camera);
          };

          animate();

          const handleResize = () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
          };

          window.addEventListener('resize', handleResize);

          return () => {
            var _containerRef$current;
            window.removeEventListener('resize', handleResize);
            (_containerRef$current = containerRef.current) === null || _containerRef$current === void 0 ? void 0 : _containerRef$current.removeChild(renderer.domElement);
            renderer.dispose();
            ghostGeometry.dispose();
            ghostMaterial.dispose();
            rainGeometry.dispose();
            rainMaterial.dispose();
            fogGeometry.dispose();
            fogMaterial.dispose();
          };
        }, []);

        return /*#__PURE__*/(
          React.createElement("div", {
            ref: containerRef,
            style: { width: '100vw', height: '100vh', overflow: 'hidden' } }));


      };

      try {
        const container = document.getElementById('root');
        if (!container) {
          console.error('Root element (#root) not found in DOM. Add <div id="root"></div> to your HTML.');
        } else if (!ReactDOM || !ReactDOM.createRoot) {
          console.error('ReactDOM.createRoot not available. Make sure ReactDOM v18 is loaded.');
        } else {
          const root = ReactDOM.createRoot(container);
          root.render( /*#__PURE__*/React.createElement(GhostScene, null));
        }
      } catch (mountErr) {
        console.error('Mount error:', mountErr);
      }
    </script>
  </body>
</html>
