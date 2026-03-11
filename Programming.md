[Folders](https://github.com/EarthOtherwise/tentativeGame/wiki/Folders)

[Information Pages](https://github.com/EarthOtherwise/tentativeGame/wiki/Information-Pages)

[Menus](https://github.com/EarthOtherwise/tentativeGame/wiki/Menus)

[Entity AI](https://github.com/EarthOtherwise/tentativeGame/wiki/Programming:-Gambits,-OR--letting-the-player-program-the-ally-enemy-AI)

[Turn Based Tactics](https://github.com/EarthOtherwise/tentativeGame/wiki/Programming:-Turn-Based-Tactics)

[Using Statistics to Answer Questions You Have About What You Should Do](https://github.com/EarthOtherwise/tentativeGame/wiki/Programming:-Statistical-tests)

PROGRAMMING IDEAS

use: push_error("Error message '%s' here." % [stringHere]) [push_warning also exists]
- use that to print error messages for me yo read, as it gives more info than a basic print

project settings->advanced settings active->search always->display->window->always on top (this keeps the game window always on top so that if you click something in the editor to inspect it, the window doesn't disappear

Editor->editor settings->search 'remote'->debugger->auto switch to remote scene tree
the remote scene tree has a list of everything in your game. if you pick something up but it doesn't work, you can do things like look at the character and check to see if they registered picking it up rather than putting print statements everywhere. you can also edit variables in real time to test what's the problem

project->open user data folder
this is where things like save files are placed


### a trick to have good names for enums in C++

In C++, No semicolons!
crate names.h


> REGISTER_ENUM(nameOfEnum1)

> REGISTER_ENUM(nameOfEnum2)

etc.

> #define REGISTER_ENUM(x) x,

> typedef enum

> {

>           #include "names.h"

>           nameOfEnumNull

> } enumName;

> #undef REGISTER_ENUM

> #define REGISTER_ENUM(x) #x,

> static const char* MsgNameText[] = 

> {

>      #include "names.h"

>      "Invalid"

> };

> #undef REGISTER_ENUM


this is essentially a macro that creates an enumeration and a list of strings to go along with it so that you can have good names for enums for debugging.


data should be stored as key value pairs. That way if you're looking for a piece of data you can just look for the key (such as the word "playerLocation" instead of having to memorize exactly wehre it is in an array

the values can be anything (bool, float, objects, integers). All the data types that you want to put in the library have to inherit from the parent data class.

> class AIDataElementBase

> {

> public:

>      virtual const AIString& GetDataType() cosnt = 0;//checks to see if the data type is the expected data type

> 

>      virtual bool GetAsBool() const = 0;//sometimes you don't care what piece of data is there, you just want to know if something exists in this space

> };

Inheriting from the base class is a template class which allows you to store different data types because it's a template.

> template<class T>

> class AIDataElementTemplate : public AIDataElementBase

> {

> public:

>      virtual const T& GetDataValue() const = 0;

> 

>      virtual bool CanSet() const             { return false; }

>      virtual void SetDataValue (const T& val)

>      {

>             AI_ASSERT_MSG(false, "This type of data value cannot be set.");

>      }

> };

inheriting from the template is the simple data element for AI's. This is for data types like int, float, etc. that can translate directly into booleans for checking if they exist

> template<class T>

> class AIDataElementSimple : public AIDataElementTemplate<T>

> {

> public:

>      virtual const T& GetDataValue() const { return m_Val; }

> 

>      virtual bool CanSet() const { return true; }

>       virtual void SetDataValue(const T& val) { m_Val = val; }

> 

>      virtual bool GetAsBool() const { return (bool)m_Val; }

> 

> protected:

>  T m_Val;

> };

Then you can inherit from this and turn it into something that contains an integer

> class AIDataElement_Int : public AIDataElementSimple<int>

> {

> public:

>      virtual const AIString& GetDataType() const

>      {

>           static const AIString typeName("int");

>           return typeName;

>      }

> };

you can inherit from the data element template and use it to create something like AIDataElement_TargetBase for a pointer to an object. You could then inherit from that into AIDataElement_TargetOwned and Unowned. These data elements would appear on blackboards for a single entity so they can keep track of things they own and things they don't own but are important

Got these next ones from [Godot - bad habits you should break](https://www.youtube.com/watch?v=eOwmNC1bvAs)

Don't use GetParent or look for something in the scene path because they could be moved whenever. Instead, make the thing they're looking for an exposed variable that you can fill manually rather than looking for automatically and failing if it's not there.

Don't have a function which will be run many times go out and get access to something else. Because then it has to find the thing each time many times. Instead, find it once, store a pointer, and then just use that pointer over and over.

Get stuff working, don't bother optomizing until you know for sure something is actually going to be in the game. Just leave notes for yourself about what you want the program to do and how it's umoptomized right now. Try using some [statistical analysis](https://github.com/EarthOtherwise/tentativeGame/wiki/Programming:-Statistical-tests) to figure out if optomizing is even worth it.

Have a series of changes that you want to make to any tutorial. That way you better understand tutorials.

Game programming patterns are strong and useful, read about them, learn them, use them, find a good book [Here](https://gameprogrammingpatterns.com/contents.html)

In Godot, use UID (Unique IDentifier) instead of the path to a scene. This means that no matter where you put the scene and no matter how you rename it, Godot will always look for it and find it.

# using UID's instead of file paths

Go to Project->Project Settings-> Global tab

Create a singleton (maybe called constants, or paths)

inside here, create:

> const SCENE_PATHS: Dictionary = 

> {

>      "name I want to use for this path|: "The UID for the scene",

> }

as many of those as I need