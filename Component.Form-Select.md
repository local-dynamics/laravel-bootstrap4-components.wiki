```
    @component('bsComp::form-select', [
        'options' => [ 
            'value1' => 'label1', 
            'value2' => 'label2' 
        ],
        
    ])
       @slot('placeholder', 'info@example.org')
    @endcomponent
```
 
## Parameters
 
Parameter   | Type   | Description
---         | ---    | ---
name        | string | name of the input
placeholder | string   | Label for an optional empty-value
class       | string | additional css classes
id          | string | html id
 
## Slot
 
Slot        | Description
---         | ---
Default     | current value