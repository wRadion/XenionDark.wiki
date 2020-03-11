1. [Download and Install XenionDark](#download-and-install-xeniondark)
2. [Setup your first Window](#setup-your-first-window)

## Download and Install XenionDark
1. Download the latest release [here](https://github.com/wRadion/XenionDark/releases).
2. Add the reference to the dll in your projet:

![Import DLL](https://github.com/wRadion/XenionDark/blob/master/Wiki/XenionDark_HowToUse_ImportDll.gif)

3. Add the namespace declarations in your .xaml file(s):

```xml
  xmlns:xdw="clr-namespace:XenionDark.Windows;assembly=XenionDark"
  xmlns:xd="clr-namespace:XenionDark.Controls;assembly=XenionDark"
```

Example:
```xml
<Window x:Class="MyWPFApplication.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
        xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
        xmlns:local="clr-namespace:MyWPFApplication"
        xmlns:xdw="clr-namespace:XenionDark.Windows;assembly=XenionDark"
        xmlns:xd="clr-namespace:XenionDark.Controls;assembly=XenionDark"
        mc:Ignorable="d"
        Title="MainWindow" Height="450" Width="800">
  <Grid>
  <Grid>
</Window>
```

4. **There's a bug with the designer if you add the following line. I suggest you add this line only when you need to reference the `XenionDark.ComboBoxItem` or `XenionDark.ListBoxItem` styles.**

> Add the `Generic.xaml` resource file in your `App.xaml`:
>
> ```xml
><Application x:Class="MyWPFApplication.App"
>             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
>             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
>             xmlns:local="clr-namespace:MyWPFApplication"
>             StartupUri="MainWindow.xaml">
>    <Application.Resources>
>        <ResourceDictionary>
>            <ResourceDictionary.MergedDictionaries>
>                <ResourceDictionary Source="/XenionDark;component/Themes/Generic.xaml" />
>            </ResourceDictionary.MergedDictionaries>
>        </ResourceDictionary>
>    </Application.Resources>
></Application>
> ```

## Setup your first Window

To have the custom XenionDark window, your window has to inherit the `XenionDark.Windows.Window` class
instead of the default `System.Windows.Window`:

```csharp
namespace MyWPFApplication
{
    /// <summary>
    /// Interaction logic for MainWindow.xaml
    /// </summary>
    public partial class MainWindow : XenionDark.Windows.Window
    {
        public MainWindow()
        {
            InitializeComponent();
        }
    }
}
```

And you have to change the `Window` control to `xdw:Window` in the .xaml file:

```xml
<xdw:Window x:Class="MyWPFApplication.MainWindow"
            xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
            xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
            xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
            xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"
            xmlns:local="clr-namespace:MyWPFApplication"
            xmlns:xdw="clr-namespace:XenionDark.Windows;assembly=XenionDark"
            xmlns:xd="clr-namespace:XenionDark.Controls;assembly=XenionDark"
            mc:Ignorable="d"
            Title="MainWindow" Height="450" Width="800">
    <!-- content ... -->
</xdw:Window>
```

Don't forget the namespace declarations!

```xml
  xmlns:xdw="clr-namespace:XenionDark.Windows;assembly=XenionDark"
  xmlns:xd="clr-namespace:XenionDark.Controls;assembly=XenionDark"
```

If you run your application, you should see this:

![MainWindow](https://github.com/wRadion/XenionDark/blob/master/Wiki/XenionDark_MainWindow.png)