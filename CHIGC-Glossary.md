# Definition of terms used in the course of the CHIGC project

**<a name="annotatedms">Annotated Manuscript Images</a>** = For some manuscripts we provide annotated images in the edition. The annotations are stored in the TEI document in the <facsimile> section. The section stores zones drawn on the manuscript image using the Cadmus tool, and a reference to a corresponding superstructure identifier. Using the superstrucuter identifier a zone in a manuscript image can be lined to a transcription in the manuscript view, and can be displayed as snippets on the 2nd and 3rd layer.

**<a name="">2nd Layer</a>** = Reached by clicking on the _element groups_ (shown in gray when hovering) in the _NavGraph_. The pages of this layer for the single _element groups_ display an introduction to the content, an abstract representation of the relevant area of the canonic graph, a _critical reading text_ for all the texts in the group, and facsimile snippets showing the group as it appears in the annotated manuscripts.

**<a name="">3rd Layer</a>** = Reached by clicking on individual _elements_ (_nodes_ and _text blocks_) in the _NavGraph_, or clicking on the individual elements shown in the abstraction of the graph snippet on the _2nd layer_. The pages of this layer for individual elements display a _critical reading text_ for the element and facsimile snippets showing the element as it appears in the annotated manuscripts. The 3rd layer can also be reached from the _critical text_, transcription and indices. 

**<a name="">Cadmus</a>** = Annotation tool used to draw zones on manuscript facsimiles ( → _<a href="#annotatedms">annotated manuscripts</a>_) corresponding to elements defined in the _superstructure_ (text blocks, nodes, diagrams, element groups). These zones are displayed either as colored shapes linked to the transcription (on the manuscript facsimiles / transcription display) or exported as snippets of facsimiles displayed on the _2nd layer_ and _3rd layer_. The Cadmus data is stored in the TEI documents of individual manuscripts. 

**<a name="">Caption</a>** - **to be discussed**: do we use this term and should it be explained here?

**<a name="">Connection</a>** = Lines connecting the _nodes_ in the Compendium's _graph_.

**<a name="criticaltext">Critical text</a>** = The critical text is normalized and standardized text of the Short Text Version established through a critical examination, comparison, and evaluation of a selection of early manuscript witnesses of the Compendium, accompanied by a detailed documentation of textual variants and sources.

**<a name="">Diagram</a>** = A schematic (as opposed to pictorial → see _<a href="#picture">Picture</a>_) representation. Examples are figures showing cross-sections of the Ark, the 42 encampments of the Tribes of Israel in the desert, 12 Tribes of Israel around the Tabernacle, and a plan of the city of Jerusalem.

**<a name="">Diagrammatic co-transmission</a>** = Diagrams that are transmitted together in the same manuscript or on the same roll as the Compendium.

**<a name="">Element</a>** = "Elements" of the Compendium are nodes, connections, text blocks, labels, and pictures. Internally, a _superstructre_ table is used to identify these elements and organize centralized information about them.

**<a name="">Element Group</a>** = A section of the Compendium's graph comprising a group of _nodes_ and _texts_. When hovering over the _NavGraph_, these element groups are highlighted in gray. Clicking on a group leads to the _2nd layer_.

**<a name="">Graph</a>** = The Compendium is basically a set of genealogical trees. In terms of information science this is a "graph", consisting of "_nodes_" and "edges" (which we call _connections_).

**<a name="">Graph Structure</a>** = An specific arrangement of the _elements_ within the Compendium's genealogical _graph_. This includes the presence/absence of _nodes_, the horizontal order of the nodes, vertical placement of nodes, and whether or not their are _connections_ between the nodes. The manuscripts have slightly different versions of this structure (_graph versions_).

**<a name="graphversion">Graph Version</a>** = A specific _graph structure_ that is well represented in the Compendium tradition.

**<a name="interpolation">Interpolation</a>** = Within the Compendium, an interpolation is the addition of one or more distinct text blocks to the Short Text Version, as opposed to the expansion of an existing block (see _<a href="#textversion">Text Version</a>_).

**<a name="">Label</a>** = A textual _element_ that is not a text block or the content of a node. Often written in the manuscripts in red, these elements usually clarify relationships (wife, concubine, etc.) but can also declare the end of an age or serve other purposes. The _superstructure_ currently does not include identifiers for labels. Nor are they regarded on the _3rd layer_ pages.

