```
    @component('bsComp::card')
       @slot('title') Title of the card body @endslot
       Content of the card body
    @endcomponent
```

## Parameters

Parameter | Type | Description
--- | --- | ---
class | string | additional css classes
id | string | html id

## Slot

Slot | Description
--- | ---
-Default- | content of card body
title | card title within the card body (h4)
header | content of card header
footer | content of card footer