### Preview
![NumberBoxFloat](https://github.com/wRadion/XenionDark/blob/master/Wiki/Controls/numberboxfloat.gif)

### Namespace
`XenionDark.Controls`

### Tag
`<xd:NumberBoxFloat />`

### Inherits
[`XenionDark.Controls.TextBox`](https://github.com/wRadion/XenionDark/wiki/Controls:-TextBox)

### Custom Properties

#### `Value` (**readonly**, `float`)
> The float value of the content of this NumberBox.

#### `NumberSign` (`Enum`)
> Either `Positive`, `Negative` or `Both` (_default_):
  > - Restrict value sign to be only `Positive`/`Negative` or don't restrict value sign (`Both`).

#### `Minimum` (`float`)
> The minimum allowed float value for this NumberBox.

#### `Maximum` (`float`)
> The maximum allowed float value for this NumberBox.

#### `IsValid` (**readonly**, `bool`)
> `True` if the number is valid (valid sign, valid range, ...). `False` otherwise.