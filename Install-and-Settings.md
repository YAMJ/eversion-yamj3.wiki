--------------------
If you already have a Jukebox :

1) download yamj3_eversion.zip
2) unzip where you want this new jukebox 
3) update the configuration with the following instructions
4) inside the PCH navigate to the yamj3_eversion folder and press enter on eversion flash entry (eversion.phf)    

Configuration:
--------------
There are three required settings in the esettings.xml file:  
a) address and port of the YAMJ3 server  
	`<yamj3coreurl>http://127.0.0.1:8888/yamj3/</yamj3coreurl>`  

CHANGE the 127.0.0.1 address with the one where the YAMJ3 server is running   


b) adjust scanner/player translation paths  
	`<yamj3librarypaths>T:\video\Film\</yamj3librarypaths>`  
	`<yamj3playerpaths>file:///opt/sybhttpd/localhost.drives/NETWORK_SHARE/SYNO/video/Film</yamj3playerpaths>`    

change the library path to the root path where the YAMJ3 file scanner is fetching the video (-d option of the filescanner.cmd or .sh)  
change the player path to reflect the player mount corresponding to the library path (i.e. network_share) could be the same than the yamj playerpath  

c) server single query chunk size (optional, will default to 18)  
	`<yamj3chunksize>24</yamj3chunksize>`  

ideally equal to the maximal number of poster tiles on the movie screen (24 if wall configured as 3 rows 8 tiles each)
don't raise too much as eversion can run out of memory.


note for translation paths:  
	translation could be setted for many libraries , if so separate each of them with ',' and be carefull to set the same order with library and player   
	b) adjust scanner/player translation paths  
	`<yamj3librarypaths>T:\video\Film\,V:\video\Series\</yamj3librarypaths>`    
	`<yamj3playerpaths>file:///opt/sybhttpd/localhost.drives/NETWORK_SHARE/SYNO/video/Film/,file:///opt/sybhttpd/localhost.drives/NETWORK_SHARE/SYNO2/video/Series</yamj3playerpaths>`    
in this exemple Film and Series are stored on 2 network_share SYNO and SYNO2   

d)	eversion version is R3005    
	adjust inside jukebox/erversion/settings/esettings.xml (create this file if it doesn't exists)  
	`<eversion>R3005</eversion>`    

e) add a new paramter which allow eversion to call title , title_sort, title_original   
	`<yamj3preferedtitletype>title</yamj3preferedtitletype>`  
	this parameter is used in the yamj3 API to sort he title depending of the title type choosen,it's also used the fetch movie by letter   
	 by example:   
	`"the walking dead",id the is declared as strip.prefix`  
	`with title parameter "the walking dead" will be found under T`  
	`with title_sort parameter "the walking dead" will be found under W`  
	`with title_original parameter "the walking dead" will be found under T`  
	
	this independant of the :originaltitle: or :sorttitle: used in the eskin, which is used to display title,title_sort, title_original and doesn't change the sort option used in eversion_yamj3

f) add new value to select the number of days for new TV and movie, movie only, TV only   
	`<yamj3newdaysvideo>80</yamj3newdaysvideo>`  
	`this value to select the number of days for new TV and movie`  
	`<yamj3newdaysmovie>80</yamj3newdaysmovie>`  
	`this value to select the number of days for new movies,this value overwrite the newdaysvideo only for movie search`  
	`<yamj3newdaystv>80</yamj3newdaystv>`  
	`this value to select the number of days for new TV, this value overwrite the newdaysvideo only for TV search`   

g) add this value to display photo on detail page, true = display, false = no display,default = true  
	`<yamj3displayphoto>true</yamj3displayphoto>`  

h) add this value to limit the amount of people on detail page, -1 no limit, xx = number is the max number of people fetched, default is -1,no limit  
	`<yamj3maxpeople>-1</yamj3maxpeople>`  

