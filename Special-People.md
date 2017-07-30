---------
SPECIAL PEOPLE 
---------
	general information : 
   (People index is a hard place to go and the limitation of the eversion architecture need to find a workaround)  
	People index is now splitted in alphabetical people Index, to allow to shorten the amount of data fetched for each entry,   
	there is a new screen which list the alphabetical selector,  
	the lastname (now mandatory) is used to perform the selection,   
	click on the person photo to display all the video where he is referenced,  
	click on the video to select detail video (movie or series)   
	
	implementation:   
	it's implemented with the following steps   
	
	`1) - inside settings.xml (under the eskin folder), add the 26 entries  of <userlistx>lastname-x</userlistx> `
		`by exemple <userlist7>lastname-a,lastname-b,lastname-c,lastname-d,lastname-e,lastname-f,lastname-g,lastname-h,lastname-i,lastname-j,lastname-k,lastname-l,lastname-m,lastname-n,lastname-o,lastname-p,lastname-q,lastname-r,lastname-s,lastname-t,lastname-u,lastname-v,lastname-w,lastname-x,lastname-y,lastname-z</userlist7>`  
			
	`2) - create people.control under the eskin folder (the same folder than home.control) each entry need to be implemented in people.control`
	`for each alphabetical add `
	`<insert>						<!-- should be insert --> `
		`<info>userlist7</info>  	<!-- the same userlist than the userlist in settings.xml -->`
		`<action>PRELOAD</action>	<!-- should be a PRELOAD action -->`
		`<file>people.poster.fanart.bio2</file>		<!-- the eskin file to display the A search results --> `
		`<data>index</data>			<!-- should be setted as an index --> 					`
	`</insert>						<!-- clode the insert section -->`
	
	
	`3) - to display on the wall add to the home.control `
	`<item>						<!-- should be an item --> `
		`<name>People</name>		<!-- add to the wall -->`
		`<action>screen</action>	<!-- display as a new screen --> `
		`<title>[:%people:]</title> <!-- translate a you want in language setted in esettings.xml --> `
		`<originaltitle>people</originaltitle>  <!-- don't change the original name --> `
		`<file>thewall.people</file>		<!-- the file in the eskin which display the alphabetical available list --> `
	`</item> 					<!-- close the item section -->`
	
	`4) - to display on the menu list add in menu.control `
	`<!-- Add people entry to the menu list this need to install people mod --> `
	`<!-- the menupeople.eskins and mod the wallfull_people.eskins -->`
	`<item>						<!-- should be an item --> `
		`<name>People</name>		<!-- add to the menu -->`
		`<action>screen</action> <!-- display as a list , a screen above -->`
		`<title>[:%people:]</title> <!-- translate a you want in language setted in esettings.xml --> `
		`<originaltitle>people</originaltitle> <!-- don't change the original name -->`
		`<file>themenu.people</file>		<!-- the file in the eskin which display the alphabetical available list --> `
	`</item> 					<!-- clode the item section -->	`
	
	`5) - in the eskin segment (thewall.people.eskin) specify to use the people.control in the control section of the segment `
	`<segment>`
		`<name>menu</name>`
		`<control>[:@eskin:]categories</control>`
		`.....`
		`<tile>`
			`.......`
			`<image>`
				`<name>title_poster</name>`
				`<file>[:@media:]common/title/[:title,last1:].png</file>`
				`......`
			`</image>`
		`</tile>`
	`</segment>`
	
	- People entry could be added inside the home.control and menu.control independently 
	
	
	- inside detail movie / series each photo reference `<file>[:@jukebox:]People/[:person@name:].jpg</file>`  
     has to be replaced with `<file>[:photo:]</file>`  
	- inside the index  a new  argument could be used to display the photo `<file>[:photo:]</file>`  

	
	now available : 
					`[:person@name:]`  
					`[:person@job:]`  
					`[:person@index:] to use with <data> :  the id of the yamj3 person in the db `  
					`[:person@character:]`  
					`[:photo:]`  
					`[:person-Actor-1-photo:] return the photo (image) to 1rst actor in the video `  
					`[:sorttitle:]  return the title_sort field , which use the yamj3.strip.prefix list  `  
					`[:originaltitle:]  return the title_original field   `  
					
	when using the peoplemenu inside the eskin don't forget to add the control instruction   
	`<control>[:@eskin:]people</control>`