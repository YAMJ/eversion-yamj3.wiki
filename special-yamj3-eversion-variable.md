

now available : 


	[:flagcertification:]   return the short country code (2 chars)  this could be used directly to display flags country image with [:flagcertification:].png 
	[:certification:] return the certification qualifier for each count by ex: TV-14 for US 
	[:country:]	 return the short country code (2 chars) of the movie
	
	implemented multi : 
	[:multi-/movie/awards/event/award-1-/award:]
	[:multi-/movie/awards/event/award-1-/award-won:]
	[:multi-/movie/awards/event-1-/event/award-nominated:]
	[:multi-/movie/awards/event-1-/event/award-year:]
	[:multi-/movie/awards/event[@name='Grammy Awards']-1-/event/award-won:]
	[:multi-/movie/awards/event[@name='Grammy Awards']-1-/event/award-nominated:]
	[:multi-/movie/awards/event[@name='Grammy Awards']-1-/event/award-year:]
	[:multi-/movie/subtitles/subtitle/subtitle-1-/subtitle-langugageFull:]
	[:multi-/movie/subtitles/subtitle/subtitle-1-/subtitle-languageFull:]
	
	added : 
	[:title,yamj3clean:]  suppress the :: added in the title for inside use 
	[:title,last1:]  return the last char in the title (last1 for 1 char , last2 for 2 char , ......)