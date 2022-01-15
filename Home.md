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
