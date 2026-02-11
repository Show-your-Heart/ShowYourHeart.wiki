# JS expressions that add logic to indicators

The current implementation of indicators make use of JS expressions to handle the logic between indicators. For example, if we want to show or hide an indicator based on the answer of an other we will use the `condition` field and an expression such as `q0001 == 1`. 

There are **3 fields that enable logic between indicators**:
- Condition
- Validation
- Formula (for indirect indicators)

    Important: currently there are no js keywords supported other than the operators. Therefore you cannot use `true`, `if`, etc. in your expressions.

There are indicators that group a collection of values (lists or tables), e.g. gender indicators. This indicators relay in one or two *group* which are formed by items. When we want to make use of a specific value of a group indicator we'll have to use the unique suffix that group item has. As an example if we want to get the women's value for a n indicator we can use an expression such as: `q0002_women > q0002_men`. Suffixes are unique, user defined and associated with a group item on creation.

`_total`: the total suffix is reserved and can be used automatically with any group indicator, it'll add all the values of the indicator.

# Indicators with options

Indicators that make use of options can have a single answer or multiple ones based on its options. The first ones store the id of the option selected, the second ones store a array of ids separated by "|". 

In the front-end the value of the html option element is also the option id but the value tracked by the js librery stores an object containing both the option id and the value asigned to it to be able to load values in expressions. To allow this beahvior, an array of objects with option id and value are prepared in the MethodFillMixin.

The load of values in indicators with options is handled by the "loadIndicatorResult" which will load the value field of the option in case of single-response answers or an array of the values of each option in case of multiple answers. Therefore in case we want to check for a value in a multiple answers indicator we'll have to use js expressions such as: `q0002.find(v => v == 5)`. This feature needs testing yet and keywords have to be added to the parser to avoid errors derived from trying to find an indicator with code "find". Also an error should be raised when a code contains js keywords. 

# Group indicators (lists and tables)

Group indicators allow to group related (and otherwise repetitive) indicators in a one. In order to create a group indicator you have to mark the `Is group indicator?` option and assign an existing Group to the indicator.

Currently the only types that are supported for group indicators are: `String`, `Integer` and `Decimal`

## Features and limitations

The current implementation group related values under one indicator. This design decision has several outcomes:

PROs:

- The implementation is simple.
- The UX integration is smooth, list and tables can be generated with a few clicks. 
- Targeted dependencies can be configured, you can create a second indicator that uses a specific value of a list or table.
- A keyword `total` is defined to access list, table rows and table column, totals, e.g. `q0024_mad_total` for a table row or column, `q0013_total` for a list. 

CONs:

- The indicator is no longer the smallest structure since we can find complex indicators.
- Targeted validation is not posible, you cannot add individual validation to each group item.
- Validation is triggered only for the last item edited




Pending fixes:

Handdle global validation for lists and tables.
Trigger validation for all cells and set border to red if the value doesn't meet validation. Show indicator error once.


