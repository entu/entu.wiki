# Formula dependancy tree

There is substantial risk of running into conflicts with formulas accessing each other in circular manner. To make sure that formula dependancy tree is [directed acyclic graph](http://en.wikipedia.org/wiki/Directed_acyclic_graph) (DAG), topological ordering is applicable.
> A topological ordering is possible if and only if the graph is a DAG.

Let's define nodes and arcs:

* **Node**
  A formula property referencing (or getting referenced by) another formula property in its path expressions.

* **Arc**
  Relationships are used to represent arcs between formula properties. Arc defines relationship between property_id and related_property_id, property holding the expression where related_property is referenced.
  
When formula is created or edited, it is checked for dependancy cycles.  
If formula passes, new arc's are written to database as relationships and formula to value_formula field of property.

After formula gets updated, its value is recalculated. Then value of nodes depending on updated value gets recursively recalculated.

## Some formulas

Expressions that use grouping functions actually depend on whole subclass of nodes:

    Inventory value is {SUM(@self.child.item.$value@)}.
    
So when new item is added to inventory, its summary value should be recalculated. Such dependancies can not introduce cycles in our DAG, so representing relationships are not called arc's.