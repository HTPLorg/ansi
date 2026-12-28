# ansi

Terminal colours and styles for HTPL programs.

Official HTPL gadget. Version 0.1.1.

## Install

```sh
htpl pm install ansi
htpl pm install ansi@0.1.1
```

## Usage

```html
<import src="gadgets/ansi/gadget.htpl" />
```

## API

- `red(s: string) -> string` - Wraps s in the ANSI red colour code.
- `green(s: string) -> string` - Wraps s in the ANSI green colour code.
- `yellow(s: string) -> string` - Wraps s in the ANSI yellow colour code.
- `blue(s: string) -> string` - Wraps s in the ANSI blue colour code.
- `bold(s: string) -> string` - Wraps s in the ANSI bold code.
- `dim(s: string) -> string` - Wraps s in the ANSI dim code.

## License

MITNC-1.0. See [LICENSE](LICENSE).
