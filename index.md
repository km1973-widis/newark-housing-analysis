Newark Investor and Owner-Occupancy Analysis
Created by Kelly McQueston for Command-Line GIS 

<iframe src="Total_InvestorOwnership.html" height='500' width='500></iframe>

<iframe src="RenterOccupiedShare.png" height='500' width='500></iframe>

<iframe src="PropertyClassClassification.png" height='500' width='500></iframe>

For these maps, I used MOD IV data for the city of Newark. Through much analysis and identifying what makes an investor an investor, we were able to classify many of these parcels as Outside Investors, Newark Investors, Owner-Occupied, Park/Cemetery, Education/Faith, Government, Housing Authority, Park/Cemetery, and Others. This data was prepared and provided by the City of Newark for an analysis of the major players in Newark. This data is updated at least once a year, with local tax assessors updating it as needed throughout the year. 
This data was originally provided as an Excel sheet containing ownership information. It had no geometry field, but it did have a PAMS PIN that I could use to easily join the layers by parcel, as long as I had a Newark Parcel level. I then wanted to both mask the owner's name and aggregate the data to a larger field. This was done by simply dividing the total investors by the total number of parcels. 
