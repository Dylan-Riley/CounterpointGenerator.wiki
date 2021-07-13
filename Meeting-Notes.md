Tuesday, 5/JULY:

Rules are written by us, the program does not need to interpret rules as a base.
All the base program does is take a simplified input representing a cantus firmus and generates counterpoints following the coded rules.

It should be easy to add and remove rules. Should not need to change architecture every time you want to update the rules.
This week:
    Write a design doc
    Extract the rules from the text -- chapter 1

-----
Friday, 8/JULY:

we talked about our progress, made suggestions to the design doc draft and decided to use .net as our framework; what's next: collaborate to design API, have some crash courses on design pattern, .net, c#

-----
Tuesday, 12/JULY:

Generated outputs stored in their own separate object from the generator itself so expansion will be easier later

The thing that handles not selections should be a part of the generator, but a separate object

Consider simplifying a look ahead to just abandon dead end traversals instead

The generator should be statless, the generator is just "you give me an input, I give you an output"

Have an abstract rules class, extend it with the specifics for the given rule. Have a class called "rule factory" that has settings to load specific rule groups, then it's as simple as adding names to the groups to change the ruleset.

Input translator is the first layer that the user is interacting with. Suppose this is a command line program, the user inputs a .midi file and the inputTranslator will read that into what it needs to be. Or I could type numbers (or asks for what kind of input) in the command line and it translates *that* into the default notation. It would be good to be flexible and to include many formats. .midi probably already has existing translating code out there to handle it.

Dylan will write code for rules, Haoran will write the generator

![Diagramming generator pseudocode](https://imgur.com/a/3J86mX6.jpg)

