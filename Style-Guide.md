# Spacing

Tabs instead of spaces. Avoid 80+ character lines whenever possible.

# Comments

Use C-style comments (`/* ... */`) instead of C++ (`// ...`) comments.

Examples:

`foo(); /* why we called foo (if necessary) */`

or

```
/* why we called foo (if necessary) */
foo();
```
work equally well. If comments can be inline and the line can still be less than 80 characters long inline comments should be used.

Either of the following are acceptable ways to comment on functions:

```
/* what this function does / is for */
int bar(void) {
    . . .
}

/*
 * Longer function description
 */
int foo(void) {
    . . .
}
```

Note that most functions shouldn't need comments at all. If a function and its arguments
need to be explained it may be likely that naming is an issue.

In the future we may transition to a convention that allows automatic documentation generation.

# Functions

Left-brackets should always be on the same line as the function declaration:

```
int foo(int bar) {
    /* can leave this line blank or omit it */
    int arg1;
    /* leave a line between arguments and function execution */
    if (func(arg1)) return -1; /* okay to do one-line if statements */
    /* can leave this line blank or omit it */
    return 0;
}
```

For functions that have long names or long argument lists, use a newline between one of the arguments:

```
/* Note: in reality an array should be used here */
int bar(unsigned long long foo1, unsigned long long foo2
        unsigned long long foo3) {
    . . .
}
```

More than one empty line in a row should be avoided.