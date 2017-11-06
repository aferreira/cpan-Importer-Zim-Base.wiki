

```
Options

    (module)
    -version
    -how
    
    -filter
    -map 
    -prefix
    -strict    bool

    (import)
    -as
    -filter
    -map
    -prefix
    -strict    bool


 "name", "&name"
 ":tag"
 [ "name1", "name2" ]


 strict      "name"
 
 non-strict  "name!"
 
 optional    "name?"        https://github.com/aferreira/cpan-Importer-Zim-Base/issues/9
 package     "name*"        https://github.com/aferreira/cpan-Importer-Zim-Base/issues/8
 lazy        "name^"        https://github.com/aferreira/cpan-Importer-Zim-Base/issues/6
 
 constant    "name="
 
 
 
 import:export     =   import => { -as => export }
 
 import modifiers
 
              relation with options: -strict
 
 strict      "name"    strict + required + check
 non-strict  "name!"
 optional    "name?"
 no-check    "name."
 
 export modifiers
 
             relation with options: -as
 
 package     "name*"
 constant    "name="
 lazy        "name^"     (  implies no-check import ?! 
```