### Preview
![ListBox](https://github.com/wRadion/XenionDark/tree/master/Wiki/Controls/listbox.gif)

# Important notes

## Overriding/setting ItemContainerStyle
If you want to override the `ItemContainerStyle` style (to bind properties for example) you have to based your style on the `XenionDark.ListBoxItem` style
to keep the XenionDark style:

```cs
// MainWindow.xaml.cs
using System;

namespace WindowsApp
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : XenionDark.Windows.Window
    {
        public Tuple<string, bool>[] ListBoxItems { get; } = new Tuple<string, bool>[] {
            new Tuple<string, bool>("ListBox Item 1", true),
            new Tuple<string, bool>("ListBox Item 2", true),
            new Tuple<string, bool>("Disabled ListBox Item 3", false),
            new Tuple<string, bool>("ListBox Item 4", true)
        };

        public MainWindow()
        {
            InitializeComponent();
        }
    }
}
```

```xml
<!-- Somewhere in MainWindow.xaml -->
<xd:ListBox ItemsSource="{Binding ListBoxItems, ElementName=_this}" DisplayMemberPath="Item1">
    <xd:ListBox.ItemContainerStyle>
        <Style TargetType="{x:Type ListBoxItem}" BasedOn="{StaticResource XenionDark.ListBoxItem}">
            <Setter Property="IsEnabled" Value="{Binding Item2}" />
        </Style>
    </xd:ListBox.ItemContainerStyle>
</xd:ListBox>
```
## Static `ListBoxItem` items

If you want to use static `ListBoxItem` items use the default one (there's no ~~`<xd:ListBoxItem />`~~):

```xml
<xd:ListBox>
    <ListBoxItem Content="ListBox Item 1" />
    <ListBoxItem Content="ListBox Item 2" IsSelected="True" />
    <ListBoxItem Content="Disabled ListBox Item 3" IsEnabled="False" />
    <ListBoxItem Content="ListBox Item 4" />
</xd:ListBox>
```

### Namespace
`XenionDark.Controls`

### Tag
`<xd:ListBox />`

### Inherits
[`System.Windows.Controls.ListBox`](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.listbox)

### Custom Properties
_None_