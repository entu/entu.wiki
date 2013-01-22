# Formulas and Executables

When property gets viewed then its value_*datatype* field is used.
On some occasions this value gets re-evaluated based on contents of properties value_formula field.

## Property has new text attribute *value_formula*

A value of formula field is combination of plain text literals and expressions enclosed in curly braces ('{', '}').

## Property Definition has two new boolean attributes:

* ### *formula*
  You can use expressions in value_formula field of properties with *formula* definition
  Such property will be evaluated on change and its value written down to its value_*datatype* field.
  Then all properties that are using value of evaluated property in their formulas will be re-evaluated.

  #### Evaluation of property
  * All *in-formula* relationships with *property_id*=property_id are deleted
  * Value of value_formula gets evaluated
  * For every property that got referenced in process, *in-formula* relationship gets created after check for recursion. If recursion is detected then evaluation process aborts and all new relationships are removed.
  * On success result is written down to its value_*datatype* field

* ### *executable*
  When executable field is displayed on edit form and its value_*datatype* is empty, then button control is rendered. User can then manually invoke evaluation of properties value_formula.  
  If its value_*datatype* is not empty, then value_*datatype* is displayed.


## Expressions
Expressions are the basic building blocks of a query. Expressions can be used alone or in combination with other expressions to form complex queries.

### Primary expressions
Primary expressions are the basic primitives of the language. They include parenthesized expressions, path expressions, and function calls.

* #### Literals
  A literal is a direct syntactic representation of an atomic value. Entu supports only string literals and these are left outside expressions or inside functions.

      Valid formula field could hold plain text outside of {expression}

* #### Parenthesized expression
Parentheses can be used to enforce a particular order of evaluation in expressions that contain multiple operators.

* #### Path expressions
  A path expression is enclosed by at (@) characters and always begins with context element - a reference to context entity. **Context element** could be either "self" or id of specific entity.
  If path expression consists of only context element, then list of respective ID's is returned.

  Path elements are delimited by period character (.).

  **Context element** in path expression is followed by pipe-separated (|) list of relationship definitions - **relationship element**.

  For reverse relationships definition could be negated with preceding minus sign (-). Wildcard (\*) represents any relationship definition, negated wildcard (-\*) any reversed relationship.

  Relationship definitions could be excluded by preceding exclamamtion mark (!).

  Relationships are processed in same order they appear in list, duplicate definitions are discarded - exclusion applies only to definitions, that are already in list.

      {@self.child|-child@}
      denotes list of all childs and parents of current entity.

      {@self.child|-*@}
      denotes list of all childs and any entity that current entity is related to.

      {@self.*|!child|-*@}
      denotes list of related entities (except childs) and any entity that current entity is related to.
      {@self.*|-*|!child@}
      denotes list of related entities (except childs) and any entity that current entity is related to (except parents).

      List of respective ID's is returned.


  **Relationship element** in path expression is followed by pipe-separated (|) list of entity definitions thus defining new **context element**.

  Wildcard (*) represents any entity definition.

  Exclusion of definitions is represented by preceding exclamation mark (!).

  Entity definitions are processed in same order they appear in list, duplicate definitions are discarded - exclusion applies only to definitions, that are already in list.

      {@self.child|-child.*|!person@}
      denotes all childs and parents that are of any type except person

      List of respective ID's is returned.

  Last element of path expression could point to specific property.
  **Property element** gets recognised by preceding dollar sign ($). In that case respective properties are evaluated and returned as a list.

      {@self.child|-child.*|!person.$name|title@}
      results in list of 'name' and 'title' fields of all parents and childs that are not persons

      {@self.-child.$name@}
      Returns list of name properties of all parents

* #### Function calls
  A function call consists of a upper-case function name that is followed by a parenthesized comma-separated list of zero or more expressions, which are called arguments.