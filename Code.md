When coding files in the mod please refer to the following standards:

## Comments ##
* Use comments frequently and wherever possible. Attach them at the start of your file, for every category, and every individual item. To serve this there are three comment types:
  * `#####-----> Infantry Techs by Greatexperiment <><> <><> <><> <><> <><> ( This is a comment for the top of the file )` 
  * `###---> Infantry Guns <><> <><> <><> ( This is a category comment for sections )`
  * `#-> 1936 Infantry Guns <><> ( This is a comment for individual items )`

## Formatting ##
* Indent all code blocks for maximum readability. 
* Add spaces between code sections, and double space between major elements
* Use 'Guide Files' for reference. These are marked as such in the header comments.
* Bad Example:
>`infantry_gear ={
	start_year= 1938
	research_cost= 1.5
	folder= { name= infantry_folder 
	  position= { x=5 y=-1 }}		
	categories = { infantry_weapons }
	ai_will_do = { factor = 1 }
    category_light_infantry ={ soft_attack =0.05 recon = 0.50}	
	 on_research_complete ={ hidden_effect = {
	set_variable ={ r56_var_techpoints_type = 1}
	r56_se_techpoints_sort = yes} }}`>