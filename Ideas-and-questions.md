_This page is a collection of ideas and questions to be implemented or explored, categorized by relevance.\
Implemented points are marked with "DONE"._

> ### Relevance levels:
> Level 1: minimum viable product (MVP)\
> Level 2: stretch goal\
> Level 3: future work

### General guidelines:
> 1. as few files as possible
> 2. as simple and interpretable code as possible
> 3. should be good for long-term maintenance and continuing work
> 4. should have minimum installation and update steps

# System
### General
1. (L1) research existing plug-ins that work for both QGIS and ArcGIS - how do they do it? \
e.g. good testing, installation 

###  Frontend-backend communication
> 1. (L1) error messages from backend to frontend - how does it work? same for both software? 
> 2. (L?) transferring metadata (i.e. how to store CRS)?

### Distribution and installation
> 1. (L1) ensure no automatic version updates
> 2. (L1) ideally distribution through official marketplaces
> 3. (L1) how to make installation the easiest, no coding?

> #### GitHub/file organization
> > 1. ~~git submodules~~
> > 2. (L1) subfolders? separate backends?

### Testing Criteria
> 1. (L1) two frontends support the same functionality
> 2. (L1) (front end reliability - how?)

### Decided by Team
> 1. Target Tools:
> > 1. using models (L1): implement semantic segmentation as proof of concept.
> > 2. training models (L3)
> > 3. testing models (L3) 
> 2. GUI elements (3):
> > 1. (L1) Data: input (images), output (naming, path)
> > 2. (L1) Model: drop-down list
> > 3. (L3) Trainer: parameters & options (e.g. data loader)



# ArcGIS Pro 
1. ..
2. ..

# QGIS
1. (L1) research existing most popular plug-ins - how do they do it? \
e.g. good testing, installation
2. (L1) torchgeo importation, python env. - does it work? can be merged with Arcgis?
3. (L1) QGIS has an official place in METADATA to document plugin dependencies - does this mean there's an official way to use it?
4. (L1) look into distribution through QGIS marketplace (official repo) - updates, installation process etc.

# (Backend)
1. ..
2. ..




