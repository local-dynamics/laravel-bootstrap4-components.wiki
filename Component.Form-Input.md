```
    @component('bsComp::form-input', ['type' => 'email', 'name' => 'user_email'])
       @slot('placeholder', 'info@example.org')
    @endcomponent
```
 
## Parameters
 
Parameter   | Type   | Description
---         | ---    | ---
name        | string | name of the input
type        | string | one of the following values: any supported type, text (default)
class       | string | additional css classes
style | string | additional css styles
id          | string | html id
 
## Slot
 
Slot        | Description
---         | ---
Default     | value
placeholder | placeholder