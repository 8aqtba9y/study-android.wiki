## what is rendering process
1. measure
2. layout
3. record
4. draw(* rasterize)

### what is *rasterization process
* 'primitives' ; polygons and textures
* CPU on primitives pass off GPU to rasterization through a OpenGL/ES API

## principles of layout
* Care about 'Jack' ; you've got 16ms(60 frames per second).
* Minimize 'Overdraw' that will cause GPU problem.

## solving rendering problems.
1. on CPU
2. on GPU

#### 1. how to solve CPU problems
* use 'hierarchy viewer tools on ADMonitor' to flat hierarchy.

#### 2. how to solve GPU problems
* use 'ClipRect API on Canvas' to prevent overdraw
* remove 'background layout on Xml' to prevent overdraw

## images
1. Diagram of render-thing.
![](https://raw.githubusercontent.com/8aqtba9y/study-android/master/images-performance/01_01_render_diagram.png)

2. Sample of ClipRect API
![](https://raw.githubusercontent.com/8aqtba9y/study-android/master/images-performance/01_02_customview_using_cliprect.png)

## references
> Android App Performance Optimization | Udacity ; https://www.udacity.com/course/android-performance--ud825

> Android Performance Patterns | Google ; https://www.youtube.com/watch?v=qk5F6Bxqhr4&list=PLWz5rJ2EKKc9CBxr3BVjPTPoDPLdPIFCE