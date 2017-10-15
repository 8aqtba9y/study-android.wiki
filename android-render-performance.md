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