When coding files in the mod please refer to the following standards:

## Comments ##
* Use comments frequently and wherever possible. Attach them at the start of your file, for every category, and every individual item. To serve this there are three comment types:
  * `#####-----> Infantry Techs by Greatexperiment <><> <><> <><> <><> <><> ( This is a comment for the top of the file )` 
  * `###---> Infantry Guns <><> <><> <><> ( This is a category comment for sections )`
  * `#-> 1936 Infantry Guns <><> ( This is a comment for individual items )`
* Comments should usually be attached to the code immediately beneath them so it's clear what it refers to, unless it's a file header or section comment.

## Formatting ##
* Indent all code blocks for maximum readability. 
* Add spaces between code sections, and double space between major elements
* Use 'Guide Files' for reference. These are marked as such in the header comments.

## Naming ##
* All names follow a certain order and generally look something like this:
  * `"r56_tech_infantry_paratroops_04"`
* Remember, the breakdown for a name is always:
  * `r56 _(mod prefix)_`
  * `type _(tech, idea, leader, etc.)_` 
  * `category _( naval, country, flag, etc. )_` 
  * `name _( stallion_riders, bob_bobson, etc. )_` 
  * `If applicable, add a number. Use two digit places ( 01, 02, 03 ) Note that 00 is reserved for root nodes in tech and country trees. Always start at 01 unless it's a root.` 
* Types are as follows:
  * `equip ( equipment )`
  * `idea ( ideas )`
  * `fl ( in-game code flag )`
  * `leader ( country leader or general )` 
  * `se ( scripted effect )`
  * `st ( scripted trigger )`
  * `tech ( technology )`
  * `var ( variable )`
  * `_var_ ( variable )`
