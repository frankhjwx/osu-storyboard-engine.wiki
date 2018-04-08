### Scene(objects=None)
Generally speaking, Scene is a group of objects.  
It can create a new Scene object.
* objects: it's None by default, but you can also set it as a list of objects to generate a Scene from them.

Examples:
>```python
># Create a new blank Scene
>Scene1 = Scene()
>
># Create a new Scene from a list of objects
>Scene2 = Scene([obj1, obj2, obj3])
>
># Scene3 = Scene(obj) ×  because type of obj is Object instead of list
>```

### Methods
#### append(something)
It can add some new objects to the Scene.  
* something: type can be Object, list of Object or Scene.  

Examples:
>```python
># add a new Object
>Scene1.append(obj)
>
># add a new list of Object
>Scene1.append([obj1, obj2, obj3])
>
># add another scene to this scene
>Scene1.append(Scene2)
>```

#### Move(*args)
Generate a **M** command for Object, we support 4 definitions for Move, which are
* Move(easing, start_t, end_t, start_x, start_y, end_x, end_y)
* Move(start_t, end_t, start_x, start_y, end_x, end_y) , this one takes 0 as default easing
* Move(start_t, end_t, start_x, start_y)
* Move(start_t, start_x, start_y)
Check Examples for more.

Examples:
>```python
># generate M,1,1000,2000,100,100,200,200
> obj.Move(1, 1000, 2000, 100, 100, 200, 200)
>
># generate M,0,1000,2000,100,100,200,200
> obj.Move(1000, 2000, 100, 100, 200, 200)
>
># generate M,0,1000,2000,100,100
> obj.Move(1000, 2000, 100, 100)
>
># generate M,0,1000,,100,100
> obj.Move(1000, 100, 100)
>```

#### Vector(*args)
Generate a **V** command for Object, we support 4 definitions for Vector, which are
* Vector(easing, start_t, end_t, start_x, start_y, end_x, end_y)
* Vector(start_t, end_t, start_x, start_y, end_x, end_y) , this one takes 0 as default easing
* Vector(start_t, end_t, start_x, start_y)
* Vector(start_t, start_x, start_y)
Check Examples for more.

Examples:
>```python
># generate V,1,1000,2000,0,0,1.5,2
> obj.Vector(1, 1000, 2000, 0, 0, 1.5, 2)
>
># generate V,0,1000,2000,0,0,1.5,2
> obj.Vector(1000, 2000, 0, 0, 1.5, 2)
>
># generate V,0,1000,2000,854,480
> obj.Vector(1000, 2000, 854, 480)
>
># generate V,0,1000,,854,480
> obj.Vector(1000, 854, 480)
>```

MoveX(*args), MoveY(*args), VectorX(*args), VectorY(*args), Rotate(*args) Scale(*args), Fade(*args), Color(*args), Parameter(*args), Loop(*args), Trigger(*args), LoopOut(*args)
It can do operation on all Objects inside this Scene.
Please refer to Code for more info
