TOC
- [File Lists](#create-list-of-file-paths-and-names)
- [Extract Filters](#extract-filters)
- [Remove & Replace Filters](#remove--replace-filters)
- [New File Name](#create-new-file-name)

&nbsp;

## Create List of File Paths and Names
File Path: `C:\Test\Example.Title.(2010).01.The.Episode.Name.(1080p).[x265].mp4`  
File Name: `Example.Title.(2010).01.The.Episode.Name.(1080p).[x265]`

&nbsp;

## Extract Filters

### Original Name
`Example.Title.(2010).01.The.Episode.Name.(1080p).[x265]`

### Remove Period Spacing
`Example Title (2010) 01 The Episode Name (1080p) [x265]`

### Remove Year
`Example Title 01 The Episode Name (1080p) [x265]`

### Remove Episode Numbering
`Example Title The Episode Name (1080p) [x265]`

### Extract Title
`Example Title The Episode Name (1080p) [x265]`

Keep: `Example Title`  
Remove: `The Episode Name (1080p) [x265]`  

### Extract Episode Name
`Example Title The Episode Name (1080p) [x265]`

Remove: `Example Title`  
Remove: `(1080p) [x265]`  
Keep: `The Episode Name`  

&nbsp;

## Remove & Replace Filters

### Applied to Extracted Episode Names

Replace: `The` with `Test`  
Remove: `Name`  

Original: `The Episode Name`  
New: `Test Episode`  

&nbsp;

## Create New File Name

### TextBox Inputs
Title: `New Title`  
Year: `2018`  
Season: `5`  
Separator: ` - `  

### New Name
`New Title - (2018) - S05E01 - The Episode Name.mp4`