## Necessities for interlinking: 

* images: 
* * `<graphic>`-Element + Attribut url mit PID as value and select with ID as value (e.g. url="o:chigc.ccc-29" select="g-adam_eve")
* * some groups are spread over more than one page in some MS: this requires multiple '<graphic>' elements (e.g. 
```xml  
<figure xml:id="ccc-83">
                                <graphic url="o:chigc.ccc-83" select="g-priests1"/>
                                <graphic url="o:chigc.ccc-83" select="g-priests1-1"/>
                                <graphic url="o:chigc.ccc-83" select="g-priests1-2"/>
                                <desc>Corpus Christi College, Ms. 83</desc>
                            </figure>
```
)
* textsnippets of edited text:** Attribut copyOf with value o:chigc.editedText#ID (e.g. o:chigc.editedText#t-adam)

## Useful Stuff:
### Übersicht der chigc- Manuskripte:
* https://gams-staging.uni-graz.at/archive/objects/query:chigc.ms-datatable/methods/sdef:Query/getXML
* https://gams-staging.uni-graz.at/archive/objects/query:chigc.ms-datatable/methods/sdef:Query/getJSON