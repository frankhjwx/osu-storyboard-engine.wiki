### Object(file_name, object_type='Sprite', layer='Foreground', origin='Centre', x=320, y=240, frame_count=0, frame_delay=0, loop_type='')
Object is a smallest item for a piece of element in storyboard.  
This can create a single Object for storyboards.
* file_name: The file name of the object, relative path in the song folder.
* layer: The layer of the object, it's **'Foreground'** as default.
* origin: The origin of the object, it's **'Centre'** as default.
* x: The original x position of the object, it's **320** as default.
* y: The original y position of the object, it's **240** as default.
* frame_count: The frame count of an Animation object, only triggered when object_type = 'Animation'.
* frame_delay: The frame delay of an Animation object, only triggered when object_type = 'Animation'.
* loop_type: The loop type of an Animation object, only triggered when object_type = 'Animation'.

For more infomation of this part, please refer to [osu!wiki/Storyboard Objects](https://osu.ppy.sh/help/wiki/Storyboard_Scripting/Objects)

Examples:
>```python
># create a sakura object with all default settings
>sakura = Object('SB/sakura.png')
>
># create a white background with origin='CentreLeft' and x=-107
>white = Object('SB/w.png', origin='CentreLeft', x=-107, y=240)
>
># create an Animation with frame_count=24, frame_delay=40, loop_type='LoopForever'
>bird = Object('SB/bird.png', object_type='Animation', frame_count=24, frame_delay=40, loop_type='LoopForever')
>```

### Methods
#### append(something)
It can add some new commands to the Object.
* something can be a single Code or a list of Codes.

Examples:
>```python
># add a Move command M,0,1000,2000,320,240
>sakura.append(Move(1000,2000,320,240))
>
># add 2 codes code1 and code2
>sakura.append([code1, code2])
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

#### MoveX(*args), MoveY(*args), VectorX(*args), VectorY(*args), Rotate(*args) Scale(*args), Fade(*args), Color(*args), Parameter(*args), Loop(*args), Trigger(*args)
It can append a single Code to this Object, please refer to Code for more info.

#### LoopOut()
It is used to jump out of a loop defined by Loop or Trigger Command.

Examples:
>```python
># The following code will generate these commands:
># F,0,25400,30300,1,0
># T,Hitsound,30000,40000
>#  V,0,0,,0,0
># C,0,23345,,255,0,0
>
>Red = [255, 0, 0]
>obj.Fade('00:25:400', '00:30:300', 1, 0)
>obj.Trigger('Hitsound', 30000, 40000)
>obj.Vector(0, 0, 0)
>obj.LoopOut()
>obj.Color('00:23:345', Red)
>```

### remove(key)
This command will remove all commands defined by key ('M', 'F', e.t.c)
* key: Short version of the codes, all supported keys: 'M', 'F', 'S', 'MX', 'MY', 'VX', 'VY', 'V', 'R', 'C', 'P'.  Note that remove operation of Loop and Trigger are not supported here. (May add this feature in the future)

Examples:
>```python
># The following code will generate these commands:
># MX,0,1000,2000,320,330
>obj.Move(1000, 2000, 320, 240, 330, 240)
>obj.MoveX(1000, 2000, 320, 330)
>obj.remove('M')
>```

### remove_by_index(index)
This command will remove a specific code from Object, count from index 1.
* index: The target Code's index
