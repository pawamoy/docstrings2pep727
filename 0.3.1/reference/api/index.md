# docstrings2pep727

docstrings2pep727 package.

Move documentation from docstrings to PEP 727 type annotations.

Functions:

- **`get_parser`** –

  Return the CLI argument parser.
- **`main`** –

  Run the main program.

## get\_parser

```
get_parser() -> ArgumentParser
```

Return the CLI argument parser.

Returns:

- `ArgumentParser` –

  An argparse parser.

## main

```
main(args: list[str] | None = None) -> int
```

Run the main program.

This function is executed when you type `docstrings2pep727` or `python -m docstrings2pep727`.

Parameters:

- ### **`args`**

  (`list[str] | None`, default: `None` ) –

  Arguments passed from the command line.

Returns:

- `int` –

  An exit code.
