### Preview
![ComboBox](https://github.com/wRadion/XenionDark/blob/master/Wiki/Controls/combobox.gif)

# Important notes

## Overriding/setting ItemContainerStyle
If you want to override the `ItemContainerStyle` style (to bind properties for example) you have to based your style on the `XenionDark.ComboBoxItem` style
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
        public Tuple<string, bool>[] ComboBoxItems { get; } = new Tuple<string, bool>[] {
            new Tuple<string, bool>("Option 1", true),
            new Tuple<string, bool>("Option 2", true),
            new Tuple<string, bool>("Disabled Option 3", false),
            new Tuple<string, bool>("Option 4", true)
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
<xd:ComboBox ItemsSource="{Binding ComboBoxItems, ElementName=_this}" DisplayMemberPath="Item1">
    <xd:ComboBox.ItemContainerStyle>
        <Style TargetType="{x:Type ComboBoxItem}" BasedOn="{StaticResource XenionDark.ComboBoxItem}">
            <Setter Property="IsEnabled" Value="{Binding Item2}" />
        </Style>
    </xd:ComboBox.ItemContainerStyle>
</xd:ComboBox>
```
You need this in your `App.xaml` **or** just the .xaml that reference `XenionDark.ComboBoxItem`:
```xml
<Application x:Class="MyWPFApplication.App"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:local="clr-namespace:MyWPFApplication"
            StartupUri="MainWindow.xaml">
   <Application.Resources>
       <ResourceDictionary>
           <ResourceDictionary.MergedDictionaries>
               <ResourceDictionary Source="/XenionDark;component/Themes/Generic.xaml" />
           </ResourceDictionary.MergedDictionaries>
       </ResourceDictionary>
   </Application.Resources>
</Application>
```

## Static `ComboBoxItem` items

If you want to use static `ComboBoxItem` items use the default one (there's no ~~`<xd:ComboBoxItem />`~~):

```xml
<xd:ComboBox>
    <ComboBoxItem Content="Option 1" />
    <ComboBoxItem Content="Option 2" IsSelected="True" />
    <ComboBoxItem Content="Disabled Option 3" IsEnabled="False" />
    <ComboBoxItem Content="Option 4" />
</xd:ComboBox>
```

### Namespace
`XenionDark.Controls`

### Tag
`<xd:ComboBox />`

### Inherits
[`System.Windows.Controls.ComboBox`](https://docs.microsoft.com/en-us/dotnet/api/system.windows.controls.combobox)

### Custom Properties

#### `SizeToItems` (`Enum`)
> Either `Manual`(_default_) or `Width`:
  > - When set to `Manual`, the ComboBox width has to be manually set.
  > - When set to `Width`, the ComboBox width will be automatically set to the largest item in the drop down.