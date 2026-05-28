How the app works

## Indicators expressions

When creating or updating an indicator we have the possibility to add expressions in the `condition`, `validation` and `formula` fields. Lets take a look into how this expressions work and what are their limitations.

### Features

From a technical point of view, they are _customized JavaScript expressions_. 

> If you have the required knowledge take a look in in the [indicatorsStore JS file](https://github.com/Show-your-Heart/ShowYourHeart/blob/develop/src/assets/js/indicatorsStore.js) to get all the details.

This are all the currently available features:

#### 1. Load a value from another indicator

Supported types: `Integer`,`Decimal`,`Boolean`,`Checkbox`,`Radiobutton`,`Dropdown`

If you want to create an indirect indicator that "copies" the value of another indicator (with code `i0001`), simply write its code in the `formula` expression:

```
formula: i0001
```

#### 2. Basic math operations

Supported types: `Integer`,`Decimal`

If you want to create an indirect indicator that computes a mathematical operation with the value of another indicator (with code `i0001`), write it using JS operators:

```
formula: ( i0001 + i0005 ) / 100
```

Keep in mind that the types of the indicators make sense in the expression (they are `Decimal` or `Integer`).

You could also use this kind of expression in the `condition` or `validation` fields, for example:
```
condition: i0001 >= 50
```

#### 3. Logical `AND` and `OR`

Supported types: `Integer`,`Decimal`,`Boolean`

You can also make use of logical `AND` and `OR` as follows:

```
condition: i0001 >= 50 and i0002 < 40
```

Available keyword/operators for the logical `AND` are: `and`, `AND` and `&&`
Available keyword/operators for the logical `OR` are: `or`, `OR` and `||`


#### 4. Logical `true` and `false`

Supported types: `Integer`,`Decimal`,`Boolean`

You can also make use of logical `true` and `false` as follows:

```
condition: i0001 == true
```

#### 5. Ternary `if/else`:

Supported types: `Integer`,`Decimal`,`Boolean`

In case you need to have different outputs if a condition is met or not, you could use the ternary operator. Let imagine we want to create a `Boolean` indirect indicator that will contain a `true` value if a condition is met and `false` otherwise:

```
formula: i0001 >= 50 and i0002 < 40 ? true : false
```

The `?` symbol puts an end to the logical condition and starts the expression in case the condition is true. The `:` symbol terminates the expression in case the condition is true and starts the expression in case it is false. Both symbols, the condition and the tow expressions are mandatory.

You could even concatenate expressions, here is an example:

```
formula: i0001 > 50 ? true : i0001 < 20 ? true : false
```

In this example the boolean will be true when its bigger than 50 or smaller than 20.

#### 6. Total suffix

Supported types: `Integer`,`Decimal`,`IntegerGender`,`DecimalGender`

When using grouped indicators or the legacy gendered types the computed total can be accessed by adding a `_total` suffix to the indicator code in any expression. For exmaple, if you have a list in `i0001` and `i0002` you could do: 

```
formula: i0001_total + i0002_total
```

#### 7. Group items value access

Supported types: `Integer`,`Decimal`

When using grouped indicators you can use a `GroupItem` suffix to access its value in any expression. For exmaple, if you have a list in `i0001` and `i0002`, both containing a GroupItem with suffix `_apple` you could do: 

```
formula: i0001_apple + i0002_apple
```

#### 8. Group rows and columns totals

Supported types: `Integer`,`Decimal`

When using grouped indicators you can use the `GroupItem` and the `total` suffix to access the row/column total in any expression. For exmaple, if you have a table in `i0001` containing a GroupItem with suffix `_apple` in its first group (rows), you could access the row total by doing: 

```
formula: i0001_apple_total
```

#### 9. Set indicator instances total

Supported types: `Integer`,`Decimal`

If you have defined a set (read next section), in which an integer or decimal indicator is included, you can get the total sum of all the indicator's instances in the set by using the `set` operator: 

```
formula: i0001_set
```

#### 10. Gendered types (legacy)

Supported types: `IntegerGender`,`DecimalGender`

There is support for legacy gendered types, Integer and Decimal, although the new grouped indicators are preferred and will be improved over time. Gendered types have three fixed values: `men`, `women` and `nonBinary`. Each of those and its total can be accessed as follows:

```
formula: i0001_women + i0002_women
```

### Limitations

When writing expression keep in mind the following requirements:

- All the **symbols/operators/codes/values in the expression must be separated** (with a space), example: `i0001 == 2 ? ( i0002 + 3 ) * i0003 : i0004`
- **Deep circular dependencies will crash** the app. Only first degree circular dependencies are whistled by the app. Example: if i0005 depends on i0003, i0003 depends on i0001 and i0001 depends on i0005, no message will be triggered but the surveys will crash.
- Decimal numbers are written with a dot, example: `4.20`, don't use a comma.


---

## Indicators Sets

Sets allow the user to answer a set of questions for  a non-predefined number of times. Thus, an initial set of indicators is displayed alongside an "Add" button, to create a new instance of the set. The set UI is an accordion to ease the management of the answers. 

### Limitations

Currently there is no support for conditional fields inside indicators sets

---


## Searching in the admin view, caveats

When using the search bar in the admin views there are some important caveats. The current language used in the UI will be used as a filter for searching fields. For example, if we are searching for a method while using Spanish as our configured language, only the Spanish translations of the method's names will be used. The main obstacle here is that if there is no Spanish translation for a method it won't show up in search results while the item will be displayed in the list view with its English translation.

---

## Import functionality

### Translatable fields import

When importing data from csv files, remember to fill at least one of the columns related to a specific language in translatable fields. For exmpla if you are importing an Indicator one of the following columns must be filled: `name_en`, `name_nl`, `name_es`, `name_ca`, `name_eu`, `name_gl`, `name_fr` while the column `name` could be blank.

### Translatable related fields import

When importing an instance of a model with related fields, if the relation field is translatable the current user language will be used to find the matching instance. Therefore, make sure a translation to your current language is available and it matches the value specified in the dataset. As an example, if you are importing an indicator with Spanish selected as the current language the `topic_names` column must contain Spanish translations matching existing Spanish names in the topics that you want to link to the indicator, otherwise an `ObjectDoesNotExist` error will be raised. 