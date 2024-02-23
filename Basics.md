## Installation
To install, type ```pip install freshgui```

WARNING! Before read any of documentation, make sure that you're using version 0.6.5

## Creating a Window

### Basic blank window

```python
import freshgui as window #importing module itself

window.create() #creating a blank window

window.run() #runs window
```

It's highly recommended to set **import freshgui** as **window**, or **fgui**. There is no reason for that, but visually it's just better to use.

### Basic _Create()_ Parameters

```python
window.create(name='Example', icon='example.ico', size='600x500', resizable=False)
```

* **name:** Name of the Window.
* **icon:** Requires path to _.ico_, or to doesn't display icon, set to **_None_**.
* **size:** The Size of the Window.
* **resizable:** Allows to change the size of the Window manually. **_True_** = allowed, **_False_** = isn't allowed.