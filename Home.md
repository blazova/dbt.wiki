## dbt Naming convention

*Sources* = the raw data loaded in the db (e.g. with Stitch or Fivetran)

*Staging models* = built one to one with the undrlying source tables

*Intermediate models* = bw staging and final tables

*Fact models* = ocurring evens such as orders, events, clicks

*Dimension models* = represent things that are and don't change too much such as products or customers


## Specifics of dbt

### 1. Usage of the `ref` function

Allows to build dependencies between models in a flexible way that can be shared in a common code base.

Example: `{{ ref('stg_customers') )}` compiles to analytics.dbt_jsmith.stg_customers.

The ref function also builds a lineage graph. dbt is able to determine dependencies between models and takes those into account to build models in the correct order.

### 2. Materialization
The materialization can be configured as a table with the following configuration block at the top of the model file:

"""
{{ config(
materialized='table'
) }}
"""

The same applies to the configuration of a model as a view:

"""
{{ config(
materialized='view'
) }}
"""

### 3. Check source freshness

![image](https://user-images.githubusercontent.com/39126832/149626148-4229c741-5ef8-4a93-bbab-784e39c045b1.png)

### 4. Jinja

There are three Jinja delimiters to be aware of in Jinja:

- `{% … %}` for statements. These perform any function programming such as setting a variable or starting a for loop.

- `{{ … }}` expressions. These will print text to the rendered file. In most cases in dbt, this will compile your Jinja to pure SQL.

- `{# … #}` for comments. This allows us to document our code inline. This will not be rendered in the pure SQL that you create when you run dbt compile or dbt run.

A few helpful features of Jinja include dictionaries, lists, if/else statements, for loops, and macros.

Dictionaries are data structures composed of key-value pairs.

```
{% set person = {
    ‘name’: ‘me’,
    ‘number’: 3
} %}

{{ person.name }}

me

{{ person[‘number’] }}

3
```

Lists are data structures that are ordered and indexed by integers.

```
{% set self = [‘me’, ‘myself’] %}

{{ self[0] }}

me
```

If/else statements are control statements that make it possible to provide instructions for a computer to make decisions based on clear criteria.

```
{% set temperature = 80% %}

On a day like this, I especially like

{% if temperature >70 %}

a refreshing mango sorbet.

{% else %}

A decadent chocolate ice cream.

{% endif %}

On a day like this, I especially like

a refreshing mango sorbet
```

For loops make it possible to repeat a code block while passing different values for each iteration through the loop.

```
{% set flavors = [‘chocolate’, ‘vanilla’, ‘strawberry’] %}

{% for flavor in flavors %}

Today I want {{ flavor }} ice cream!

{% endfor %}

Today I want chocolate ice cream!

Today I want vanilla ice cream!

Today I want strawberry ice cream!

Today I want mango sorbet!
```

### 4. Macros and Packages

https://hub.getdbt.com/


Macros are a way of writing functions in Jinja. This allows us to write a set of statements once and then reference those statements throughout your code base.

```
{% macro hoyquiero(flavor, dessert = ‘ice cream’) %}

Today I want {{ flavor }} {{ dessert }}!

{% endmacro %}

{{ hoyquiero(flavor = ‘chocolate’) }}

Today I want chocolate ice cream!

{{ hoyquiero(mango, sorbet) }}
```
