## Installation
To install, type ```pip install freshgui```

WARNING! Before read any of documentation, make sure that you're using version 0.6.5

## Creating a Window

### Basic blank window

```python
import freshgui as window #importing module itself

window.create() #creating a blank window

window.run() #runs a window
```

It's highly recommended to set **import freshgui** as **window**, or **fgui**. There is no reason for that, but visually it's just better to use.

### Basic _Create()_ Parameters

```python
window.create(name='Example', icon='example.ico', size='600x500', resizable=False)
```

* **name:** Name of the Window, or set to **_None_** for not display.
* **icon:** Requires path to _.ico_, or set to **_None_** for not display.
* **size:** The Size of the Window.
* **resizable:** Allows to change the size of the Window manually. **_True_** = allowed, **_False_** = isn't allowed.

### Window Settings

```python
import freshgui as window #importing module itself

window.settings(theme='Dark', debug=True, language='English') #select the settings for the window/project

window.create() #creating a blank window

window.run() #runs a window
```

**settings()** contains 3 Parameters, _**theme**_, _**debug**_ and _**language**_.
* **theme:** Select preset theme for the whole project. Avaiable: "**Light**" _(default)_, "**Dark**"
* **debug:** Debugging/logs system, useful for errors in code. _**True**_ for Enable, _**False**_ for Disable.
* **language:** Language system, mostly used for Debugging system. Avaiable: "**English**" _(default)_

![image](https://github.com/watakak/FreshGUI/assets/155397402/7fc8d0a2-2412-4ee8-892a-f8f1cb2a1f2d)
