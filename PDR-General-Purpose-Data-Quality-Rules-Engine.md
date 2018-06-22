## Introduction

**Data Quality (DQ)** is of paramount importance in ensuring timely and accurate medical services. Latest **PDR** release (**PDR 7**) was built from ground up by paying attention to the data quality issues. A specialized **Anti-Corruption Layer (ACL)** has been provisioned. This layer's role is to intercept data arriving from other facilities or from internal coders, and to make sure no incorrect or inconsistent data gets saved in the PDR's data store.

Essential part of **PDR ACL** is the **PDR General Purpose Data Quality Rules Engine (DQ)**. This rules engine enables PDR administrators to enforce certain processing rules by specifying the conditions for when such rules apply.

## Rationale

The reason DQ engine is being implemented has to do with two aspects of data processing:

1. _Future compatibility_: no matter how meticulously we enlist all the known data quality rules, it is almost certain that in the future new rules will get introduced. Hence the need for a general purpose rule processing engine, which should allow administrators to add new rules without having to know anything about the PDR platform technical internal details.

2. _Cost of development_: if hundreds upon hundreds of rules need to be implemented, it seems unavoidable that each and every rule needs to be programmed using expensive and time consuming engineering cycles. It is much more convenient and more affordable to build the rules engine instead, and then let the administrative staff maintain list of business-specific rules.

## Assumptions

**DQ Rules Engine** will operate according to expectations that get declared by PDR administrators providing that certain prior assumptions have been fulfilled. In no particular order, these assumptions are:

* **DQ Rules Engine** exposes a **REST-ful** endpoint that accepts non-idempotent **HTTP POST** requests
* **DQ Rules Engine** may modify the state on the server upon receiving and processing the **HTTP POST** request to the above mentioned endpoint
* The **HTTP POST** request sent to the `v1/dq-validation` end point must contain raw body payload in the JSON format; for example, if the submitted value is for the `diagnosis code`, then the JSON payload should look as follows: `{"variableName":"diagnosis_cd","variableValue":"xyz123"}`

## Components of the DQ Rules Engine

Data processing rules have been compartmentalized into a finite list of discreet rules. Each DQ rule has a unique _name_, and also has a _message_ describing the meaning and the purpose of the rule. In addition to that, each DQ rule is characterized by _severity_ (is it an `error` or just a `warning`), by the _trigger event_ which signals that the rule must get executed, as well as by the _event_ and _scope_ that applies to the rule.

Finally, each DQ rule has one or more _conditions_. _Conditions_ specify more technical details that govern the processing of the DQ rule.

## DQ Rule Conditions

As mentioned, each DQ rule must have at least one _condition_. In the simplest of cases, a _condition_ specifies that a certain variable must not have duplicate values on the system.

In a more elaborate case, a _condition_ would specify a _formula_. That _formula_ will be used to execute the business logic when the DQ rule gets triggered. If the criteria specified in the supplied formula is not met, that means that this DQ rule has been violated. The processing of the submitted information then gets halted, and the coders get to see the error message, as specified for that DQ rule.

## Anatomy of a DQ Rule Condition

If a DQ rule specifies that some variable must not contain duplicate values on the system, the processing logic is straightforward (i.e. the application code will check to see if the submitted value for that variable is found on the system; if yes, the DQ rule will be broken).

If a DQ rule needs to specify some calculations (arithmetic or logical), such calculations must be supplied in the form of a formula. In the simplest case, such formula will consist of the name of the submitted variable and the calculation/logical operation that needs to be performed on the value found in that variable.

For example, if the DQ rule specifies that certain variable must not contain value 0, the formula attached to the DQ rule condition should be specified as follows:

`variableValue[0] != 0`

DQ rule can have more than one condition. It is important to strive to declare conditions that are discrete and not compound. Each new condition for the rule should be declared on the new line.

If a condition demands that the value passed in from a variable must be compared to multiple values, please use the _array notation_. The _array notation_ consists of one opening and one closing square bracket -- `[]`. Inside those square brackets you should declare all the values you need the rule to compare to the original value. The comparison operator that will determine whether the passed value is found in the collection of values is `.indexOf(variableValue[0])`.

If the submitted value (passed in as `variableValue`) is found in the collection of values, the calculation will return the index of the value in collection where the match was found. Otherwise, if not found, the calculation will return -1.

The best way to test for presence/absence of a value in the collection is to test for -1. To test whether the submitted value is found in the collection, we would use the logical comparison&nbsp;`!= -1`. Conversely, to test if the value was not found, we'd use&nbsp;`== -1`. Here is the complete hypothetical example:

`[3,4].indexOf(variableValue[0]) == -1`

The above example will take the value found in `variableValue[0]` and will look to see if that value is found in the collection consisting of numbers 3 and 4 (`[3,4]`). If the value is not found, the calculation will return -1. And since we are testing for equality to -1, in such case the DQ rule condition has been satisfied.

In certain cases we cannot avoid having to test more than one variable within a single condition. To accomplish that, we need to mention all the variable names we would like to test in the `variableName` key of the JSON payload that we're sending to the endpoint. Each variable name must be separated by comma.

Also, the individual values for each of the variables must be set in the `variableValue` key of the JSON payload.

For example, if we need to test two variables within a single condition, we'd specify those variables in the `variableName` key like this:

`"variableName":"csection_type,primary_ind_operative_delivery"`

and the corresponding values must be declared like this:

`"variableValue":"3,10"`

Then, in the formula section, we must provide the formula that will be used to calculate the result of the compound operation:

`"formula":"[3,4].indexOf(variableValue[0]) == -1 || variableValue[1] != null"`

What the above formula is specifying is that `csection_type` variable, whose value is 3, must not be found in the predetermined collection of values (`[3,4]`), or `primary_ind_operative_delivery` variable, whose value is 10, must not be `null`.

## DQ Rules Engine Sandbox

In order to avoid defects in the production environment, it is necessary to eliminate guesswork when formulating DQ rules. It is therefore advisable to try out new formulas in the **DQ Rules Engine Sandbox** before publishing that formula into the live environment. In order to play with formula configuration in the provided sandbox, the following prerequisites must be fulfilled:

* Download and install [Postman](https://www.getpostman.com/) app
* Follow the instructions for configuring the app
* Once _Postman_ is set up, create a new tab where you can specify the **HTTP POST** request
* Make sure to select the **POST** verb from the dropdown menu

Now you are ready to work with the **PDR Rules Engine Sandbox**.

In the _Enter request URL_ field enter the address of the Sandbox:

`https://pdr-staging:9200/v1/dq-validation-sandbox`

where `pdr-staging` is the actual name of the _PDR staging environment_ (please check with systems administrator to confirm the correct URL for the PDR staging environment).

Click on the _Body_ tab and then click on the _raw_ radio button. Change `Text` to `JSON(application/json)` from the dropdown menu. Enter the parameters in the raw body field; for example:

_{
 <br />"trigger":"onSave",
 <br />"event":"baby",
 <br />"scope":"currentInstitution",
 <br />"conditionType":"formula",
 <br />"variableName":"csection_type,primary_ind_operative_delivery",
 <br />"variableValue":"3,10",
 <br />"formula":"[3,4].indexOf(variableValue[0]) == -1 || variableValue[1] != null "
<br />}_

Click on _Send_ and the formula you've entered in the raw JSON body will get evaluated by the **PDR Rules Engine**. If the test values you've supplied for the variable do not break the rules, the response to your **HTTP POST** request will be `OK`; if the test values break the rule, the response will be `Error!`