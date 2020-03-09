### Preview
![ContextMenu](https://github.com/wRadion/XenionDark/tree/master/Wiki/Controls/contextmenu.gif)

# Important notes
## Add a separator
Normally, we would have a `<Separator />` control to create a separator in the menu. But, it's tricky to override cleanly, so, in this library, you should use an empty `MenuItem` instead.

The following code gives the preview above:
```xml
<xdw:Window.ContextMenu>
    <xd:ContextMenu>
        <xd:MenuItem Header="_New">
            <xd:MenuItem Header="Item" />
            <xd:MenuItem Header="File" />
            <xd:MenuItem Header="Class" />
        </xd:MenuItem>
        <xd:MenuItem /> <!-- This is a separator -->
        <xd:MenuItem Header="_Copy" InputGestureText="Ctrl+C" />
        <xd:MenuItem Header="_Cut" InputGestureText="Ctrl+X" />
        <xd:MenuItem Header="_Paste" InputGestureText="Ctrl+V" />
        <xd:MenuItem /> <!-- This is another separator -->
        <xd:MenuItem Header="Check Me!" IsCheckable="True" />
    </xd:ContextMenu>
</xdw:Window.ContextMenu>
```

### Namespace
`XenionDark.Controls`

### Tag
`<xd:ContextMenu />`

### Inherits
[`System.Windows.Controls.ContextMenu`](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.contextmenu)

### Custom Properties
_None_