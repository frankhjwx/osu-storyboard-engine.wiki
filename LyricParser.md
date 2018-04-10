## Letter(character, index, start_t, end_t)
**Warning! It's not suggested to use Letter independently, use Sentence instead for creating Letters.**
* character: The char of the Letter, only 1 char (unicode) is supported.
* index: The index of the Letter, it's used for character render.
* start_t: The start time of the Letter.
* end_t: The end time of the Letter. 
### Members
* character: The char of the Letter.
* id: The index of the Letter.
* start_t: The start time of the Letter.
* end_t: The end time of the Letter. 
* width: The width of the Letter in rendered png file.
* filename: The filename (with path) of the Letter.

## Sentence(content, start_t, end_t, character_renderer)
* content: The content of a Sentence, it will also create a set of letters for the Sentence.
* start_t: The start time of a Sentence.
* end_t: The end time of a Sentence.
* character_renderer: The CharacterRenderer it is bounded to.

Examples:
>```python
> # new_sentence will contain a content of 'Hello World!', and we still support different formats for timing here.
> new_sentence = Sentence('Hello World!', 10000, '01:05:023', CR)
>```

### Members
* letters: A list of Letters, use 'for letter in Sentence.letters' loop to visit all letters inside a Sentence.
* content: The content of a Sentence, in string format.
* start_t: The start time of a Sentence.
* end_t: The end time of a Sentence.

### Methods
#### set_time(start_t, end_t)
It can change the start time and the end time for a single Sentence.
* start_t: The start time of a Sentence.
* end_t: The end time of a Sentence.

#### append(letter)
It will append a letter to Sentence.letters
* letter: a single Letter object.

## CharacterRenderer(font_path, font_size, file_path)
This is a class for character render managing, it contains all text for render, and the font info. Call CharacterRender in Sentence or LyricParser to add characters.
* font_path: The path of the font you want to use, if it's a System Font, usually it's in C:/Windows/Fonts.
* font_size: The size of the font, default value is **60**.
* file_path: The path for SB elements, it would be a relative path like 'SB/lyrics/'. **Make sure you have a '/' char at the end of the path.**

Examples:
>```python
>
> CR = CharacterRenderer(font_path='Fonts/LEVIBRUSH.TTF', font_size=60, file_path='SB/letters/')
> blahblah = Sentence('Good day', 0, 1, CR)
>
>```

### Methods
#### render()
Render the letters inside the Renderer to file_path.

Examples:
>```python
> CR.render()
>```

## LyricParser(character_renderer)
* character_renderer: The CharacterRenderer it is bounded to.

Create a LyricParser first, and then add ass files for parse. 

**Our parser can only parse .ass files with no effect commands or with only {/k} commands, which is karaoke commands.** Refer to [Karaoke Effect here](http://docs.aegisub.org/3.2/ASS_Tags/). 

Also if you want to learn how to create .ass subtitles, install [Aegisub](http://www.aegisub.org/) and find some tutorials on Youtube. It's not hard to learn!

### Members
* sentences: It contains a list of Sentence generated from .ass subtitle files.

### Methods
#### ass_reader(file_name)
This is a function for parsing ASS subs, and it will return all parsed sentences to LyricParser.sentences. Our class is able to read several ass subs, however we still suggest you parse only one subtitle file to control easily.
* file_name: The path of the ass file.

Examples:
>```python
> # CR is a CharacterRenderer defined before
> LP = LyricParser(CR)
> LP.ass_reader('Subtitles\hana ni natta.ass')
>```

#### get_sentences()
Get the sentences the parser parsed.

Examples:
>```python
> Sentences = LP.get_sentences()
>```

