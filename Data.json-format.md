## Data format

The data json is an Array of entries following this format:

````json
{
    "title": "Sharing types",
    "description": "Limit the types of content your guests are allowed to share.",
    "answers": [
        {
            "label": "Allow all",
            "type": "radio",
            "params": "",
            "group": "allowed_devices",
            "selected": true,
            "for": "view",
        }
    ]
}
````


`title` is self explanatory.  
`description` Shows when clicking the information icon on each panel.    
`label` is self explanatory.  
`"type": "radio"` for radio buttons. Use with unique `group` strings.
`"type": "toggle"` for single on/off params.  
`"type": "text"` for text user input params, such as filters, labels, etc.   
`params` is the param name in question, eg: `"&autostart"`.  
`selected` can be `true` or `false`. Use with radio buttons to set default value.  
`for` is any combination of `"view"`, `"push"`, `"director"`