**<a name="">Manuscript Group</a>** = A group of manuscripts that, given shared visual features (layout and design), are clearly related.

**<a name="">Medaillon</a>**  → see <a href="#node">_Node_</a>

**<a name="">Navigational Graph, NavGraph</a>** = Critical visual representation of the work based on the synthesis of various witnesses. This 1st layer gives access to _element groups_ discussed on the _2nd layer_ and single _elements_ on the _3rd layer_ of the _visual edition_. The current NavGraph represents the "standard version" of the Compendium Historiae (Short Text Version, Graph Version I).

**<a name="node">Node</a>** = The circles or "_medaillons_" in the _Compendium_'s _graph_ that stand for single biblical figures.

**<a name="picture">Picture</a>** = A pictorial or iconographical representation, that is, an image depicting a person, object, or scene. In the case of the Compendium pictures often appear within _nodes_ (especially those marking the six ages) but can also be placed next to the text block or node they illustrate.

**<a name="">Reading text</a>** = The reading text is the _<a href="#criticaltext">critical text</a>_ without critical apparatus.

**<a name="">Siglum</a>** = The unique combination of letters and numbers designating a manuscript witness of the Compendium in the database. Sigla are formed with a combination of, first, one or two letters associated with the city of the archive (B = Berlin, Bm = Baltimore, Bn = Bremen, Bo = Bologna, etc.) and, second, and a number roughly reflecting the dating of the manuscript (a lower number is an earlier manuscript).

**<a name="">Superstructure</a>** = The sum of unique identifiers assigned to all elements that appear in the witnesses of the Compendium: nodes, texts, groups of elements, sub-diagrams, and pictures. Further information on the elements, moreover, is collected in the superstructure (authority file identifiers, canonized labels for elements, etc.).

**<a name="">TEI document</a>** = Within the edition, we use the standard of the Text Encoding Initiative (TEI) for data storage and long-term preservation. TEI documents are primarily used to store textual data, such as the critical text, transcriptions, manuscript descriptions, various indices, the commentary, and similar materials. Additionally, we use TEI to store the NavGraph, the second layer, and the coordinates of the zones annotated with Cadmus within the TEI document, together with the manuscript description.

**<a name="textversion">Text Version</a>**

 * Short Text Version = The shortest version of the Compendium's text, edited in the _critical text_ and attested in witnesses such as C2, K, C, and Kö. It forms the common textual basis of the other versions of the work, apart from individual copies reflecting scribal interventions. These versions (Interpolated, Expanded, or Extended) are recognizable by their characteristic types of modification, although their precise textual configurations vary across the manuscript tradition. Interpolations, expansions, and continuations may occur individually or in combination, and their content and extent could differ from witness to witness.

 * Interpolated Text Version = Short Text Version with additional, distinct text blocks (see _<a href="#interpolation">Interpolation</a>_).

 * Expanded Text Version = Short Text Version or Interpolated Text Version with additional text incorporated within existing text blocks.

 * Extended Compendium = Short, Interpolated, or Expanded Text Version continued beyond the life of Christ in various forms according to different needs and contexts, for example through lists of popes, kings, or emperors, universal chronicles, or combinations of these.

**<a name="">Text Block</a>** = A small section of the Compendium's text, almost always describing a single person, with some exceptions. Usually associated with a _node_ these short texts are visually formatted as small "blocks" so as to fit into the Compendium's graphic structure.

**<a name="">Textual co-transmission</a>** = Texts that appear together in the same manuscript (or on the same roll) as the Compendium.

**<a name="">Transcription</a>** = Semi-diplomatic transcriptions of single manuscripts to be shown with the _annotated manuscript_ facsimiles and used on the _2nd layer_ and _3rd layer_. 

**<a name="">Version</a>**  → see _<a href="#graphversion">graph version</a>_, _<a href="#textversion">text version</a>_.

**<a name="">Visual edition</a>** = Traditionally, scholarly editions are text-centric editions ( → _<a href="#criticaltext">critical text</a>_). But the Compendium is essentially a "visual" work. The visual edition first of all is the critical representation of the visual structure (and all elements of the work), the so called "_Navigational Graph_". From this 1st layer of the edition users get to a _2nd layer_ (dealing with sections of the work, _element groups_) and to a _3rd layer_ (dealing with all single elements).  
