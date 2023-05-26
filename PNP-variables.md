In PNP, there is the possibility to write parametric plans (i.e., plans that contain variables).

Variables are represented with a string starting with the @ character, they are reset at the beginning
of each execution (init place), can get values during plan execution, and use the values later on in the plan.

For example, it is possible to define a plan GoTo_@X_@Y_@Theta where the three variables @X, @Y, and @Theta are instantiated at plan execution time, before execution of the goto action.

There are three ways to instantiate PNP global variables variables:

1) send a transition with a condition containing the variables name (e.g., `start [GoTo_@X_@Y_@Theta]`). 

When PNP receives an event of the form `GoTo_instance1_instance2_instance3`, it will instantiate the variables with the instances provided (in this case X=instance1, Y=instance2, Theta=instance3). 

2) send an event to topic `/pnp/conditionEvent` of type String

Example: `rostopic pub /pnp/conditionEvent ...  'GoTo_instance1_instance2_instance3'`

2) use the ROS service `pnp/setVariableValue` of type `PNPSetVariableValue`

         string variable
         string value
         ---

Example: `rossrv call pnp/setVariableValue ...`

3) execute the action `setvar_<var>_<value>` in the plan

Example: `setvar_X_instance1`


After instantiation, the global variables can be used in the plan (for example in execution nodes, such as in a node called `GoTo_@X_@Y_@Theta.exec`).

To modify the values of the variables, just re-instantiate them as previously explained.

ROS Service `pnp/getVariableValue` of type `PNPGetVariableValue`

    string variable
    ---
    string answer

can be used to read the value of a PNP global variable


