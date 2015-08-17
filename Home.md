# Airtable JavaScript Style Guide

## Whitespace

- 4 space indentation.
- Spaces, not literal tabs.
- No trailing whitespace.
- Every file should end with a newline.

## Comments

```javascript
// Use this style for inline comments. Notice the space character after "//".
// This style works fine for multi-line comments.

    /**
     * Use this alternate style for documenting methods and classes. This comment
     * style should only appear directly above method/class definitions.
     */
```

## camelCase

- Use camelCase for all identifiers, e.g. function and variable names.
- All git branch names should also be camelCase.

## Braces

Use this style:

    function() {
        if (a < 0) {
          console.log("a is negative");
          handleNegativeA();
        } else if (a > 0) {
          console.log("a is positive");
          handlePositiveA();
        } else {
          console.log("a is zero or NaN");
          handleOtherA();
        }
    }

Braces are _never_ optional, even around single-statement blocks.

An alternate, condensed style is allowed when calling the callback with an error:

    if (err) { done(err); return; }
    // or
    if (err) { next(err); return; }

If the code deviates even slightly from the above, then condensing the code into a single line is not allowed.

    // Good:
    if (!alreadyDone) {
        doSomething();
    }

    // Bad:
    if (!alreadyDone)
        doSomething();

## Variable Declaration

We're less strict than other style guides when it comes to declaring variables: for example, its' not important that variables be declared at the top of the function. However, it's important to keep a couple rules in mind:

A variable should only be declared once per function.

    // Good:
    var count;
    if (user) {
        count = user.count;
    } else {
        count = 0;
    }

    // Bad:
    if (user) {
        var count = user.count;
    } else {
        var count = 0;
    }