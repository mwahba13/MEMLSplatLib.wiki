# 1. Hello World

To get your scene up and running you must follow a few steps. These steps are laid out in the HelloWorld.ts sample included with the project. Since this library uses three.js, many of the steps are similar to how you would set up a scene in three.js. Since this library is a wrapper around [three.js](https://threejs.org/docs/) and [Luma.AI's WebGL Library](https://lumalabs.ai/luma-web-library), the documentation for both those tools can be very helpful for understanding why we take some of these steps.

## Initialize renderer and scene
```
let renderer = new three.WebGLRenderer({});
renderer.setSize(window.innerWidth, window.innerHeight, false);
document.body.appendChild(renderer.domElement);

let scene = new three.Scene();
```

## Initalize Camera
```
let camera = new three.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
camera.position.z = 5;
```

## Initalize Splat Object
An object of the class Splat is an abstraction of a Gaussian Splat which can be added to your scene.