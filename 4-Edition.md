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
* SVG  

### Visual Language
The graph employs a consistent visual language. 

#### Nodes <br/>

* `persons and figures`

Positioning:
* Positions of nodes and their spatial relations between each other generally follows the layout of Klosterneuburg manuscript (Version 1)

Nodetypes: <br7> 

* `double circular nodes rendered in red` -  persons starting ages or,  lines of kings,  four christ nodes, node of hysmeria, node of anna 
* `simple circular nodes rendered in red` - in general used for persons

Nodelabels: <br/> 

* `gender-distinguished` - black for males,  red for females. 
* `orthography follows critical text`
* two possible font sizes depending on label length and available space
* Labels shorted using ellipses in some cases
* full label is always present in tooltip

Functionality: <br/>

* `hovereffect` 
    * tooltip containing full Latin and English label
    * if a related text exist (e.g. the text "On Seth" when hovering over the Seth node) it will become highlighted
* `clickable` - links to third layer of the node 


#### Textual references

* `visualized as text icons` 

Icontypes: 

* `smaller icons` - person-specific texts
* `larger, variably sized icons` -  extended narratives or thematic content. 

Textlabels: 

* `based on incipits from the` [critical Latin texts](https://gams-staging.uni-graz.at/o:chigc.critical-text).
* `shortened if necessary` (full incipit always present in tooltip)

Positioning:
* position does not mimic positions of texts in original manuscripts 
* is determined by editorial and pragmatic guidelines:
    * `as close as possible to their referents without disrupting the overall graph structure` 
    * `aligned along the graph’s outer edges to emphasize the roll-like layout` 
    * `as far from other texticons as possible`

Functionality: 

* `hovereffect` 
    * tooltip containing full Latin and English label
    * if a related Node exist (e.g. the Seth node when hovering over the text "On Seth" ) it will become highlighted
* `clickable` - links to third layer of the text 

#### Connections 


* `reflect relations and roles`

Direction: 

* `vertical line connecting bottom of node to top of next`  - parent-child connections/succession 
* `horizontal line connecting side of node to side of node` - spouse or concubine connections (EXCEPTION is the three husbands of Anna)` - line connecting side of node to side of node (EXCEPTION is the three husbands of Anna)
* in order to facilitate a legible and visually pleasing layout, connections lines do not have to connect to nodes on the precise top, bottom or side points but the respective quadrant of the circular node shape

Style: 
* `thicker, central line` - Linea Christi 
* `additional medium-strength lines framing a lineage` - depiction of certain roles[e.g lineage of priests, judges, kings or emperors] 
* 'thin lines' - all other connections

Color:
* `red line` - All connections

#### Labels of Events and Connections 

* `follows a selected approach` 
* `Structural labels [e.g. ages, prophets,..]` -  rendered in Latin. They link to the respective part of the commentary when selected.
    * as of 2025 there is no critical texts available for the structural labels so they follow the CCC29 manuscript and will be replaced at a later point when the critical text is available  
* `Labels for Functional relationships` (e.g., “uxor,” “concubina,” “fratres”)` - omitted from the NavGraph

#### Diagrams

* `simplified abstracted forms` 
* `rendered in black, with only two line weights used across all representations`
* `Scale is relative to the graph` -  a node in a diagram corresponds visually to a node in the NavGraph proper
* include text labels within diagrams

#### Groups

* `contain the corresponding nodes and text icons`
* `hovereffect` - tooltip with a normalized English label<br/>
* `clickable` - links to the second layer of the group 



### Technical Documentation & Workflow
1. Preliminary Sketching of Draft in Miro
2. Redrawing of Graph in Adobe Illustrator (SVG)
3. SVG Export
4. Processing of SVG ia a _XProc/XSLT Pipeline_ to refine SVG Code and query metadata from central server
5. SVG and custom CSS are wrapped into a HTML file

### Implementation

For the implementation in the digital edition on [GAMS](https://gams.uni-graz.at) three files are used: 
* TEI-File as object, containing the metadata, the general introduction and the "How To" of the navigational graph
* HTML-File as HTML datastream, containing the SVG with the necessary CSS; This data is embedded on the webpage and can be downloaded as well
* SVG-File as datastream, that can be downloaded

**Styling and Functionality**

* Overall styling of the navigational graph and highlighting functionalities --> embedded CSS in the HTML file
* Linking to other Layers and sites and embedding in the GAMS layout --> XSLT 
* Zooming, panning, reseting --> JavaScript

  

## Second Layer [Andreas, Sina]
### Introduction
The Group View constitutes the second layer of the digital edition and provides a structured overview of each group or cluster of medallions and persons represented within the Navigational Graph.
Groups may be defined by familial relations, descent, or other forms of semantic or structural association (e.g., prophets, dynasties, or apostolic clusters).

Each Group View page gathers all edition components related to a specific group, offering both textual and visual access to its representation across the manuscripts.

### Structure of the Group View Page
Each Page consists of the following modules. If modules are not relevant for a given group (e.g. if the Group does not contain text elements) they can be omitted.
#### 1. Introductory Text
* A short contextual introduction that outlines the role and significance of the group within the overall work.
* This section situates the group within the genealogical or thematic framework and provides references to related commentary sections.
#### 2. NavGraph Snippet
* A focused excerpt of the Navigational Graph is provided as an SVG illustration.
* This visualization isolates the relevant segment of the larger graph, allowing users to see the group’s internal composition.
* The snippet follows the same methodology and rules as the main Navigational Graph.
#### 3. Texts (Critical Texts)
* Following the visual representation, the page presents the corresponding passages from the critical text edition.
* These are reproduced without the critical apparatus but include links to the full textual edition for detailed examination and variant readings.
#### 4. Translation
* tbd
#### 5. Graph Versions
* For each group, the graphical realizations found in the digitized manuscripts are collected and displayed.
* These CADMUS snippets (is that process documented somewhere) are organized according to their respective Graph Version classification (see explanation of Graph Versions).
* The section allows direct visual comparison of how the same group is represented across manuscript witnesses.
* Links to the respective Manuscript in the database are also included.
#### 6. Group Items
* A comprehensive list enumerates all items—nodes and texts—belonging to the group.
* Each entry links to its individual item page (third layer) for further detail.
* This list also includes additional nodes and texts that are not part of the main Navigational Graph but appear in additional manuscripts, ensuring a complete record of all elements attributed to the group in all surveyed documents.

### Technical Documentation & Workflow
- SVG snippets derived from main NavGraph SVG Document and procesed by the pipeline described above
- Individual Second Layer pages for each Group are created via a Jinja2 Template iterating over metadata taken from the superstructure

### Implementation
For the implementation in the digital edition on [GAMS](https://gams.uni-graz.at) every second layer group is stored in a separate TEI file to create one TEI-object per group on ingest.

**Styling and Functionality**
Group representation as SVG --> SVG and the CSS embedded in xenoData elements in TEI and retrieved with XSLT
Zooming of SVG --> JavaScript
Linking to other layers and sites and  overall styling --> XSLT
Critical Text and Translation --> Textsnippets retrieved from resp. Supsites/Objects and embedded;
List of Manuscripts --> Images retrieved from IIIF via dedicated query and XSLT; general Data in TEI file 
Viewer --> OpenSeadragon
Group items --> general data in TEI file; linking added via XSLT; color-coding based on Text list



### Structural Variants: Adam and Eve [Lennart]
- Drawing of the local structural variants in miro based on our art-historic manuscript groups
- Structural elements include variations of medallion size, shape and connection lines  
- Red for necessary structural elements, grey for additionally occurring variants within a given group 
- Names, medallion size and line thickness were normalised 




## Third Layer [Jakob]

# Textual Edition

## Critical Text [Agnese, Roman]
## Translation 
***
