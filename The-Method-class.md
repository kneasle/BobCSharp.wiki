## Overview
The Method class stores a single method, along with its calls and information.

## Constructors

### Code
```C#
new Method (string place_notation, string name, Stage stage, bool generate_standard_calls);

new Method (string place_notation, string name, Classification classification, Stage stage, string override_title, 
            bool is_little, bool is_differential, bool generate_standard_calls);
```

When the first constructor is used, BobC# will automagically classify the method, and set the `is_little` and `is_differential` tags appropriately

### Arguments
```C#
string place_notation;
```
The place notation for the method as a string.  See the PlaceNotation page.

```C#
string name;
```
The name of the method.  This is the first part of the method's title, e.g. `Cambridge`.

```C#
Classification classification;
```
The classification of the method, e.g. `Surprise`.  See the enums page.

```C#
Stage stage;
```
The stage of the method, e.g. `Major`.  See the enums page.

### Optional Arguments
```C#
string override_title = null;
```
Set this value to override the default generated title.  This is used for awkward methods, such as `Grandsire Doubles`, which should be `Grandsire Bob Doubles`.

```C#
bool is_little = false;
```
Specifies whether the tag `Little` should be added to the method title.  This is used when the main hunt bell doesn't cover every place, usually the Treble only hunting to 4ths or 3rds place and back.

```C#
bool is_differential = false;
```
Specifies whether the tag `Differential` sould be added ot the method title.  This is used when there is more than one set of working bells, and so two or more blue lines.

```C#
bool generate_standard_calls = true;
```
Specifies whether BobC# should generate the standard Bobs and Singles, as well as a 'plain' call for this method.