ConTabs is designed to work with `IEnumerables` of your existing data types. Since your existing data types probably won't have been designed specifically for tabular output, ConTabs provides options for hiding certain columns and for reordering those that you do want to show.

## Controlling columns

Columns can be accessed by name or by index.

* When addressing a column by name, the list of columns will first be searched by the name of the underlying property (`PropertyName`). If a column can't be matched using `PropertyName`, the `ColumnName` property (which can be customised, see below) will be used.

* When addressing a column by index, be aware that the index will change when columns are re-ordered.

## Hiding columns

Hiding a column is as simple as setting the `Hide` property to `true`. If we start with this table:

```
╔═════════╦═════════════════╦═══════════════╗
║ Name    ║ DistanceFromSun ║ OrbitalPeriod ║
╠═════════╬═════════════════╬═══════════════╣
║ Mercury ║ 57909227        ║ 88            ║
║ Venus   ║ 108209475       ║ 225           ║
║ Earth   ║ 149598262       ║ 365.24        ║
╚═════════╩═════════════════╩═══════════════╝
```

And do this:

```C#
table.Columns["OrbitalPeriod"].Hide = true;
```

We get this:

```
╔═════════╦═════════════════╗
║ Name    ║ DistanceFromSun ║
╠═════════╬═════════════════╣
║ Mercury ║ 57909227        ║
║ Venus   ║ 108209475       ║
║ Earth   ║ 149598262       ║
╚═════════╩═════════════════╝
```
