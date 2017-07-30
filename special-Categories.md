SPECIAL CATEGORY 
---------	
	general information: 
	now each category index is available : Genres,Certification,Ratings,Title,Year,Set
	if each are independant (and react by there own) they couldn't be added at the homelist yet, but could be added in the menulist 
	if all of them are using the same eskins, you could list in the same userlist 
	
	implementation: 
	
	1) - edit settings.xml to add each userlist in  (under the eskin folder)  -  7 userlist are available
		<userlist>Genres</userlist>
		<userlist2>Certification</userlist2>
		<userlist3>Year</userlist3>
		<userlist4>Ratings</userlist4>
		<userlist5>Set</userlist5>
		<userlist6>Title</userlist6>
		<userlist7>lastname-a, ......</userlist7>
		
		or 
		<userlist>Genres,Certification,Ratings,Title,Year,Set</userlist>
		
		
	2) -  edit settings.xml to add each category you want to be displayed in the menulist 
		<menulist>Other,Genres,Title,Year,Set,Ratings,Certification</menulist>
		
		nothing to edit on the menu.control , each menulist are with the same aspect 
	
	3) - edit home.control to add each category you want to be displayed on the wall   (carefull to match with the userlist number) 
	<insert>
        <name>Genres</name>
		<info>userlist</info>
        <title>[:%genre:]</title>
        <originaltitle>genres</originaltitle>
		<action>PRELOAD</action>
	    <file>wallfull_genre</file>
	    <data>index</data>        
	</insert>
	.......
	<insert>
        <name>Title</name>
		<info>userlist6</info>
        <title>[:%title:]</title>
        <originaltitle>title</originaltitle>
		<action>PRELOAD</action>
	    <file>wallfull_title</file>
	    <data>index</data>
	</insert>