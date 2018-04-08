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

#### Move(*args), Vector(*args), MoveX(*args), MoveY(*args), VectorX(*args), VectorY(*args), Rotate(*args) Scale(*args), Fade(*args), Color(*args), Parameter(*args), Loop(*args), Trigger(*args), LoopOut(*args)
It can do operation on all Objects inside this Scene.  
Please refer to [StoryboardObject](https://github.com/frankhjwx/OSU-Storyboard-Engine/wiki/StoryboardObject#moveargs) for more info
