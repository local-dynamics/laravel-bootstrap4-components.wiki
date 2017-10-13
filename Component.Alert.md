# Alert

```
    @component('bsComp::alert', ['type' => 'primary'])
       Hello World!
    @endcomponent
 ```
 
 ## Parameters
 
 Parameter | Type | Description
 --- | --- | ---
 type | string | one of the following values: primary, info, success, warning, danger, default (default)
 class | string | additional css classes
 dismissable | bool | add close button
 animate | bool | fade in animation
 
 ## Slot
 
 Slot | Description
 --- | ---
 Default | Message
 