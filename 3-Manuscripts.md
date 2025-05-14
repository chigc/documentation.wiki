# Manuscript List, Identification and Location of Witnesses

Started with lists from 
* Piggin: https://www.piggin.net/stemmahist/petercatalog.htm
* FAMA: https://fama.irht.cnrs.fr/oeuvre/254331
* Mirabile: https://www.mirabileweb.it/title/compendium-historiae-in-genealogia-christi-title/685

## Elimination of witnesses
### Piggin's unverified manuscripts:
*  Copies of Historia scholastica (with Peter of Poiters noted as author of Actus apostolorum, not the Compendium historiae): Bad Gandersheim, Stiftsbibliothek, Ms. 249 (now Braunschweig, Evangelisch-Lutherische Landeskirche Braunschweig, Theologisches Zentrum, Bibliothek, 249); Frankfurt Stadt- und Universitätsbibliothek, Ms. Barth. 56, Ms. Barth. 109; Hannover, Niedersächsische Landesbibliothek, I 200; Hamburg, Staats- und Universitätsbibliothek, Petri 5; Köln, Historisches Archiv der Stadt Köln, W 254; Kremsmünster, Benediktinerstift, CC 347; Weimar, Herzogin Anna Amalia Bibliothek, Fol 489a; London British Library, Royal Ms 4 D VII, Stowe Ms 5; Oxford Bodleian Library, Ms. Lyell 70; Melk, Benediktinerstift, Cod. 44, Cod. 213, Cod. 561; München, Universitätsbibliothek, 2° Cod. ms. 80; New Haven, Yale University, Beinecke Library Marston Ms. 220
* Related texts that are not the Compendium: Aberystwyth, National Library of Wales, Brogyntyn Ms. II. 52; Cambridge, University Library, Dd. 3.55; London, British Library, Add MS 30509, British Library, Harley Roll C.9, British Library, Royal Ms 14 B VIII, British Library, Lansdowne Ms 456, British Library, Cotton Ms Otho D I, British Library, Kings Ms 395; Philadelphia, Free Library, Rare Book Department, Lewis E 202(continuation by Alban); Oxford, Bodleian Library, Ms Bodley 302 (diagrams and related text but no Compendium); Eichstätt, Universitätsbibliothek, Cod. st 205; München, Bayerische Staatsbibliothek, Clm 28514; Berlin, Staatsbibliothek, Ms. germ. fol. 947 (German chronicle); Heidelberg, Universitätsbibliothek, Cod. Pal. germ. 110 (Kurze Bibel III by Petrus Rosenheim); New Haven, Yale University, Beinecke Library MS 712.239 (French chronicle); Schlägl, Cod. Pl. 67; St Gallen, Stiftsbibliothek VadSlg Ms. 1000 (Utino); Praha, Národní knihovna České republiky, IV.D.17 (Lat. 671); Cambridge, MA, Harvard Houghton Library, Ms Typ 140 (Septenarium Pictum only); Girona, Arxiu Capitular, Hebr. no. 17 (seven-branched candelabrum only?); Tournai, Bibliothèque du Séminaire, Ms. 4 (diagrams from the Compendium but no Compendium)
* Duplicates: Halle, Universitäts- und Landesbibliothek, Hs. 12 B 14 (now Leipzig Apel 1); Wolfenbüttel, Herzog August Bibliothek, Cod. Guelf 113 Aug 2 (now Wolfenbüttel, HAB, 305 Blank); Baltimore, Walters Art Museum, W 404 or W 80 (now Paris, Bibliothèque Sainte-Geneviève, Ms. 1212); Genève, Bibliothèque publique et universitaire, Com. Lat. 113 (now Basel, Universitätsbibliothek, CL 113); Worchester Cathedral, Ms 342 (now Eton College 96)
* Beyond our scope (later dating): Poitiers, Bibliothèque Municipale, Ms. 380 (ca. 1650); Cambridge, Corpus Christi College, MS 313 (fragment of genealogy drawn in later, probably 17th c. hand on fol. 35v)
* Other (unclear why Piggin included it): Oxford, Bodleian Library, Ms Laud. Misc. 437

### New witnesses
* Searches: by title, author, incipit, keyword (i.e., Stammbaum Christi, Tableau généalogique) in individual catalogues and medieval manuscript platforms (manuscripta.at, handschriftenportal, e-codices, etc.)
* Searching in Historia scholastica mss
* References in literature
* References from colleagues

Documentation
* noted in msdesc (internal Note) whether the manuscript was "migriert von Piggin" (migrated from Piggin's list), and if not who located it [e.g., EG, LC] and where the information was found 

# Data Acquisition 

_Teaser about the Data acquisition and the various levels of completeness - Only Metadata, Metadata + Images, Metadata + Text + Images_


## Levels of Data acquisition and enrichment

In the context of data acquisition, 3 levels of acquisition can be identified. 

### Level 1: Capturing of Metadata - all Manuscripts

In a **first step, a metadata list** was created based on Piggin's list (link) and expanded to **include text-specific [e.g textversion] and art history-specific categories [e.g. diagram occurance]**. 
Soon the project **moved to metadata acquisition** with the help of a **customised Oxygen Framework** (see link). In order to not loose any progress with the switch, the a**lready gathered data was moved from the spreadsheet and transformed via TEIGarage (Link) and XSLT (link) to TEI**, where the information is stored in a **comprehensive Manuscript Description (msDesc)**. 
The framework was built on an questionnaire established by Team Tübingen and also incorporated **various indices** (see link) as well as the **superstructure ids** (see link) established in the course of the project to ensure consistent and uniform data. With the switch to working with the framework, a **git workflow** was also introduced, so that everyone involved can always work on the latest data and a version history is available.  


### Level 2: Visual Processing of Manuscripts with Cadmus - 14 selected Manuscripts

Based on [##@ELEANOR HALP <3], which was established through an art-historical lense,  the Compendium was classified in 6 different graph-versions (see also here). For this graph versions, 14 prototypical manuscripts were chosen. This decision was based on [##ELEANOR HALP <3].. Those manuscript were then processed with CADMUS (see here), and around all items of interest (e.g. Nodes, Texts, Diagrams, Pictures, Groups - see also superstructure) zones were drawn and the zones identified with the respective superstructure id. After all the zones were drawn, the data was exported as TEI and merged with the respective metadata, gathered in the step before. The drawn zones were exported as jpg and [.... ABLAUF FÜR DEN GAMS IIIF?... @Roman HALP]. 
This way it is possible, to use the manuscript snippets along different subpages of the Edition and ensure suficient interlinking between TEI data and image data. 

Various Levels of acquisition - Decisions on why (textual interesting manuscripts might differ from visual interesting etc.)
* What we have as list: 
- Metadata
- Images
- text

c)_Level 3: Transcription of Manuscripts_ 
## Metadata
* from Spreadsheet to TEI -  [Sina]
1. Brief Description of Worlflow [Link to framework etc.]
2. Needed Tech Stack 

*  Patterns for important data - dates, languages, PIDS, Sigla [Sina, Eleanor, Agnese]
* Link to ODD 

Lists 
_Teaser and short descriptrions of the various Lists with links to GAMS_
* Persons [Jakob]
* Archives [Jakob]
* Co-Transmissions [Sina, Eleanor]
* Diagrams [Eleanor]

## Image Annotation with Cadmus
_- Short Introduction on Cadmus_
_- Cadmus Selection Edition (Manuscripts)_
_- Cadmus Workflow [Roman]_
_- Link to Cadmus _



