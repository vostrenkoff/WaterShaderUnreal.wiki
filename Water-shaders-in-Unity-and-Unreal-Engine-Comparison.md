![](https://i.imgur.com/ifODIiK.png) ![](https://i.imgur.com/UO1w1fO.png)
## Description
Water shaders are a common thing in modern game development since most 3D games contain oceans, lakes, rivers etc. Unity and Unreal Engine are two of the most popular game engines that developers use to create games with water elements. In this comparison, we will explore and evaluate the water shader performance of Unity and Unreal Engine. We will take a closer look at their features, capabilities, and limitations, and provide an analysis of how each engine handles water rendering and simulation.

Both shaders were made in Unity and Unreal engines Shader Graph tools were provided by them. These tools have lots of differences, although I tried to make both shaders as similar as possible. Both shaders have the same amount of vertices, but different mathematical formulas controlling them.

Tests will be made comparing these variables:
* Waves speed
* Waves height
* Waves frequency

### Performing tests
In both engines, Water Shader material got attached to the same plane with 10.000 vertices (19.602 triangles). For Unity Engine, i wrote a script that exports FPS into Excel file every second, and calculates average. For Unreal Engine I just used built-in average FPS counter.

**Justification**: 
**Evaluation proposal**: Performance comparison of water shader in Unity and Unreal engines.
### Technical specs.
* CPU: Ryzen 5 3600
* GPU: Geforce RTX 3060Ti
* RAM: 16 GB

## Comparison
### Water speed comparison
![](https://i.imgur.com/16J7heJ.png)
From the beginning, we can see that FPS in engines are not in the same level, although FPS lock is disabled in both engines. I couldn't figure out why Unreal has way much FPS than Unity, but all lighting effects such as ray-tracing, fog, rays and shadows were disabled. For this test in both engines medium water height was chosen, as well as medium frequency. At the maximum speed we can see that FPS didn't dropped, but waves speed is actually very fast.

### Waves height comparison
![](https://i.imgur.com/aPXybCx.png)

In this test framerate of Unreal Engine is most stable comparing to other other tests, but Unity's framerate dropped from 412 to 260 FPS.

### Waves frequency comparison
![](https://i.imgur.com/AyqSsPo.png)

This test was the hardest for engines to handle comparing to FPS count, Unity fps significantly dropped from 365 to 112 FPS, and Unreal from 145 to 95 FPS.

## Conclusion

## Source
* https://youtu.be/QAH1Kep3zRM
* https://youtu.be/Vg0L9aCRWPE
* https://youtu.be/MHdDUqJHJxM
* https://youtu.be/ANYw27KHIo8
* https://youtu.be/7G846Gh6v5A
* https://youtu.be/UWGwq-_w08c
* https://youtu.be/SYJxkNQMxdY


