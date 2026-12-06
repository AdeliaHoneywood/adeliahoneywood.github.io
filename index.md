#### A little about me
I recently returned to school to retrain for a career in environmental science and completed a second bachelor’s degree at City University of New York where I designed an interdisciplinary degree in restoration ecology. I received a fellowship to work with a faculty mentor on a data-driven computational restoration model in R which I presented at four national and international conferences. I am now enrolled in the graduate certificate program in Earth Data Analytics at CU Boulder’s EarthLab. 

#### Education  
* [Professional Graduate Certificate in Earth Data Analytics](https://earthlab.colorado.edu/earth-data-analytics-professional-graduate-certificate), projected completion Summer 2027.
* Masters of Natural Resource Stewardship, Colorado State University, projected completion Summer 2028.  
* Interdisciplinary Bachelor of Science in Restoration Ecology, Magna Cum Laude, City University of New York, 2025

### Course Projects
#### I believe this Restored Urban Grassland Created Bird Habitat...
#### ... but my [Data Analysis](portfolio_posts/06_Final_Project_Portfolio_Post.html) Doesn't Show It

<img src="/img/savespa_iNat_CC0_steve_b.jpeg" alt="Savannah Sparrow" width="50%">
Photo: @stevestevens (iNaturalist / CC0)
<img src="../img/SCSP_and_Manhattan_twilight_Dec_2024_AHH_ crop2.jpg" width="50%">
Photo: Adelia Honeywood

Could I find a positive correlation between increased NDVI and counts of Savannah Sparrow (<i>Passerculus sandwichensis</i>) at Shirley Chisholm State Park, a 407-acre restored grassland on the Brooklyn waterfront? For decades before becoming a park, the site was two massive landfills. In 2002, it was capped and from 2004 – 2009 over [35,000 trees, shrubs, and native grasses were planted](https://parks.ny.gov/visit/state-parks/shirley-chisholm-state-park). It took another ten years for the park to open to the public in a phased opening from 2019 - 2021.

Grassland birds are the most endangered group of birds due to habitat loss (Rosenberg et al., 2019). New York City recently had an exciting example of the potential of restored urban grasslands to address this problem when three pairs of Sedge Wrens (<i>Cistothorus stellaris</i>), a state threatened bird that never nests on the coast, successfully bred in NYC for the first time in 60 years in Freshkills Park, a restored grassland in Staten Island that was once the world's largest landfill (Ramírez-Garofalo et al., 2021).

I hypothesized that I would find an increase in NDVI and an increase in Savannah Sparrow counts and that these would be correlated. However, I found no increase in NDVI, no increase in Savannah Sparrow counts, and no correlation. The problem was, that I was limited to bird observation data from 2021-2025 after the park opened to the public, which I tried to compare to NDVI of the same period. But, the biggest NDVI change was likely from 2004 to sometime before the park opened. So, I was comparing apples and oranges. Furthermore, my geographic area and number of years for the raster analysis were both pretty small.

[Read the full post](portfolio_posts/06_Final_Project_Portfolio_Post.html)







#### Interactive Migration Map of Least Sandpiper <i>Calidris minutilla</i>
[See the code](portfolio_posts/Least_Sandpiper_Code.html)
<embed type="text/html" src="portfolio_posts/migration_carto_demo_adelia.html" width="800" height="800">

For birders in New York City, July and August are shorebird migration! The best site for observing shorebirds in NYC is at [Jamaica Bay National Wildlife Refuge’s](https://www.nps.gov/gate/learn/historyculture/jamaica-bay-wildlife-refuge.htm) East Pond, an important stopover site for migrating shorebirds to refuel on their southward journey. The Least Sandpiper (<i>Calidris minutilla</i>) is a tiny sandpiper, 5-6 inches long, that dependably shows up in Jamaica Bay each summer associating with flocks of Semipalmated Sandpipers (<i>Calidris pusilla</i>) who tend to exponentially outnumber it.

Least Sandpipers migrate in a broad front across all of North America, breed in the Arctic, and winter from the southern U.S. into northern South America (Nebel & Cooper, 2020). Many migrating shorebirds along the east coast demonstrate elliptical migration, meaning the southbound journey to their wintering grounds likely takes place over the Atlantic Ocean, while their northbound journey typically occurs overland entering through the southern U.S.(McNeil & Burton, 1977; Nebel & Cooper, 2020). This is consistent with the fact that in New York City we see the most shorebirds in the summer and Least Sandpipers are rarely observed from November to March (eBird, 2021). 

The map bears this all out (except that there appears to be a gap in the data in June.) It shows higher numbers of observations of Least Sandpiper along the mid- to upper-Atlantic Coast in August and September than in April and May. Using the slider, the map hints at the fact that spring migration from the wintering grounds begins via the southern U.S. and spreads to the coasts, without a similar retreat to the central U.S. in the fall. Least sandpiper may be declining, especially along the east coast (Nebel & Cooper, 2020). Jamaica Bay National Wildlife Refuge is part of the [Gateway National Recreation Area](https://www.nps.gov/gate/index.htm) with coastal sites that are important stopovers for migrating shorebirds.

The map visualizes data from the [Global Biodiversity Information Facility (GBIF)](https://www.gbif.org/) and is based on human observations of occurrence of Least Sandpiper, not counts, from [iNaturalist](https://www.inaturalist.org/) Research-grade Observations. This data is joined to ecoregions from the [Ecoregions of the World Dataset](https://www.resolve.ngo/projects/ecoregions-world) published by RESOLVE.

>eBird. 2021. eBird: An online database of bird distribution and abundance [web application]. eBird, Cornell Lab of Ornithology, Ithaca, New York. Available: http://www.ebird.org. (Accessed: Date [e.g., February 2, 2021]).

>McNeil, R., & Burton, J. (1977). Southbound Migration of Shorebirds from the Gulf of St. Lawrence. The Wilson Bulletin, 89(1), 167–171. https://www.jstor.org/stable/4160890

>Miller, E. H. (1983). Habitat and breeding cycle of the Least Sandpiper (Calidris minutilla) on Sable Island, Nova Scotia. Canadian Journal of Zoology, 61(12), 2880–2898. https://doi.org/10.1139/z83-376

>Nebel, S., & Cooper, J. M. (2020). Least Sandpiper (Calidris minutilla), version 1.0. Birds of the World. https://doi.org/10.2173/bow.leasan.01

#### [75 years of rising temperatures at Jamaica Bay National Wildlife Refuge in New York City](portfolio_posts/Jamaica_Bay_Climate_Trend.html)
<img 
src="/img/nyc_temp_trend.jpeg"
alt="Plot of rising temperatures at Jamaica Bay National Wildlife Refuge since 1950">

The data for this graph was collected from [Climate Data Online](https://www.ncdc.noaa.gov/cdo-web/) published by NOAA's [National Centers for Environmental Information](https://www.ncei.noaa.gov/) from a monitoring station located at [JFK Airport](https://www.ncdc.noaa.gov/cdo-web/datasets/GHCND/stations/GHCND:USW00094789/detail) adjacent to Jamaica Bay National Wildlife Refuge in New York City. The station is rated as having 100 percent complete data since the inception of monitoring in 1948. The data shows that average annual temperatures have increased by 0.23&deg; C per decade, which is slightly higher than the global rate of warming since 1982 of [0.20&deg; C per decade](https://www.climate.gov/news-features/understanding-climate/climate-change-global-temperature).

According to the National Park Service, [Jamaica Bay has lost 72% of its coastal salt marsh](https://www.nps.gov/im/ncbn/jamaica-bay.htm) in the last 100 years. Climate change induced effects such as rising sea levels, increased frequency and intensity of storm events, and increased coastal flooding have contributed to the erosion of salt marsh and its replacement by open water. 

[See code and full post](portfolio_posts/Jamaica_Bay_Climate_Trend.html)

#### My first project using Python
Map of Prospect Park in Brooklyn, NY

<embed type="text/html" src="img/prospectpark.html" width="600" height="600">
