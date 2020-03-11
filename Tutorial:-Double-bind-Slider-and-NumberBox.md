![Slider and NumberBox](https://github.com/wRadion/XenionDark/blob/master/Wiki/Controls/slider_and_numberbox.gif)

If you want to double bind a Slider to a NumberBox, meaning that the NumberBox will be updated when the Slider moves **and** the Slider will be updated when the NumberBox value is changed, you can do that:

```xml
<xd:NumberBoxInteger x:Name="integerBox1"
                     Text="{Binding Path=Value, RelativeSource={RelativeSource Mode=Self}, Converter={StaticResource IntToString}}"
                     Margin="0 0 8px 0"
                     Width="96px"
                     Minimum="0"
                     Maximum="100" />

<xd:Slider Value="{Binding ElementName=integerBox1, Path=Value, Mode=TwoWay, UpdateSourceTrigger=PropertyChanged}"
           Width="160px"
           Minimum="0"
           Maximum="100"
           TickFrequency="1"
           IsSnapToTickEnabled="True" />
```

You will need to add a converter to avoid invalid cast exception from empty string to integer:

```csharp
using System;
using System.Globalization;
using System.Windows;
using System.Windows.Data;

namespace MyWPFApplication.Converters
{
    public class IntToStringConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, CultureInfo culture)
        {
            return value.ToString();
        }

        public object ConvertBack(object value, Type targetType, object parameter, CultureInfo culture)
        {
            string str = value.ToString();

            if (string.IsNullOrWhiteSpace(str))
                return DependencyProperty.UnsetValue;

            return int.Parse(str);
        }
    }
}
```

And add it to your .xaml file:

Namespace declaration:

```xml
  xmlns:conv="clr-namespace:MyWPFApplication.Converters"
```

Static resource:

```xml
<xdw:Window.Resources>
    <conv:IntToStringConverter x:Key="IntToString" />
</xdw:Window.Resources>
```