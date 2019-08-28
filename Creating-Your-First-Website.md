Once you have installed lopjs(see [Getting Started](https://github.com/astronomizedev/LopJS/wiki/Getting-Started)), you can create a website!

You will need a JSON file. I am calling mine `tutorial.json`, but you can call your file anything you like.
Your JSON file is required to have two elements in it, `imports`, which is all the scripts you import(e.g css/javascript), and `uiObjects` which contains all the objects on the actual website.

Once you have made those, your file should look like this:
```json
{
    "imports": {
    },

    "uiObjects": {
    }
}
```
Now, we can add some objects, for example, a header.
```json
{
    "imports": {
    },

    "uiObjects": {
        "title": {
            "type": "h1",
            "text": "Hello, World!"
        }
    }
}
```

`type` is the type of element the object is(see [Object Type Names](https://github.com/astronomizedev/LopJS/wiki/Object-Type-Names) for a list of types, and the HTML equivalents), in this case it's `h1`, and `text` is the text of the object, which is `Hello, World!` for me.

Lets say I would like to add a font to the header, I can do that by importing css. I am just using [Google Fonts](fonts.google.com), and I am simply going to import the font by adding an object into `imports`.
```json
{
    "imports": {
        "type": "style",
        "href": "https://fonts.googleapis.com/css?family=Montserrat&display=swap"
    },

    "uiObjects": {
        "title": {
            "type": "h1",
            "text": "Hello, World!"
        }
    }
}
```

Then, I can change the style of the title using the `style` property.
```json
{
    "imports": {
        "type": "style",
        "href": "https://fonts.googleapis.com/css?family=Montserrat&display=swap"
    },

    "uiObjects": {
        "title": {
            "type": "h1",
            "text": "Hello, World!",
            "style": "font-family: 'Montserrat', sans-serif"
        }
    }
}
```

There are many other things you can do with JSON and LopJS, but that's all for this tutorial, if there are items that you would like added, open an issue [here](https://github.com/astronomizedev/LopJS/issues/new)!