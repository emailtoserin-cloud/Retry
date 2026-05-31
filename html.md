#   
  
<html>  
  <head>  
    <title>**시뮬라크르의** **미궁**: 80**년대** **환영의** **그물망**</title>  
    <script src="https://aframe.io/releases/1.7.0/aframe.min.js"></script>  
      
    <script>  
      // **호버** **시** **브라운관** **노이즈**(**백색소음**) **효과** **연출**  
      AFRAME.registerComponent('tv-noise', {  
        init: function () {  
          let screen = this.el;  
          screen.addEventListener('mouseenter', function () {  
            screen.setAttribute('material', 'color', '#ffffff');  
            screen.setAttribute('material', 'emissive', '#ffffff');  
            screen.setAttribute('animation__glitch', 'property: position; dir: alternate; dur: 50; loop: true; to: 0 0.1 0.52');  
          });  
          screen.addEventListener('mouseleave', function () {  
            screen.setAttribute('material', 'color', '#111111');  
            screen.setAttribute('material', 'emissive', '#000000');  
            screen.removeAttribute('animation__glitch');  
            screen.setAttribute('position', '0 0.1 0.51');  
          });  
        }  
      });  
    </script>  
  </head>  
  <body>  
    <a-scene fog="type: exponential; color: #1a0033; density: 0.05" cursor="rayOrigin: mouse">  
        
      <a-light type="ambient" color="#111"></a-light>  
      <a-light type="point" color="#ff00a0" position="0 2 -5" intensity="2"></a-light> <a-light type="point" color="#00ffff" position="0 2 -15" intensity="2"></a-light> <a-light type="point" color="#00ff00" position="0 2 -25" intensity="1.5"></a-light> <a-entity position="0 1.6 0">  
        <a-camera look-controls wasd-controls></a-camera>  
      </a-entity>  
  
      <a-entity position="0 0 -5">  
        <a-box position="0 1.5 0" width="1.8" height="1.4" depth="1.2" color="#4a3018"></a-box>  
        <a-plane position="0 1.5 0.61" width="1.4" height="1.1" color="#111" class="clickable" tv-noise></a-plane>  
        <a-cylinder position="-0.5 2.5 0" radius="0.02" height="1.2" color="#888" rotation="0 0 35"></a-cylinder>  
        <a-cylinder position="0.5 2.5 0" radius="0.02" height="1.2" color="#888" rotation="0 0 -35"></a-cylinder>  
          
        <a-box position="-2.5 2.5 -1.5" width="1" height="0.6" depth="0.1" color="#333" rotation="10 30 0"  
               animation="property: rotation; to: 10 390 0; dur: 6000; loop: true; easing: linear"></a-box>  
        <a-box position="2.5 1.5 -1.5" width="1" height="0.6" depth="0.1" color="#888" rotation="-15 -20 0"  
               animation="property: rotation; to: -15 -380 0; dur: 5500; loop: true; easing: linear"></a-box>  
      </a-entity>  
  
      <a-plane position="0 0 -18" rotation="-90 0 0" width="60" height="60" color="#ff00a0" wireframe="true" opacity="0.3"></a-plane>  
  
      <a-entity position="0 0 -18">  
        <a-torus-knot position="-3 1.5 0" radius="0.8" radius-tubular="0.08" p="2" q="3" segments-radial="16" segments-tubular="100" color="#ff00a0"  
                      animation="property: rotation; to: 360 360 0; dur: 8000; loop: true; easing: linear"></a-torus-knot>  
        <a-torus-knot position="3 1.5 0" radius="0.8" radius-tubular="0.08" p="3" q="4" segments-radial="16" segments-tubular="100" color="#00ffff"  
                      animation="property: rotation; to: 0 360 360; dur: 7500; loop: true; easing: linear"></a-torus-knot>  
        <a-torus-knot position="0 3 2" radius="0.8" radius-tubular="0.08" p="2" q="5" segments-radial="16" segments-tubular="100" color="#00ff00"  
                      animation="property: rotation; to: 360 0 360; dur: 9000; loop: true; easing: linear"></a-torus-knot>  
          
        <a-entity position="0 1.5 -3">  
          <a-box width="0.2" height="0.2" depth="0.2" color="#00ff00" opacity="0.8"></a-box>  
          <a-box width="0.2" height="0.2" depth="0.2" color="#00ff00" opacity="0.8" position="0.2 0 0"></a-box>  
          <a-box width="0.2" height="0.2" depth="0.2" color="#00ff00" opacity="0.8" position="-0.2 0 0"></a-box>  
          <a-box width="0.2" height="0.2" depth="0.2" color="#00ff00" opacity="0.8" position="0 0.2 0"></a-box>  
          <a-box width="0.2" height="0.2" depth="0.2" color="#00ff00" opacity="0.8" position="0 0.4 0"></a-box>  
        </a-entity>  
        <a-text value="C:\> DESIRE_SIMULATION_%" position="-1.5 -1 0" color="#00ff00" width="6" font="monoid"></a-text>  
      </a-entity>  
  
      <a-entity position="0 0 -28">  
        <a-text value="> C:\\ SYSTEM FAILURE\n> ORIGINAL_BODY_NOT_FOUND\n> LOADING_SIMULATED_EGO_%"   
                position="-2.5 2 0" color="#00ff00" width="6"  
                font="monoid"   
                animation="property: opacity; from: 1; to: 0.1; dur: 600; loop: true; dir: alternate"></a-text>  
          
        <a-sphere position="0 1.5 0" radius="8" color="#00ff00" wireframe="true" opacity="0.1" side="double"  
                  animation="property: rotation; to: 0 360 0; dur: 25000; loop: true; easing: linear"></a-sphere>  
        <a-sphere position="0 1.5 0" radius="7" color="#ff00a0" wireframe="true" opacity="0.05" side="double"  
                  animation="property: rotation; to: 0 -360 0; dur: 20000; loop: true; easing: linear"></a-sphere>  
          
        <a-box position="-1 1 0" scale="0.1 0.1 0.1" color="#00ff00" wireframe="true"></a-box>  
        <a-box position="1 2 1" scale="0.1 0.1 0.1" color="#ff00a0" wireframe="true"></a-box>  
        <a-box position="0 3 -1" scale="0.1 0.1 0.1" color="#00ffff" wireframe="true"></a-box>  
      </a-entity>  
  
      <a-sky color="#020005"></a-sky>  
    </a-scene>  
  </body>  
</html>  
