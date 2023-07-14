# I like it Picasso 👩‍🎨🎨

## Intro
During a Weekly Nerd by Servin Nissen from Level30Wizards, I was interested in the topic HTML canvas and WebGL. Because of this i decided to research more about this topic. 
In this article, we will explore what canvas and WebGL are and how they can be implemented in your code to create interactive graphics.

## Canvas
The canvas is an HTML element that serves as a blank drawing area where you can generate interactive images and animations using JavaScript. It provides a platform that serves to different type of applications, from simple drawings to complex games and data visualizations.

## WebGL
WebGL, an API designed only for rendering 2D and 3D graphics in web browsers, can be used on the canvas to unlock its true potential. WebGL uses the graphics card of a computer to enable the creation of visually stunning and computationally intensive effects.

## Implementing WebGL with Canvas
To incorporate WebGL into your canvas, you need to acquire a WebGL context. 

Here's an overview how to implement it in your code:

```HTML
<canvas id="myCanvas"></canvas>
```

```JavaScript
const canvas = document.getElementById('myCanvas');
const gl = canvas.getContext('webgl');

if (!gl) {
  // Display an error message if WebGL is not supported
  alert('WebGL is not supported in this browser');
}

// Your WebGL code goes here
```

Once you have the WebGL context, you can use WebGL shaders to create visual effects. Shaders are small programs that run on the GPU and let you control how geometry and pixels are rendered. They enable you to customize colors, textures, lighting, and other visual elements. Just remember that shaders involve some math, so using a library can make this A LOT easier for you.

## Possibilities
With JavaScript and WebGL shaders, you have the power to create interactive visualizations that captivate your audience and provide immersive experiences.

## Conclusion
The canvas and WebGL offer a platform for creating dynamic and interactive graphics on the web. By combining the canvas and WebGL, you can create 3D and 2D graphics. Using JavaScript and WebGL shaders, you can easily create interactive visualizations.

## Sources
- https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/Tutorial/Getting_started_with_WebGL
- https://docs.unity3d.com/Manual/webgl-canvas-size.html
- https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API
