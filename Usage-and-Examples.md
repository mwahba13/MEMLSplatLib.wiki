# 1. Hello World

To get your scene up and running you must follow a few steps. These steps are laid out in the HelloWorld.ts sample included with the project. Since this library uses three.js, many of the steps are similar to how you would set up a scene in three.js. Since this library is a wrapper around [three.js](https://threejs.org/docs/) and [Luma.AI's WebGL Library](https://lumalabs.ai/luma-web-library), the documentation for both those tools can be very helpful for understanding why we take some of these steps.

***

**Initialize Renderer and Scene**
```
let renderer = new three.WebGLRenderer({});
renderer.setSize(window.innerWidth, window.innerHeight, false);
document.body.appendChild(renderer.domElement);

let scene = new three.Scene();
```

***

**Initalize Camera**
```
let camera = new three.PerspectiveCamera(75, window.innerWidth/window.innerHeight, 0.1, 1000);
camera.position.z = 5;
```

***

**Initalize Splat Objects**

An object of the Splat class is an abstraction of a Gaussian Splat which can be added to your scene. It is mostly a wrapper around the [LumaSplatsThree](https://lumalabs.ai/luma-web-library) class with some extended functionality allowing sequencing and scripted actions to occur at given time points. The URL given as an argument in the Splat constructor is the URL of any splat from [Luma.Ai's website](https://lumalabs.ai/featured). You can also create your own splats on their platform and use them with this library.

The _sceneTimer_ property on the Splat denotes how long the splat will be visible on screen before continuing to the next one in the queue.
```
let statue_splat = new Splat.Splat("https://lumalabs.ai/capture/f45a5f26-3b70-4bfa-9c7a-5d95a1df942f");
statue_splat.sceneTimer = 5;

let deer_splat = new Splat.Splat("https://lumalabs.ai/capture/422972cb-59f7-46e0-87dc-36015cb7286b");
deer_splat.sceneTimer = 5;

let vest_splat = new Splat.Splat("https://lumalabs.ai/capture/067b46c8-d737-42be-9112-a4654a506855");
vest_splat.sceneTimer = 5;
```

***

**Initalize Splat Queue**

The SplatQueue class is one of the ways this library extends the existing functionality of the Luma WebGL library. This class is a queue which holds splat objects to be viewed. This allows us to create a sequence of splats to be viewed, one after another. The SplatQueue constructor takes, as arguments, the three.js scene and camera that was created above. Once the SplatQueue is created, we can then queue up the Splat objects that were created in the previous step.

```
let splatQueue = new SplatQueue.SplatQueue(scene, camera);

splatQueue.AddSplatToQueue(statue_splat);
splatQueue.AddSplatToQueue(deer_splat);
splatQueue.AddSplatToQueue(vest_splat);
```

***

** Render Loop

Now it is time to start the Splat Queue and start our render loop. I opted to use the animation loop 

```
//-----RENDER LOOP--------
splatQueue.StartSplatQueue();
animate();

function animate()
{
    renderer.setAnimationLoop(function () {
        renderer.render(scene, camera);
        splatQueue.Tick();
    })
}
```

# 2. Orbit Camera

# 3. WebXR

# 4. Splat Actions and Shader Hooks
