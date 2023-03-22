# Comments
```
# Im a comment

// Me to

/*
Me too
*/
```

# File management
You can create multiple files inside another. If not specified, @file is the files source location
```js
@file ./my/../file
//[...]

@file ./my/../second/file
//[...]
```

# Shortcuts

```
@define "execute as @a at @s run" "exec_here_run" // Local define (Only this file)
exec_here_run say Hi!

@define.global "execute as @a at @s run" "exec_here_run_global" // Global define (All files)
exec_here_run_global say Hi!
```

# Variables

```js
var a; // Variables are 0 by default, global (No scope) and static
var b = 6;

a = sqrt(b * b + b * b);

b *= 1;

a = a * var2;
```

# Inline Functions

```js
say A
function {
   say B
}
```

# Loops

