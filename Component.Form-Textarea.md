```
    @component('bsComp::form-textarea', ['name' => 'description', 'rows' => 5])
       @slot('placeholder', 'please enter some text...')
    @endcomponent
```
 
## Parameters
 
Parameter   | Type   | Description
---         | ---    | ---
name        | string | name of the input
rows        | string | number of rows to show (default: 3)
class       | string | additional css classes
style | string | additional css styles
id          | string | html id
 
## Slot
 
Slot        | Description
---         | ---
Default     | value
placeholder | placeholder