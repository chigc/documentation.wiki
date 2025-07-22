Introtext



# Visual Edition
_Teaser text about the General Idea_

## Thirst Layer - The Navigational Graph

The Navigational Graph (NavGraph) functions as the first layer of the visual edition. In this role, it not only functions as a high-level abstraction presenting the genealogic graph and corresponding textual elements not as transcriptions but as stylized icons, but also  as a navigational tool to navigate to the second and third layer, as well as the commentary. 

The editorial aim is to foreground the structure and interconnections of the work rather than its paleographic or codicological details. 
The labels assigned to nodes and textual components are drawn from a project-spanning [superstrucuture](https://github.com/chigc/documentation/wiki/2-Superstructure-IDs-(SSID)), ensuring consistency across the edition.
The NavGraph’s layout follows the manuscripts but intentionally abstracts from their visual particularities. Structural clarity is prioritized over close visual reproduction. The layout generally follows the Klosterneuburg manuscript (Version 1 [Link zu https://gams-staging.uni-graz.at/o:chigc.msgroups ]) for horizontal alignment and node connectivity, while integrating elements from the Harvard and Cleveland rolls.

The editorial process involves multiple platforms and tools:

* Miro - Navgraph drafting
* Github, Mail, Meetins - iterative feedback loop
* Adobe Illustrator - SVG drafting of Graph
* XSLT - Data refinement and metadata ingestion  


### Editorial Documentation & Rules
#### Nodes
* Node Icon: 
    * Two shapes of nodes: 
        * **Double Node**(double node where inner node is the same size as the simple node) for nodes starting ages (Adam and Eve, Noah, Abraham, David, Sedechias) and nodes starting lines of kings (Jerobam, Bennadab, Phul, Merodach, Darius, Alexander, Julius Cesar), four christ nodes, hysmeria, anna
        * **Simple Node** for all other nodes
    * Color: Red 
* Labels
    * taken from superstructure 
    * latin orthography
    * color of node labels --> black for men, red for women
* Interactions
    * **on Hover**: Highlight Node and corresponding text icon (if applicable), Show Tooltip with normalized English Label (from superstructure)
    * **on Click:** link to 3rd layer page

### Texts
* Text Icon:
    * abstracted Text Icon  
    * Two shapes/sizes
        * **small icons:** texts referring to a person
        * **large icons**(can vary in exact size and shape)**: **narratives, other texts 
* Label(Text)/Descriptor‚
    * Rules for constituting “descriptors”
        * use the incipits from the (transcribed/critical) latin text (from superstructure), shortened if necessary
* Position;
    * basic rule: as close to the referred item as possible, but (1) not disturbing the order of the graph and (2) aligned with other text nodes as far as possible
    * additional rules: (if possible) align all text icons to the two sides of the graph to give the idea of a “roll”.
* Interactions
    * **on Hover**:Highlight Text and (if applicable) corresponding Node, show Tooltip (full incipit and english translation, both from superstructure)
    * **on Click**: Link to Third Layer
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

Diagrams
Funktion: ikonische Marker/Platzhalter für Detaildiskussion 2nd layer / commentary
Abstraktionsniveau?
Welche textuellen Elemente werden wiedergegeben, welche nicht?
Genealogische label: ja, andere: nein
Basislabels Diagramme zur Identifikation
Archen Diskussion: zunächst Entscheidung für 3, jetzt nur 2

Pending decision: Do we want…
maximal abstraction? (e.g. diagrams as reduced icons without any texts/labels)
less abstraction, more detail? Still without textual content?
abstract but with labels? (which sometimes work as titles)
with parts of the original textual content?
with the whole of the textual content?
our own textual content (“captions”) saying, for instance, this is Noah’s ark… 

… hint: what is most in line with our general principles for the navGraph?

diagram renderings
Encampments, Tribes, Jerusalem modelled on Klosterneuburg
3 Arks based on Dublin 117 (cf. also Heidelberg Sal IX 40)
color: same red as graph except for colored elements in tribes diagram
relative size: reflects their size in the manuscripts (i.e., one node in the Tribes diagram = same size of node in the graph)
labels and texts: included, similar to labels in nodes

Köln 2025.
	Text in Diagrammen
Diagramme in Schwarz
nur 2 linienstärken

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