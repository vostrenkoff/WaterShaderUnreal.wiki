![](https://i.imgur.com/ifODIiK.png) ![](https://i.imgur.com/UO1w1fO.png)
## Description
Water shaders are a common thing in modern game development since most 3D games contain oceans, lakes, rivers etc. Unity and Unreal Engine are two of the most popular game engines that developers use to create games with water elements. In this comparison, we will explore and evaluate the water shader performance of Unity and Unreal Engine. We will take a closer look at their features, capabilities, and limitations, and provide an analysis of how each engine handles water rendering and simulation.

Both shaders were made in Unity and Unreal engines Shader Graph tools were provided by them. These tools have lots of differences, although I tried to make both shaders as similar as possible. Both shaders have the same amount of vertices, but different mathematical formulas controlling them.

Tests will be made comparing these variables:
* WavesHeight
* Waves frequency
* Waves speed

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
![alo](https://i.imgur.com/16J7heJ.png)
### Waves height comparison
![](https://i.imgur.com/aPXybCx.png)
### Waves frequency comparison
![](https://i.imgur.com/AyqSsPo.png)

## Conclusion

## Source
* https://youtu.be/QAH1Kep3zRM
* https://youtu.be/Vg0L9aCRWPE
* https://youtu.be/MHdDUqJHJxM
* https://youtu.be/ANYw27KHIo8
* https://youtu.be/7G846Gh6v5A
* https://youtu.be/UWGwq-_w08c
* https://youtu.be/SYJxkNQMxdY


