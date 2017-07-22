Plans can be written manually as `.plan` files (main plan) and `.er` files (execution rules).
Such files can ge compiled into a PNP with the following program in PNPgen

```
$ pnpgen_translator inline <planname.plan> [<executionrules.er>]
```

The syntax of these files is explained below.
Plans and execution rules (ER) are described in terms of `actions` and `conditions`

### Plan definition ###

1. Sequence `action ; action`

    Examples
    ```
    A; B; C
    ```
    ```
    A;
    B;
    C
    ```

2. Conditional  `< condition ? actions : condition ? actions : ... : condition ? actions >`

    Examples
    ```
    < phi? A; B; C : (not phi)? D; E >
    ```
    ```
    < phi? 
        A; B; C : 
      (not phi)? 
        D; E 
    >
    ```

3. LABELS and GOTO

    Labels can be defined to identify places in the plan, `GOTO` action links the current position with the label.

    Example
    ```
    LABEL_XYZ;
    < phi? A; B; C ; GOTO_LABEL_XYZ >
    ```

4. Timeouts

    An action name followed by `|number` will be interpreted as timed-out by at most `number` seconds.

    Example:  `A|10` executes action `A` for at most 10 seconds (or less if action `A` terminates before), 
    then next action will be executed.

    Special conditions `timeout_action_number` are always available, when activated they will be true whenever
    `action` is started since more than `number` seconds.

    Example: `timeout_A_10` becomes true 10 seconds after action `A` is started.

    Note: only the name of the action (without the parameters) must be included in the `timeout` condition.
    For example, for `goto_kitchen` action, the condition can be `timeout_goto_60`, but not `timeout_goto_kitchen_60`.

5. Actions with parameters

    The character `_` separates names of the actions from their parameters.

    Examples: `goto_kitchen`, `turn_90`, `move_2.3_-1.0_0.74`

6. Comments

    Any part of the file beginning with `#` is ignored

    Example
    ```
    # This is a comment
    A; # this is a comment
    ```



### Execution rules definition ###

Execution rules have the following form

```
*if* condition *during* action *do* recoveryplan
```

`recoveryplan` is a sequence of actions terminating with one of the following 
behaviors that is performed after the execution of the recovery plan.

`skip_action` : the current action is skipped 

`restart_action` : the current action is restarted

`goal` : the plan goal is reached (plan terminates with success)

`fail_plan` : the plan failed (plan terminates with failure)

`restart_plan` : the all plan is restarted

`GOTO_LABEL_XYZ` : the plan continues from `LABEL_XYZ`


### Execution rules in plan file ###

Execution rules can be written in the `.plan` file to be applied to a specific instance of an action
with the following format

```
goto_A;
goto_B; 
goto_A; ! *if* condition *do* recoveryplan !
goto_C;
```
This ER will thus be applied only to the action that is defined immediately before the ER
(second instance of `goto_A` in this example).
The syntax of this ER is simplified since it is not necessary to specify to which action it must be applied.


### Full example ###

RoboCup@Home RIPS test for Pepper robot (SPQReL team)

Plan:

    posture_Stand;
    waitfor_dooropen;
    say_starting;
    goto_entrance;
    goto_inspectionpoint;
    waitfor_screentouched;
    say_goodbye;
    goto_entrance;
    goto_exit;       

Execution rules:


    *if* personhere *during* goto *do* say_hello; waitfor_not_personhere; restart_action
