## Declarations
Declarations are the main components of your script that everything else is grouped under.

### Functions
A block of code that runs when called. Can be configured using parameters.

Examples:
```
def sum(a, b) {
    return a + b;
}
```
`sum` is the name of the function and `a, b` are the parameters.

### Callbacks
A function that is invoked by the game when a certain event happens. An event type and arguments are used to configure when the callback runs.

Examples:
```
callback[Event.Turn](1, 1, 1) {
    ev::DoSomething();
}

callback[0xE]("some_arg", 0) {
    ev::DoSomethingElse();
}
```

In this case `Event.Turn` and `0xE` are event types. `1, 1, 1` and `"some_arg", 0` are arguments.

### Enums
Associates a set of integer values with a namespace.

Examples:
```
enum CannonType {
    Launcher = 25,
    Ballista = 26,
    FireOrb = 27,
}

enum SpawnEffect {
    WalkIn = 0,
    AppearWithNoEffect = 4,
    FocusCamera = 8,
    StoreDisposUnit = 256,
    ReplaceWithStoredDisposUnits = 512,
    Teleport = 1024,
    SpawnWithTurnDone = 8192,
}
```

### Constants
A constant value that can be used anywhere in the script.

Examples:
```
const GUNTER = "PID_ギュンター";
const FOUR = 2 + 2;
const SOME_BITFLAGS = 0b1 | 0b1000;
```

### Global Variables
Declares a variable that is shared across all functions in the current script. Goes out of scope when the script is disposed.

You may only declare a variable or array - the variable must be initialized inside a function or callback.

Examples:
```
let g_v0;
let g_v1[3];
```

### Includes
Includes the contents of another script. The compiler searches for scripts in the current script's directory and the compiler executable's directory. Include path components are either a file/directory name or `..` for the parent directory. Path components are separated by `:`.

```
include std:fe14:prelude; // Should resolve to the std/fe14/prelude.exl from the compiler executable's directory.
include ..:myscript.exl; // Includes myscript.exl from a parent directory.
```

## Variables, Assignments, and Increments
A variable is a name that represents some part of memory. You can define new variables in a function using an assignment:
```
myVariable = 10;
```

You can change a variable's value in several ways:
```
myVariable = 10;
myVariable = 11; // Just assign something different to the variable.
myVariable += 2; // Shorthand for myVariable = myVariable + 2;
myVariable++; // Increment the value of myVariable by 1
```

## Arrays
Exalt has limited support for arrays. You can either declare an empty array:
```
let myArray[3]; // Array has 3 elements
```

Or initialize an array with some values:
```
myFlags = ["FLAG1", "FLAG2", "FLAG3];
```

Accessing arrays works exactly the way you would expect:
```
myFlags = ["FLAG1", "FLAG2", "FLAG3];
myFlags[1] = "FLAG4"; // Array looks like ["FLAG1", "FLAG4", "FLAG3] now
myFlags[0] // "FLAG1"
```
## Pointers
These work like C with the caveat that dereferencing a variable twice in an expression (ex. **my_var) is not supported yet.

Example:
```
myArray = [100, 50, 0];
myPtr = &myArray; // Address of myArray
anotherPtr = *myPtr; // anotherPtr = 100
*myPtr = 5; // myArray looks like [5, 50, 0]
```

## If Statements
These work like most languages.
```
if (ev::SomeCondition()) {
    // code for when ev::SomeCondition() is true
} else {
    // code for when ev::SomeCondition is false
}
```

## Match Statements
These work like switch/case in C with no fallthrough.
```
match (ev::GetSomeNumber()) {
    0 -> {
        // code for when ev::GetSomeNumber() == 0
    }
    2, 4, 6, 8, 10 -> {
        // code for when ev::GetSomeNumber() == 2, 4, 6, 8, or 10
    }
    else -> {
        // code for when ev::GetSomeNumber() did not equal any of the other cases
    }
}
```
You can use `break` inside a match to exit early.

## Loops
Exalt supports typical for and while loops. Only difference is that Exalt for loops cannot contain blank statements / expressions like `for (;;)`.

```
while (ev::SomeCondition()) {
    // code to run while some condition is true
}

for (i = 0; i < 10; i++) {
    // code to run while i is less than 10
}
```

## Gotos and Labels
Goto jumps to a label defined somewhere else in the function. You should use loops or if/else instead unless there's a really good reason to use goto.
```
// This is basically a while loop.
index = 0;
limit = 20;
label CHECK;
if (index < limit) {
    index++;
    goto CHECK;
}
```