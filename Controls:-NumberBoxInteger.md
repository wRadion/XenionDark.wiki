### Preview
![NumberBoxInteger](https://github.com/wRadion/XenionDark/blob/master/Wiki/Controls/numberboxinteger.gif)

### Namespace
`XenionDark.Controls`

### Tag
`<xd:NumberBoxInteger />`

### Inherits
[`XenionDark.Controls.TextBox`](https://github.com/wRadion/XenionDark/wiki/Controls:-TextBox)

### Custom Properties

#### `Value` (**readonly**, `int`)
> The integer value of the content of this NumberBox.

#### `NumberSign` (`Enum`)
> Either `Positive`, `Negative` or `Both` (_default_):
  > - Restrict value sign to be only `Positive`/`Negative` or don't restrict value sign (`Both`).

#### `Minimum` (`int`)
> The minimum allowed int value for this NumberBox.

#### `Maximum` (`int`)
> The maximum allowed int value for this NumberBox.

#### `IsValid` (**readonly**, `bool`)
> `True` if the number is valid (valid sign, valid range, ...). `False` otherwise.