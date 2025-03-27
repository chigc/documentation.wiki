# Visual Part 
_Teaser text about the General Idea_

## Navgraph [Andreas]
### Editorial Documentation & Rules

### Technical Documentation & Workflow
- preliminary sketchting of Navgraph done in Miro
- SVG Version of Navgraph
    - Basic SVG Elements are drawn and positioned in an SVG Editor (_Adobe Illustrator_)
    - resulting SVG export is processed via a _XProc/XSLT Pipeline_ to refine SVG Code and query metadata from central server
    - SVG and custom CSS are wrapped into a TEI-XML File (using _tei:xenoData_)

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

# Textual Part

## Critical Text [Agnese, Roman]
## Translation 