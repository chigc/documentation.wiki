_Introtext_

# Visual Edition
_Teaser text about the General Idea_

## First Layer - The Navigational Graph

### Introduction
The Navigational Graph (NavGraph) functions as the first layer of the visual edition. In this role, it not only functions as a high-level abstraction presenting the genealogic graph and corresponding textual elements not as transcriptions but as stylized icons, but also  as a navigational tool to navigate to the second and third layer, as well as the commentary. 

The editorial aim is to foreground the structure and interconnections of the work rather than its paleographic or codicological details. 
The labels assigned to nodes and textual components are drawn from a project-spanning [superstrucuture](https://github.com/chigc/documentation/wiki/2-Superstructure-IDs-(SSID)), ensuring consistency across the edition.
The NavGraph’s layout follows the manuscripts but intentionally abstracts from their visual particularities. Structural clarity is prioritized over close visual reproduction. The layout generally follows the Klosterneuburg manuscript (Version 1 [Link zu https://gams-staging.uni-graz.at/o:chigc.msgroups ]) for horizontal alignment and node connectivity, while integrating elements from the Harvard and Cleveland rolls.

### Techstack 
The editorial process involves multiple platforms and tools:

* Miro - Navgraph drafting
* Github, Mail, Meetins - iterative feedback loop
* Adobe Illustrator - SVG drafting of Graph
* XSLT - Data refinement and metadata ingestion  

### Visual Language
The graph employs a consistent visual language. 

#### Nodes <br/>

* `persons and figures`

Nodetypes: <br7> 

* `double circular nodes rendered in red` -  persons starting ages or,  lines of kings,  four christ nodes, node of hysmeria, node of anna 
* `simple circular nodes rendered in red` - in general used for persons

Nodelabels: <br/> 

* `gender-distinguished` - black for malesand,  red for females. 
* `follow Latin orthography`

Functionality: <br/>

* `hovereffect` - tooltip with a normalized English label or incipit; node-text connection if existing <br/>
* `clickable` - links to third layer of the node 


#### Textual references

* `visualized as text icons` 

Icontypes: 

* `smaller icons` - person-specific texts
* `larger, variably sized icons` -  extended narratives or thematic content. 

Textlabels: 

* `based on incipits from the` [critical Latin texts](https://gams-staging.uni-graz.at/o:chigc.critical-text).
* `shortened if necessary`

Positioning:

* `as close as possible to their referents without disrupting the overall graph structure` 
* `aligned along the graph’s outer edges to emphasize the roll-like layout` 
* `as far from other texticons as possible`

Functionality: 

* `hovereffect` - tooltip with a normalized English label or incipit; node-text connection if existing <br/>
* `clickable` - links to third layer of the text 

#### Connections 

* `reflect relations`
* `vertical lines` - parent-child relationships or succession 
* `horizontal lines` -  spouses or concubines
* `Linea Christi` - central, thicker line 
* `additional lines framing a lineage` - depiction of certain roles[e.g lineage of priests, judges, kings or emperors] 

#### Labels of Events and Connections 

* `follows a selected approach` 
* `Structural labels [e.g. ages, prophets,..]` -  rendered in Latin. They link to the respective part of the commentary when selected. 
* `Labels for Functional relationships` (e.g., “uxor,” “concubina,” “fratres”)` - omitted from the NavGraph

#### Diagrams

* `simplified` 
* `rendered in black, with only two line weights used across all representations`
* `Scale is relative to the graph` -  a node in a diagram corresponds visually to a node in the NavGraph proper

#### Groups

* contain the corresponding nodes and text icons
Groups Within the NavGraph, semantic groups—in some but not all cases representing family relations or clusters such as prophets, apostles, or dynasties—are highlighted when the user hovers over them. Groups are drawn in a way to visually contain the corresponding nodes and text icons. Clicking the highlighted group links to the second layer of the visual edition.
### Editorial Documentation & Rules
#### Nodes



### Technical Documentation & Workflow
- preliminary sketchting of Navgraph done in Miro
- SVG Version of Navgraph
    - Basic SVG Elements are drawn and positioned in an SVG Editor (_Adobe Illustrator_)
    - resulting SVG export is processed via a _XProc/XSLT Pipeline_ to refine SVG Code and query metadata from central server
    - SVG and custom CSS are wrapped into a TEI-XML File (using _tei:xenoData_)

Other Elements and labels 
Horizontale Linien, Weltzeitalter, Labels für Abstammungsliniunen (Iudices…)
structural labels
Labels for lines of kings, emperors, governors, judges, priests, prophets, apostles, ages: red
The following labels are not included as texts, but are represented visually through the type of connection: "uxor", "coniuges", "concubina", "liber/libera", "ancilla", "fratres", "sorores"
Labels that refer to textual nodes should go
We have to distinguish various categories of labels:
Ages → keep 
Groups of Kings / Prophets etc → keep
relations ("uxor", "coniuges", "concubina", "liber/libera", "ancilla", "fratres", „sorores“): what to do with them? Right now they are not in the NavGraph. Do we want them? How to “follow the mss.”?
option: show them where the most important manuscripts have them (?)
Numbers → gone!
Labels on diagrams → see diagrams discussion
… do we have other types of labels?
Should we normalise/abstract more? E.g. “...reges assyriores” into “Reges assyriores”
Do we want to distinguish (for instance with colours) the different kinds of labels? Answer: no if none of the important mss. does it
“Reges” and similar labels should be aligned vertically with the relevant line → @Elisa to check
Sometimes connections and text nodes overlap: do we want this? Or should this be avoided?





Groups
Funktion erklären, 2nd Layer
Sichtbarkeit der Gruppen diskutieren (nur on hover)
Gruppen liegen u.U. übereinander (die vertikal unteren sind auf einer höheren Schicht)
Connections
Now the graph does not have labels distinguishing connection types. Is that ok so or…
do we want to copy the labels we find in the manuscripts? 
do we want to show different types of labels with different colours?
do we want both textual labels and different colours?
Concerning specifically conjugal connections…right now we have different options (also according to the mss.):
adjacent nodes
line connecting the sides of nodes
no connection but labels (prima uxor…)
no connection and no label
Should there be a connection between the three Jesuses?
What about prophet connections? Right now there is no connection. Do we want to use another connection colour instead? Or maybe another colour for the node itself? What about different colors for kings, judges, prophets and priests (connections and or nodes)?
There are also connections that say „these two ruled at the same time“ —> e.g. „zigzag situation“. Do we need another solution for those?
Siblings?
	
Dazu in der github Doku:
connecting (center) lines
parent-child connections: line connecting bottom of node to top of next
spouse or concubine connections: line connecting side of node to side of node (EXCEPTION is the three husbands of Anna)
lines showing the order of the reign of the kings of Syria: black line
lines of Este square: black lines
line between Anna and Hysmeria (sisters): black line
thickness of lines: Linea christi as a thicker line (between the three Christ nodes resumes thin red line)
color of lines: all red
connecting (outer) lines
priests: yellow
judges: yellow
kings, governors, emperors: blue




## Second Layer [Andreas, Sina]
### Introduction
### Technical Documentation & Workflow
- SVG snippets derived from main NavGraph SVG Document and procesed by the pipeline described above
- Individual Second Layer pages for each Group are created via a Jinja2 Template iterating over metadata taken from the superstructure

### Structural Variants: Adam and Eve [Lennart]
- Drawing of the local structural variants in miro based on our art-historic manuscript groups
- Structural elements include variations of medallion size, shape and connection lines  
- Red for necessary structural elements, grey for additionally occurring variants within a given group 
- Names, medallion size and line thickness were normalised 





## Third Layer [Jakob]

# Textual Edition

## Critical Text [Agnese, Roman]
## Translation 