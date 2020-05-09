## Handsfree Acoustic Development Interface

* A general purpose [voice user interface](https://en.wikipedia.org/wiki/Voice_user_interface) for IntelliJ IDEA. Use case for blind and [RSI](https://en.wikipedia.org/wiki/Repetitive_strain_injury) users (and distracting coworkers).

* Using [CMU Sphinx-4](http://cmusphinx.sourceforge.net/) for speech recognition and [MaryTTS](http://mary.dfki.de/) speech synthesis end-to-end voice control in pure Java.

* Pretrained language models have good recognition accuracy for small vocabulary grammars.

* Check out this presentation: [Using Python to Code by Voice](https://youtu.be/8SkdfdXWYaI?t=546)

## Features

Idear is currently a work in progress. These are some of the features we have implemented and are currently working on:

### Activation

- [ ] User presses button or activates voice control by saying something, “Okay __, help me.”
- [ ] “Hello <system user>, welcome to the handsfree audio development interface for IntelliJ IDEA.”
- [ ] “There are a number of commands you can use, for example ‘Open settings’, ‘Find action’, ‘Open file’...”

### Visually Impaired Mode

- [ ] Action reader. When user enables a flag, any selecting menu options or actions read back to user.
- [ ] Status updates. User says, “Run application”. Plugin responds, “building project”, “compiling application”, “running project”.
- [ ] Text selection. Plugin reads back selected region (rapidly).
- [X] User says, "Where am I?". Plugin responds, "You are inside method X, on line Y".

### Interactive Features

- [ ] User says, “open Analyze”. Plugin responds, “Would you like to ‘Inspect Code’, ‘Code Cleanup’...”
- [ ] User says, “open tip of the day”. Plugin responds, “Did you know that... <tip of the day contents>”
- [ ] User says, “activate intentions”. Plugin responds, “Would you like to ‘Invert if condition’, ‘Remove braces’,...”

### IDE Features

- [X] Understand numbers (one, two , three, four, five, six…)
  - [X] Jump to text inside the editor window
  - [X] Goto line numbers
- [ ] Understand free form language
  - [ ] Finding text in the editor
  - [ ] Performing arbitrary actions
- [ ] Menus (open + file, edit, view, navigate, code, analyze, refactor, build, run, tools, version control)
- [X] Navigation keys (“Page Up”, “Page down”, “line up”, “line down”, “go left”, “go right”)
- [X] Fixed actions (“extract method”, “expand selection”, “shrink selection”, “focus project”)

### Code Features

- [ ] Code generation (generate for-loop, getter, setter…)
- [ ] Refactorings
  - [ ] Extract method
  - [ ] Extract parameter
- [ ] Show intention actions
- [ ] Auto-completion
- [ ] Speech typing

## Feature Brainstorming

### Speech Generation

**Usage Examples**

1. User presses button or activates voice control by saying something, "Okay __, help me."

2. "Hello <system user>, welcome to the handsfree audio development interpreter for IntelliJ IDEA."

3. "There are a number of commands you can use, for example ‘Open settings’, ‘Find action’, ‘Open file’..."

**Blind Mode**

1. When user enables a flag, any menu options or action performed gets read back to user.

2. User says, "Run application". Plugin responds, “building project”, “compiling application”, “running project”.

3. User highlights some text. Plugin reads back selected region (rapidly).

**Interactive Mode**

1. User says, "open Analyze". Plugin responds, “Would you like to ‘Inspect Code’, ‘Code Cleanup’...”

2. User says, "open tip of the day". Plugin responds, “Did you know that... <tip of the day contents>”

3. User says, "activate intentions". Plugin responds, “Would you like to ‘Invert if condition’, ‘Remove braces’,...”

### Speech Recognition

**IDE Features**

1. Numbers (one, two , three, four, five, six…)

2. Menus (open + file, edit, view, navigate, code, analyze, refactor, build, run, tools, version control)

3. Navigation keys ("Page Up", “Page down”, “line up”, “line down”, “go left”, “go right”)

4. Actions ("extract method", “expand selection”, “shrink selection”, “focus project”)

**Code Features**

1. Code generation (generate for-loop, getter, setter)

2. Refactorings (extract method, extract parameter)

3. Intention actions (invert if condition, remote braces)

## To-do List

1. Define a grammar & vocabulary

    1. For example: [dialog.gram](https://github.com/breandan/idear/blob/master/src/resources/com.jetbrains.idear/dialog/dialog.gram)

2. Binding speech results to Actions

    2. Current hack: [VoiceControlAction.java](https://github.com/breandan/idear/blob/master/src/com/jetbrains/idear/VoiceControlAction.java#L89)

    3. [How to trigger actions programmatically](https://devnet.jetbrains.com/thread/268927)

3. Speech synthesis API

    4. Convert text (in code, comments, menus) to audio

    5. SplitCamelCaseText -> Split Camel Case Text

    6. Interruptible audio input / output

4. GUI Navigation

    7. Extracting menu text

    8. Selecting menu items

5. Code creation

    9. Java language features

    10. Refactoring actions

    11. Code selection actions

    12. Spelling letter-by-letter

6. Code navigation

    13. File based navigation

    14. Line based navigation

    15. Searching for symbols

## Reference Materials 

* [Sphinx-4 Speech Rec API ](http://cmusphinx.sourceforge.net/wiki/tutorialsphinx4)

* [MaryTTS Speech Synthesis](https://github.com/marytts/marytts)

* [Using Python to Code by Voice](https://youtu.be/8SkdfdXWYaI?t=546)

* [Proof of concept](https://github.com/breandan/idear)