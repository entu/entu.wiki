Wikipedia: [Generic Data Models](http://en.wikipedia.org/wiki/Generic_data_model "Generic data models are generalizations of conventional data models. They define standardised general relation types, together with the kinds of things that may be related by such a relation type.")  
Interesting example: [Kalido Generic Data Modeling](http://www.dama-nj.org/presentations/Kalido_Generic_Data_Modeling.pdf)

## Entities ##
* Any object can be represented as an **Entity**
* The idea of object is described in **EntityDefinition**

#### Entity ####
* **Is Public** -- if entity can be accessed publicly or only through explicit access rights
* **Is Whole** - if entity has all mandatory properties filled
* **Entity Definition** -- reference to defnition

#### EntityDefinition ####
* **Label**
* **Plural Label**
* **Description**
* **Menu** -- Locations in navigation, where Entitys of this type can be accessed
* **Sort** -- Formula for default sort order

## Properties
* Properties of objects reside in **Property**
* Every property is described by **PropertyDefinition**
* Properties could belong to either **Entity** or **Relationship**

#### Property ####
* **Entity** - reference to entity this property belongs to
* **Relationship** - reference to relationship this property belongs to
* **Language** - if property is specific to any language, name of that language is put here. When left empty the value of property is considered language agnostic
* **Ordinal** - In case of list-property values of list are ordered
* **Formula** - Value is calculated from formula, if PropertyDefinition says it to
* **Value** - Different types of values could be stored here:
  * string
  * text
  * integer
  * decimal
  * boolean
  * datetime
  * entity - reference to entity
  * relationship - reference to relationship
  * file - reference to file
  * counter - reference to counter

#### PropertyDefinition ####
* **Entity Definition** - entity is mainly described by describing it's properties
* **Data Property Name** - keyword that can be used in formatstrings and formulas
* **Data Type** - one of 'boolean', 'counter', 'counter_value', 'date', 'datetime', 'file', 'integer', 'reference', 'string', 'text'
* **Formula** - boolean indicating, if value of property should be calculated
* **Executable** - if true, then formula gets (re)calculated only if explicitly demanded by user or system mechanisms
* **Default Value**
* **Fieldset** - properties could be grouped on forms
* **Label**
* **Plural Label**
* **Description**
* **Formatstring** - value of property can be compiled or calculated based on other properties of entity
* **Ordinal** - whenever entity is displayed, its properties are ordered by this number
* **Is Multilingual** - indicates, if property has different values in different languages
* Multiplicity - number of allowed values for this property. 0 means unlimited
* **Is Readonly** - property can not be created nor changed by user if true
* **Is Createonly** - property can not be changed (can be created) by user if true
* **Is Public** - if property can be publicly accessed
* **Is Mandatory** - entity is not whole until this property has a value
* **Is Search** - if property can be searched
* **Propagates To** - dataproperty name of target property. Target property is looked for only when child entity is created or added under master entity
* **Autocomplete** - if true, autocomplete is enabled on forms showing values of other properties of same definition
* **Classifying Entity Definition** - Any kind of entities can be used as classifier

## Relationships
* Relationships can be defined between entities, properties and respective definitions
* Relationship is described by Relationship Definition - there are number of pre-defined types that have certain master and child targets:

Type                |        Master       |        Child        | Description
------------------- | ------------------- | ------------------- | -----
allowed child       | entity              | entity definition   | entity types that could be created under entity
child               | entity              | entity              | parent-child relationship between entities
seeder              | entity              | entity              | parent-child relationship between entities
leecher             | entity              | entity              | parent-child relationship between entities
viewer              | entity or property  | entity              | parent-child relationship 
editor              | entity or property  | entity              | parent-child relationship 
owner               | entity or property  | entity              | parent-child relationship 
propagated property | property definition | property definition | Property of child entity gets updated, when child entity is created or added under master entity
target property     | property definition | property definition | Property of child entity gets calculated and updated on demand

#### Relationship
* **Relationship definition**
* **Master Relationship** - Special kind of relationship between relationships where removal of master relationship cascades to removal of all child relationships recursively
* **Parent Property Definition**
* **Child Property Definition**
* **Parent Entity**
* **Child Entity**
* **Parent Entity Definition**
* **Child Entity Definition**

#### Relationship Definition
* **Type**
* **Label**
* **Label Plural**
* **Description**

## Counters
* **Label**
* **Value**
* **Increment**
* **Type** - 'childcount','increment'

## Files
* **Original File Name**
* **Size**
* **File**