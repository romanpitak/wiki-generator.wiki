# src/lib/sh2md.awk
### Start the CODE block

- `/^\s*[^#]/` on all non-comment lines
- `/^#!/ && (1 == NR)` or if the first line is shebang
- `&& (!CODE)` - but only if not in code block

```awk
(/^\s*[^#]/ || (/^#!/ && (1 == NR))) && (!CODE) {
    print "\n"
    CODE = 1
}

```

### End the CODE block

- `/^#[^!]/` when you find a comment
- `&& (CODE)` - and you are currently in CODE block

```awk
/^#[^!]/ && (CODE) { CODE = 0 }

```

### Printing

Indent the CODE and remove the comment before printing

```awk
{
    if (CODE) {
        print "    " $0
    } else {
        sub(/^\s*# ?/, "")
        print
    }
}
```

