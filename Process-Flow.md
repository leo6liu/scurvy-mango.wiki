# Adding something to DB
user logs in
request goes to back end to pull that user's current profile data

# Updating Status
backend function will console that pull from mongodb and send to front end for display
populate drop down menu for options on all job prospects
drop-down menu triggers html request -> backend -> mongodb gets written to accordingly -> respond with status code (good or bad)

# Adding a New Company
Either add company manually or use a pull-down menu of existing companies (autocomplete would be nice but ambitious)
If new company -> write it to the companies db
Present pulldowns as appropriate
[IO 2022-04-15-13:33]

#Adding images for companies and users
Start out by using URLs for profile images if there is time at a later date use GridFs.
[ES 2022-04-15-14:15]