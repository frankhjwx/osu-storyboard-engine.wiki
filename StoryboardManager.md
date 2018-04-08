### StoryboardManager(map_folder_path, storyboard_filename, create_backup=False, restore_backup=False)
* map_folder_path: defines the folder of the Beatmap
* storyboard_filename: defines the filename of the Storyboard
* create_backup: If you want to make a backup of old files, set it to True. **Note that if there are old backups, it won't produce new backups.**
* restore_backup: If you want to restore the backups, use this command, and keep in mind that when restore_backup=True, no storyboard will be generated!!  

Examples:
>```python
># to create a storyboard without creating any backups
>StoryboardManager = StoryboardManager('F:/osu/A nice song', 'A nice storyboard.osb')
>
># create a storyboard with backup
>StoryboardManager = StoryboardManager('F:/osu/A nice song', 'A nice storyboard.osb', create_backup=True)
>
># restore old files
>StoryboardManager = StoryboardManager('F:/osu/A nice song', 'A nice storyboard.osb', restore_backup=True)
>```

### Methods
#### set_bg(image_filepath)
Set an image or several images as the Beatmap's background images, when bgs set, they will be set hidden inside osb file.
* image_filepath: one image path or a list of several image pathes.

Examples:
>```python
># This will generate a command like Sprite,Background,TopLeft,"bg.jpg",0,0 in storyboard
>StoryboardManager.set_bg('bg.jpg')
>
># This command can generate several commands (Useful when a set uses more than one background image)
>StoryboardManager.set_bg(['bg1.jpg', 'bg2.jpg', 'bg3.jpg'])
>```

#### get_diff_names()
This will return a list of diff names of the Beatmap.

Examples:
>```python
># This will return a list like ["Ascendance's Overdose", 'Cup', "Himiko's Rain", 'Oriental', 'Platter', "Plus's Overdose", 'Rain', "Razor's Overdose", 'Salad', "Sinnoh's Overdose"]
>diffnames = StoryboardManager.get_diff_names()
>```

#### append_scene(scene, file_header=None, cmd_window=False)
This command is used to add a scene to StoryboardManager.
* scene: Scene Class object
* file_header: None means this scene is not diff specific, otherwise file_header should be a diff_name from StoryboardManager.get_diff_names()
* cmd_window: if this is set True, the commands inside this scene will be print to cmd window. It's a useful setting when you're debugging a storyboard.

Examples:
>```python
># This will generate a scene to .osb file
>StoryboardManager.append_scene(background_scene)
>
># This will generate a scene to cmd for debug, and it won't generate commands to .osb file
>StoryboardManager.append_scene(background_scene, cmd_window=True)
>
># This will generate a scene to 'Himiko's Rain' diff
>StoryboardManager.append_scene(background_scene, 'Himiko \'s Rain')
>```

#### generate_storyboard(diff_specific=False)
This will generate a full storyboard from StoryboardManager.
* diff_specific: If it's set False, only commands in osb file will be generated, otherwise it will deal with commands in single difficulties.

Examples:
>```python
># This will generate storyboard to only .osb file
>StoryboardManager.generate_storyboard()
>
># This will generate storyboard with diff-specific things.
>StoryboardManager.generate_storyboard(diff_specific=True)
>```

#### delete_backups():
This command will delete all backups inside the Beatmap. To be more specific, it will delete all .bak files inside the Beatmap.

Examples:
>```python
>StoryboardManager.delete_backups()
>```