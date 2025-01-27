# Language

EcLang is a language created to store data in tree-like structures with a simple C-like syntax.

## What is it for?

EcLang allows you to easily create structures of nodes and compile them for faster loading and smaller file sizes.  
It also has some extra features that allow you to create these structures, so we could say that it's basically a
**JSON clone with "#include"**.

## How do you use it?

EcLang is a very simple language that follows very simple rules:

### Classes

To define a Node it has to belong to a Class. You are allowed to make it up but that means that the compiled binary version of the file you write will have to include both the name of the class and the name of the object; we'll talk about this later.
All instructions end with a semicolon so to create a node you'd do this:
```
MyClass myNode;
```
This is not very useful since we can't add children nodes or set attributes. To do this we have scopes:
```
MyClass myNode {
    // things go here
}
```
Both ways of defining nodes work. The first one is perfect for when we want an empty node with default parameters.  
An example of what is allowed would be this:
```
MyClass myNode;

MyClass anotherNode {

}

MyInventedClass something {

}

MyClass parentNode {
    MyClass childNode;
}
```
while this would not be allowed:
```
// Names with spaces are not allowed
MyClass my object {

}

MyClass myObject {
    /* You can only place semicolons when creating a class without entering it or when setting attributes */
}; // <-- this is wrong

MyClass myObject // <-- We forgot the semicolon here
```

### Attributes

Simply creating a structure of nodes is usually not enough, if we use this to describe a 2D scene, for example, we may want to specify things like the textures that each sprite has or its starting position and rotation. To do this we have attributes that we can use like this:
```
Sprite ball {
    texture = "sprites/ball.png";
    position = vec2(12, 6);
    rotation = 60;
}
```
Like in most programming languages, you simply set the values with `attribute = value;`
What attributes we can use depend on the Class, we'll get to that in just a second.

### Language

This is probably the most important feature of EcLang. Making the language compilable would require us to save a lot of strings in order to be able to identify classes and attributes. Instead of doing that we allow you to create and use **your own language**.

There are two ways to do this: one is from C++ code and the other is from an EcLang file.

#### With an EcLang file

To define a language we need to load a language that is included by default with this library: `eclang-descriptor`. We can do this by putting this as the first line of our file:
```
#language eclang-descriptor
```
Note that we didn't add quotation marks around the language's name. This is because this first line is not read by the Lexer/Parser since we need to identify the language of the file as soon as possible, which means that we cannot, for example, add a comment in this line.

This language only has 3 Classes defined:
- **Language**: The name of this object will be the name of our language. This means that we can define multiple languages in one file
    - `sourceExtension`: This attribute is a string containing the extension of source files. In eclang-descriptor this is set to `eld`.
    - `binaryExtension`: Another string, this time for the extension of binary files. In eclang-descriptor this is `eldc`, with the `c` meaning "compiled"
    - `identifierBytes`: A string of comma separated numbers. These numbers must be between 0-255 and can be represented with a char ('X'), a decimal value (10) or a hexadecimal value (0x1A). In eclang-descriptor this is `"'E', 'C', 'L', 'D', 0x31"`.
- **Class**: The name of this object will be the name of the class. This object does not have attributes.
- **Attribute**:
    - `type`: Surprisingly, this is another string. We'll take a look at possible data types later.

With this information, we could create our own language by adding classes and attributes as we like. For example, we could implement `eclang-descriptor` like this in our own file:
```
#language eclang-descriptor

Language eclang-descriptor-2 {
    sourceExtension = "eld2";
    binaryExtension = "eldc2";
    identifierBytes = "'E', 'C', 'L', 'D', 0x32";

    // This is completely legal!
    Class Language {
        Attribute sourceExtension {
            type = "string";
        }
        Attribute binaryExtension {
            type = "string";
        }
        Attribute identifierBytes {
            type = "string";
        }
    }
    // This is also 100% legal to do
    Class Class;

    Class Attribute {
        Attribute type {
            type = "string";
        }
    }
}
```

#### From C++ code

We can do this with list initializers and normally. Normally you'd need to set up Attribute objects, Class objects and then the Language but thankfully there's another way. Let's take a look at how `eclang-descriptor` is **actually** implemented (adapted a bit):
```cpp
Language eclangDescriptor = {
    "eclang-descriptor", "eld", "eldc", {'E', 'C', 'L', 'D', 0x31}, {
        // CLASSES
        {"Language", {
            // ATTRIBUTES
            {"sourceExtension", type::STRING},
            {"binaryExtension", type::STRING},
            {"identifierBytes", type::STRING}
        }},
        {"Class"}, // Class doesn't have attributes, it has a collection of Attributes (the class)
        {"Attribute", {
            {"type", type::STRING}
        }}
    }
};
```
That is a Language being made with the _name_, the _source extension_, the _binary extension_, _identifier bytes_ and a list of Classes.  
These Classes are being constructed with a _name_ and a list of Attributes.  
Those Attributes are being constructed with a _name_ and a _type_.

### Data Types

Data Types in EcLang are:
- `INT8` (`int8`): A signed 8-bit integer
- `INT16` (`int16`): A signed 16-bit integer
- `INT32` (`int32`): A signed 32-bit integer
- `INT64` (`int64`): A signed 64-bit integer
- `UINT8` (`uint8`): An unsigned 8-bit integer
- `UINT16` (`uint16`): An unsigned 16-bit integer
- `UINT32` (`uint32`): An unsigned 32-bit integer
- `UINT64` (`uint64`): An unsigned 64-bit integer
- `FLOAT` (`float`): A 32-bit decimal number
- `DOUBLE` (`double`): A 64-bit decimal number (double precision)
- `VEC[234][ILFD]` (`vec[234][ilfd]`): A vector of 2, 3 or 4 numbers of types `int32`, `int64`, `float` or `double`. Examples: `vec3f`, `vec4i`, `vec2l`
- `STRING` (`string`): A string.
- `STR_MD` (`string-md`): A Markdown String. There are not many uses for this one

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