### Scene(objects=None)
Generally speaking, Scene is a group of objects.  
Create a new Scene, objects can be a list of Object.  

Examples:
>```python
># Create a new blank Scene
>Scene1 = Scene()
>
># Create a new Scene from a list of objects
>Scene2 = Scene([obj1, obj2, obj3])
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
Please refer to Code for more info
