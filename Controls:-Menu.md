### Preview
![Menu](https://github.com/wRadion/XenionDark/blob/master/Wiki/Controls/menu.gif)

# Important notes
## Add a separator
Normally, we would have a `<Separator />` control to create a separator in the menu. But, it's tricky to override cleanly, so, in this library, you should use an empty `MenuItem` instead.

The following code gives the preview above:
```xml
<DockPanel>
    <xd:Menu DockPanel.Dock="Top">
        <xd:MenuItem Header="_File">
            <xd:MenuItem Header="_New">
                <xd:MenuItem Header="Project" InputGestureText="Ctrl+Shift+P" />
                <xd:MenuItem Header="File" InputGestureText="Ctrl+Shift+F" />
                <xd:MenuItem Header="Folder" InputGestureText="Ctrl+Shift+O" />
            </xd:MenuItem>
            <xd:MenuItem Header="_Open" InputGestureText="Ctrl+O" />
            <xd:MenuItem /> <!-- This is a separator -->
            <xd:MenuItem Header="_Quit" InputGestureText="Alt+F4" />
        </xd:MenuItem>
        <xd:MenuItem Header="_Edit">
            <xd:MenuItem Header="Find" InputGestureText="Ctrl+F" />
            <xd:MenuItem Header="Check Me!" IsCheckable="True" />
        </xd:MenuItem>
        <xd:MenuItem /> <!-- This is another separator -->
        <xd:MenuItem Header="_About" />
    </xd:Menu>
</DockPanel>
```

### Namespace
`XenionDark.Controls`

### Tag
`<xd:Menu />`

### Inherits
[`System.Windows.Controls.Menu`](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.menu)

### Custom Properties
_None_