# Introducción a Tecnologías Inmersivas y A-frame 🌐🎮

## Índice
1. [¿Qué es XR, VR y AR?](#qué-es-xr-vr-y-ar)  
2. [¿Qué es A-Frame?](#qué-es-a-frame)  
3. [Tecnologías inmersivas: nativas vs web](#tecnologías-inmersivas-nativas-vs-web)  
4. [Objetivos de la clase](#objetivos-de-la-clase)  
5. [Recursos y links](#recursos-y-links)  
6. [Cómo usar este repositorio](#cómo-usar-este-repositorio)  

---

## ¿Qué es XR, VR y AR?
- **XR (Extended Reality)**: término que engloba todas las realidades inmersivas (VR, AR, MR).  
- **VR (Virtual Reality)**: realidad completamente virtual, el usuario se sumerge en un entorno digital (ejemplo: Oculus Quest).  
- **AR (Augmented Reality)**: mezcla del mundo real con elementos virtuales superpuestos (ejemplo: filtros de Instagram o ARKit en iOS).  
- **MR (Mixed Reality)**: combina VR y AR, permitiendo interacción avanzada con elementos digitales en el mundo físico (ejemplo: HoloLens).  

---

## ¿Qué es A-Frame?
[A-Frame](https://aframe.io/) es un **framework web para crear experiencias de realidad virtual** usando HTML y JavaScript.  

Características principales:
- Permite crear escenas 3D y VR directamente en el navegador.  
- Compatible con Oculus, HTC Vive, Cardboard y navegadores de escritorio/móvil.  
- Se construye con **entidades (`<a-entity>`)** fáciles de usar, ideales para principiantes.  
- Extensible con componentes de la comunidad.  

Ejemplo básico:  
```html
<html>
  <head>
    <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
  </head>
  <body>
    <a-scene>
      <a-box position="0 1 -3" rotation="0 45 0" color="tomato"></a-box>
      <a-sphere position="2 1 -5" radius="1" color="skyblue"></a-sphere>
      <a-plane rotation="-90 0 0" width="10" height="10" color="#7BC8A4"></a-plane>
      <a-sky color="#ECECEC"></a-sky>
    </a-scene>
  </body>
</html>
```

⸻

## **Tecnologías inmersivas: nativas vs web**

| **Característica** | **Tecnologías nativas** | **Tecnologías web** |
| --- | --- | --- |
| **Dónde se ejecutan** | En apps instaladas (ej: Unity, Unreal Engine) | En el navegador (ej: A-Frame, Three.js, WebXR) |
| **Rendimiento** | Alto, optimizado para el hardware | Limitado por el navegador |
| **Acceso a hardware** | Completo: sensores, cámaras, controles avanzados | Parcial, depende de lo que permita el navegador |
| **Facilidad de compartir** | Necesitan instalación o tienda de apps | Se comparte con un simple link |
| **Curva de aprendizaje** | Más compleja (programación avanzada, motores gráficos) | Más accesible (HTML, JS, frameworks web) |
| **Casos de uso** | Videojuegos VR, simuladores, apps de AR complejas | Educación, prototipos, experiencias accesibles en web |

👉 En resumen:

- **Nativas** = potencia y optimización.
- **Web** = accesibilidad y facilidad de compartir.

---

## **Objetivos de la clase**

- Conocer los conceptos básicos de XR (VR, AR, MR).
- Entender las diferencias entre tecnologías inmersivas nativas y web.
- Aprender a crear una primera escena en A-Frame.
- Comprender cómo funcionan las entidades y componentes.
- Explorar casos de uso de XR en web.

---

## **Recursos y links**

📚 Documentación y artículos:

- [Página oficial de A-Frame](https://aframe.io/)
- [MDN – Introducción a WebXR](https://developer.mozilla.org/es/docs/Web/API/WebXR_Device_API)
- [WebXR Samples (Mozilla)](https://immersive-web.github.io/webxr-samples/)
- [Intro a Realidad Extendida (XR)](https://www.vive.com/eu/explore-xr/)

🛠️ Herramientas recomendadas:

- [Glitch](https://glitch.com/) → para prototipar en vivo.
- [CodeSandbox](https://codesandbox.io/) → para proyectos rápidos.
- [Three.js](https://threejs.org/) → librería 3D en la que se apoya A-Frame.
- [8thWall](https://www.8thwall.com/) → para AR web.
