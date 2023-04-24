![](https://i.imgur.com/ifODIiK.png) ![](https://i.imgur.com/UO1w1fO.png)
## Description
Water shaders are a common thing in modern game development since most 3D games contain oceans, lakes, rivers etc. Unity and Unreal Engine are two of the most popular game engines that developers use to create games with water elements. In this comparison, we will explore and evaluate the water shader performance of Unity and Unreal Engine. We will take a closer look at their features, capabilities, and limitations, and provide an analysis of how each engine handles water rendering and simulation.

Let's discuss differences between engines. Unity is known for its ease of use and accessibility, Unreal Engine is known for its advanced features and graphics capabilities, making it a preferred choice for AAA game development. In terms of graphics and performance, Unreal Engine has a slight edge over Unity. Unreal Engine uses its own rendering pipeline, which allows it to render more realistic and detailed graphics. However, Unity has made significant improvements in recent years, and both engines are capable of producing high-quality visuals.

Both shaders were made in Unity and Unreal engines Shader Graph tools were provided by them. These tools have lots of differences, although I tried to make both shaders as similar as possible. Both shaders have the same amount of vertices, but different mathematical formulas controlling them. Unreal shader was made using lots of different tutorials on YouTube, they are specified in Source section.

Tests will be made comparing these variables:
* Waves speed
* Waves height
* Waves frequency

### Performing tests
In both engines, Water Shader material got attached to the same plane with 10.000 vertices (19.602 triangles). For Unity Engine, I wrote a script that exports FPS into Excel file every second, and calculates average. For Unreal Engine I just used built-in average FPS counter, since I couldn't manage how to export data correctly due lack of knowledge of the Unreal Engine.

### Justification
I decided to compare Unity and Unreal Engine performace using water shader, because I already have a water shader made by myself a while ago for Personal Portfolio course, so decided to create Unreal shader as similar as possible to improve my Unreal knowledge and make performance test.

**Evaluation proposal**: Implement water shader in Unity and Unreal engines, test it performance and compare FPS.
### Technical specs.
* CPU: Ryzen 5 3600
* GPU: Geforce RTX 3060Ti
* RAM: 16 GB
* SSD: 512 GB

## Comparison
### Water speed comparison
![](https://i.imgur.com/16J7heJ.png)

### Analysis
From the beginning, we can see that FPS in engines are not in the same level, although FPS lock is disabled in both engines. I couldn't figure out why Unreal has way much FPS than Unity, but all lighting effects such as ray-tracing, fog, rays and shadows were disabled. For this test in both engines medium water height was chosen, as well as medium frequency. At the maximum speed we can see that FPS didn't dropped, but waves speed is actually very fast.

### Waves height comparison
![](https://i.imgur.com/aPXybCx.png)

### Analysis
In this test framerate of Unreal Engine is most stable comparing to other other tests, but Unity's framerate dropped from 412 to 260 FPS.

### Waves frequency comparison
![](https://i.imgur.com/AyqSsPo.png)

### Analysis
This test was the hardest for engines to handle compared to FPS count. Unity's FPS significantly dropped from 365 to 112, and Unreal's dropped from 145 to 95. We can see that in each test, Unity shows unstable results with high FPS drops, while Unreal Engine is usually more stable. After conducting the tests, I have a feeling that Unreal Engine would be more stable than Unity in other testing conditions.

## Conclusion
In conclusion, our comparison of water shader performance in Unity and Unreal Engine showed that both engines have completely different and unexpected test results. However, it is important to remember that both engines have completely different architecture and programming languages. When it comes to handling water rendering and simulation, Unity shows better results, but things may change in other comparisons. Unity Engine showed higher FPS counts in all three tests, while Unreal struggled with FPS drops in some tests. However, it is important to note that the results may vary depending on the specific settings and hardware used. Although, mostly FPS dropped when water was unrealistic, for example water is too fast, or waves are too high. Developers should carefully consider their project needs and resources before choosing which engine to use. Overall, both Unity and Unreal Engine provide powerful tools with lots of possibilities for creating realistic water effects in 3D games.
## Source
* https://youtu.be/QAH1Kep3zRM
* https://youtu.be/Vg0L9aCRWPE
* https://youtu.be/MHdDUqJHJxM
* https://youtu.be/ANYw27KHIo8
* https://youtu.be/7G846Gh6v5A
* https://youtu.be/UWGwq-_w08c
* https://youtu.be/SYJxkNQMxdY
