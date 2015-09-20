Configuration files are saved within the Oncoscape module from which they run. For example, see Oncoscape/inst/scripts/apps/oncoscape/runOncoscapeApp-7777.R
This first defines the app to run (scriptDir), user email for login (userID), datasets to load (current.datasets), and port to host (port), then launches Oncoscape within the browser.

	library(OncoDev14)
	scriptDir <- "apps/oncoscape"
	stopifnot(nchar(Sys.getenv("ONCOSCAPE_USER_DATA_STORE")) > 0)
	userID <- "test@nowhere.org"
	current.datasets <- c("DEMOdz")
	port <- 11005
	onco <- OncoDev14(port=port, scriptDir=scriptDir, userID=userID, datasetNames=current.datasets)
	if(Sys.info()[["nodename"]] != "lopez") 
	   browseURL(sprintf("http://localhost:%d", port))
	run(onco)
