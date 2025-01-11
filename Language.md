# Language

EcLang is a language created to store data in tree-like structures with a simple C-like syntax.

## EcLang General Features

General features of EcLang that can be used regardless of the language are used with keywords that start with a `#`. They generally modify the way that the files are read.  
Like with preprocessor directives in C++, they do not require a semicolon at the end but must end with a new line.

- `#language <language_name>`: The compiler uses this to identify the language. It should be the first line. The language name should be written without quotation marks ("). **Everything after `#language` and before a new line is interpreted as the language's name.**
- `#include "<path/to/file>"`: During compilation, this keyword is replaced with the contents of the file included (the file gets compiled if it's not already compiled)
- `#include-dyn "<path/to/file>"`: The compiled file stores the path to the file to include. When reading the file, the library will recursively read all dynamically included files.
- `#register "<alias>" "<path/to/file>"`: Assigns an alias to a file path so that it can be included or referenced with just the name.
- `#template "[path/to/file|false]"`: See below.
- `#template-dyn "<path/to/file>"`: See below.

### Template

#### Definitions

- **Template File**: The file included with `#template "<path/to/file>"` (compile time) or `#template-dyn "<path/to/file>"` (runtime).
- **Template Node**: The node that is marked with a `#template`. There can be only one per file.

#### Explanation

When loading a file, the library will look for a template. If no template is set, it will simply load the file.  
If a template is found, the Template File will be loaded first, then, the file we wanted to load will get loaded inside the Template File's Template Node. If no Template Node is found inside the Template File, `#template "<path/to/file>"` will act like a normal `#include "<path/to/file>"` (and `#template-dyn "<path/to/file>"` will act like an `#include-dyn "<path/to/file>"`).

#### Example

Template File:
```
#language example-lang

MyHeader exampleHeader {
    text = "This is an example text";
}
MyContainer templateNodeExample {
    /* Now this node is the Template Node */
    #template
}
```

Other File:
```
#language example-lang

/* Load Template: Everthing below this keyword will be inside the Template Node */
#template "my/template.file"

MyText someText {
    text = "amogus";
}
SomeCoolData coolData {
    something = 42;
    position = vec2f(5, 12);
}
```

Result Structure after compilation:
```
#language example-lang

MyHeader exampleHeader {
    text = "This is an example text";
}
MyContainer templateNodeExample {
    MyText someText {
        text = "amogus";
    }
    SomeCoolData coolData {
        something = 42;
        position = vec2f(5, 12);
    }
}
```