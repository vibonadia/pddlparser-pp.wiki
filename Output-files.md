# Output content:
1. [Predicates](#predicates)
2. [Initial State](#initial-state)
3. [Goal](#goal)
4. [Actions](#actions)
    1. Action
        1. Preconditions
        2. Effects
5. [Constraints](#constraint)


## Predicates
> **begin_predicates**
>
>> quantidade de predicados
>>
>> n linhas contento o nome do predicado e um número inteiro que o representa
>
> **end_predicates**

Example:
```
begin_predicates
8
at-robby_rooma 0
at-robby_roomb 1
at-ball_ball1_rooma 2
free_left 3
carry_ball1_left 4
at-ball_ball1_roomb 5
free_right 6
carry_ball1_right 7
end_predicates
```
***
## Initial State
> **begin_initial_state**
>
>> quantidade de predicados
>>
>> n predicados descritos da seguinte forma: 0 ou 1 (predicado falso ou verdadeiro) e número do predicado
>
> **end_initial_state**

Example:
```
begin_initial_state
3
1 0
0 1
1 2
end_initial_state
```
***
## Goal
> **begin_goal**
>
>> quantidade de predicados
>>
>> n predicados descritos da seguinte forma: 0 ou 1 (predicado falso ou verdadeiro) e número do predicado
>
> **end_goal**

Example:
```
begin_goal
1
1 5
end_goal
```
***
## Actions
> **begin_actions**
>
>> quantidade de ações
>>
>> **begin_action**
>>> nome da ação
>>>
>>> **preconditions**
>>>
>>> quantidade de proposições
>>>
>>> n predicados descritos da seguinte forma: 0 ou 1 (predicado falso ou verdadeiro) e número do predicado
>>>
>>> **effects**
>>>
>>> quantidade de proposições
>>>
>>> n predicados descritos da seguinte forma: 0 ou 1 (predicado falso ou verdadeiro) e número do predicado 
>>
>> **end_action**
>
> **end_actions**

Example:
```
begin_actions
1
begin_action
move_rooma_roomb
preconditions
1
1 10
effects
2
1 11
0 10
end_action
end_actions
```
***
## Constraints
> **begin_constraints**
>
>> quantidade de grupos de constraints
>>
>> **begin_constraint**
>>
>>> quantidade de proposições
>>>
>>> n predicados descritos pelo número que o representa
>>
>> **end_constraint**
>
> **end_constraints**

Example:
```
begin_constraints
2
begin_constraint
2
10
11
end_constraint
begin_constraint
4
12
14
15
17
end_constraint
end_constraints
```