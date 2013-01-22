# Functions

All functions accept comma-separated list of expressions as a first argument.  
All functions but COUNT require expressions to end with property element.

#### LOWER-CASE(list of expressions), UPPER-CASE(list of expressions)
function converts every string in list to (lower/upper)case and returns that list

    Find all persons that are related to current entity as performers and print comma separated list of upper-case forenames and surnames:
    Performers: {UPPER-CASE(@self.performer.person.$forename|surname@)}
      => Performers: ROBERT, DE NIRO, TOM, JONES, SUZAN, BOYLE

    Similar but much better result if we just define person.fullname property as a formula:
    value_formula='{@self.$forename@} {@self.$surname@}'
    then
    Performers: {UPPER-CASE(@self.performer.person.$fullname@)}
      => Performers: ROBERT DE NIRO, TOM JONES, SUZAN BOYLE

#### ABS(list of expressions)
Returns the absolute values of a numeric values. Not numeric values are returned unchanged.

#### ROUND(list of expressions, number of decimal places)
Returns the rounded values of numeric values. Not numeric values are returned unchanged.


## Grouping functions

#### COUNT(list of expressions)
Returns the summary count of elements of expressions.
COUNT is the only function that accepts expressions without property element.

#### AVERAGE, MEAN, MIN, MAX, SUM(list of expressions)
Returns the average, mean, min, max or sum value of numeric members of list. Not numeric values are ignored.

#### JOIN(list of expressions, separator)
By default lists are joined by comma and space (, ) before rendering to screen.

    Performers: <ul><li>{JOIN(UPPER-CASE(@self.performer.person.$fullname@),"</li>\n<li>"}</li></ul>
      => Performers:
      => * ROBERT DE NIRO
      => * TOM JONES
      => * SUZAN BOYLE