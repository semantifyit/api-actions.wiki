Currently I have the custom spp function split (not like described in the mindlab deliverable) into one that returns only one item and the other that returns a list of items (spp vs sppList). I'm not sure if this will stay like this. In this document they are split.


# Grounding Mapping Examples

input action:

```json
{
  "@context": {
    "@vocab": "http://schema.org/"
  },
  "@type": "Action",
  "actionStatus": "http://schema.org/ActiveActionStatus",
  "agent": {
    "@type": "Person",
    "name": "John"
  },
  "object": [
    {
      "@type": "Place",
      "name": "top",
      "description": "its nice"
    },
    {
      "@type": "Place",
      "name": "bot",
      "description": "its bad"
    }
  ]
}
```

wanted output:

### 1: simple string

```
hello John
```

### 2: json

```json
{
  "name": "John",
  "val": [
    {
      "name": "top",
      "desc": "its nice"
    },
    {
      "name": "top",
      "description": "its bad"
    }
  ]
}
```

### 3: xml

```xml
<root>
    <name>John</name>
    <val name="top">its nice</val>
    <val name="bot">its bad</val>
</root>
```

## Handlebars

### 1:

```handlebars
hello {{ spp ":agent/:name" }}
```

### 2:
json bit tricky with arrays, might add a helper function later


```handlebars
{
  "name": "{{ spp ":agent/:name" }}",
  "val": [
  {{#each (sppList ":object") }}
    {
      "name": "{{ spp this ":name"}}",
      "desc": "{{ spp this ":description"}}"
    }{{#unless @last}},{{/unless}}
  {{/each}}
  ]
}
```

### 3:

```handlebars
<root>
    <name>{{ spp ":agent/:name" }}</name>
    {{#each (sppList ":object") }}
    <val name="{{ spp this ":name" }}">{{ spp this ":description" }}</val>
  {{/each}}    
</root>
```

## XQuery
### 1:

```xquery
"hello " || fn:spp(":agent/:name")
```

### 2:


```xquery
map {
    "name": fn:spp(":agent/:name"),
    "val": array { 
        fn:for-each(fn:sppList(":object"), function($id){
            map {
                "name": fn:spp($id, ":name"),
                "desc": fn:spp($id, ":description")
            }
        })
    }
}
```

### 3:

```xquery
<root>
    <name>{fn:spp(":agent/:name")}</name>
    {fn:for-each(fn:sppList(":object"), function($id){
        <val name="{fn:spp($id, ":name")}">{fn:spp($id, ":description")}</val>
    })}
</root>
```

## JavaScript
### 1:

```javascript
`Hello ${spp(':agent/:name')}`
```

### 2:


```javascript
({
    "name": spp(":agent/:name"),
    "val": sppList(":object").map(id => (
        {
            "name": spp(id, ":name"),
            "desc": spp(id, ":description")
        }
    ))
})
```

### 3:

```javascript
`<root>
    <name>${spp(":agent/:name")}</name>
    ${sppList(":object").map(id =>
        `<val name="${spp(id, ":name")}">${spp(id, ":description")}</val>`
    ).join('')}
</root>`
```