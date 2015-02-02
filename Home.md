# Welcome to the wiki-generator wiki!

```php
<?php
    echo "asdf";
```

```sh
    echo "asdf";
```

```bash
    echo "asdf";
```

```sh
    1s_^#!\(/usr\(/local\)\?\)\?/bin/\(env\s\+\)\?\([a-z]\+\).*$_\4_p
```

```sed
    1s_^#!\(/usr\(/local\)\?\)\?/bin/\(env\s\+\)\?\([a-z]\+\).*$_\4_p
```

    #!/bin/sed -nf


### Remove all the clutter from the shebang line

This sed one-liner matches the shebang line and extracts the interprer name.

    1s_^#!\(/usr\(/local\)\?\)\?/bin/\(env\s\+\)\?\([a-z]\+\).*$_\4_p

Let's break it down a bit:

- `1` - On the first line only
- `s` - Substitute
- `_` - Use `_` as delimiter instead of `/`

Matching the line:

- `^` - match beginning of the line
- `#!` - match shebang sequence
- `\(/usr\(/local\)\?\)\?` - match `/usr` or `/usr/local` or nothing
- `/bin/` - match `/bin/` this is always there
- `\(env\s\+\)\?` - match `/env ` or nothing
(and one or more trailing spaces)
- `\([a-z]\+\)` record the interpreter
- `.*$` match the rest of the line (.*) up to the end of the line (`$`)

Up to this point, we have matched the whole line, now cones the substitution:

- `_\4_` replace by the 4th recorded sequence (interpreter)
- `p` - print (only if it matches)

```sh
#!/usr/bin/awk -f

BEGIN {
  # set the default stream position
  streamPosition = "BEGIN";
}

/^$/ {
    # empty lines reset blocks
    streamPosition = "UNKNOWN";
    print;
    next;
}

/^\s+$/ { # TODO
    print;
    next;
}

# shebang line
/^#!/ && ( streamPosition == "BEGIN" ) {
    streamPosition = "UNKNOWN"
    print "\n    " $0 "\n"
    next
}

# Start the COMMENT block
/^\s*#/ &&  ( streamPosition == "UNKNOWN" ) {
    streamPosition = "COMMENT";
}

# Start the CODE block
# whenever you find code
/^\s*[^#]/ {
    if ( streamPosition == "COMMENT" ) {
        print ""
    }
    streamPosition = "CODE";
}

########## PRINTING

# Print comments if in comment block
/^\s*#/ && ( streamPosition == "COMMENT" ) {
    sub(/^\s*# ?/, "")
    print # TODO remove comment
    next # goto next line
}

# Print code if in CODE block
( streamPosition == "CODE" ) {
    print "    " $0;
    next; # goto next line
}
```


```awk
#!/usr/bin/awk -f

BEGIN {
  # set the default stream position
  streamPosition = "BEGIN";
}

/^$/ {
    # empty lines reset blocks
    streamPosition = "UNKNOWN";
    print;
    next;
}

/^\s+$/ { # TODO
    print;
    next;
}

# shebang line
/^#!/ && ( streamPosition == "BEGIN" ) {
    streamPosition = "UNKNOWN"
    print "\n    " $0 "\n"
    next
}

# Start the COMMENT block
/^\s*#/ &&  ( streamPosition == "UNKNOWN" ) {
    streamPosition = "COMMENT";
}

# Start the CODE block
# whenever you find code
/^\s*[^#]/ {
    if ( streamPosition == "COMMENT" ) {
        print ""
    }
    streamPosition = "CODE";
}

########## PRINTING

# Print comments if in comment block
/^\s*#/ && ( streamPosition == "COMMENT" ) {
    sub(/^\s*# ?/, "")
    print # TODO remove comment
    next # goto next line
}

# Print code if in CODE block
( streamPosition == "CODE" ) {
    print "    " $0;
    next; # goto next line
}
```