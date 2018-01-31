The characters that make up ConTabs tables can be controlled, so that you can make your tables look however you'd like.

There are some built-in styles, which are easy to apply, but it is also possible to completely customise them.

## Using built-in styles

To use a built in style, assign one of the static members of `Style` to your table's `TableStyle` property. For instance, here's how we'd apply the "Heavy" style to our table of the planets:

```C#
var table = Table<Planet>.Create(Planets.Take(3));
table.TableStyle = Style.Heavy;
Console.WriteLine(table.ToString());
```

## Built-in style gallery

### Default

```
+---------+-----------------+---------------+
| Name    | DistanceFromSun | OrbitalPeriod |
+---------+-----------------+---------------+
| Mercury | 57909227        | 88            |
| Venus   | 108209475       | 225           |
| Earth   | 149598262       | 365.24        |
+---------+-----------------+---------------+
```

### Heavy

```
#=========#=================#===============#
# Name    # DistanceFromSun # OrbitalPeriod #
#=========#=================#===============#
# Mercury # 57909227        # 88            #
# Venus   # 108209475       # 225           #
# Earth   # 149598262       # 365.24        #
#=========#=================#===============#
```

### Dots

```
.............................................
: Name    : DistanceFromSun : OrbitalPeriod :
:.........:.................:...............:
: Mercury : 57909227        : 88            :
: Venus   : 108209475       : 225           :
: Earth   : 149598262       : 365.24        :
:.........:.................:...............:
```

### UnicodeLines

```
┌─────────┬─────────────────┬───────────────┐
│ Name    │ DistanceFromSun │ OrbitalPeriod │
├─────────┼─────────────────┼───────────────┤
│ Mercury │ 57909227        │ 88            │
│ Venus   │ 108209475       │ 225           │
│ Earth   │ 149598262       │ 365.24        │
└─────────┴─────────────────┴───────────────┘
```

### UnicodePipes

```
╔═════════╦═════════════════╦═══════════════╗
║ Name    ║ DistanceFromSun ║ OrbitalPeriod ║
╠═════════╬═════════════════╬═══════════════╣
║ Mercury ║ 57909227        ║ 88            ║
║ Venus   ║ 108209475       ║ 225           ║
║ Earth   ║ 149598262       ║ 365.24        ║
╚═════════╩═════════════════╩═══════════════╝
```

### UnicodeArcs
*May not render properly in the console.*

```
╭─────────┬─────────────────┬───────────────╮
│ Name    │ DistanceFromSun │ OrbitalPeriod │
├─────────┼─────────────────┼───────────────┤
│ Mercury │ 57909227        │ 88            │
│ Venus   │ 108209475       │ 225           │
│ Earth   │ 149598262       │ 365.24        │
╰─────────┴─────────────────┴───────────────╯
```