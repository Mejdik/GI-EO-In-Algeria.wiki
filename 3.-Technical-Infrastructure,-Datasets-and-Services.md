## Data Collection Platforms
Over the last decades, a substantial range of technical platforms and advanced surveying systems have been deployed, operated and continuously upgraded in Algeria as a means to empower the country with a solid ground to build and maintain a comprehensive geospatial ecosystem. We discuss in this Section the main deployed tools and systems.

### Earth Observation Satellites

Currently, ASAL is operating 3 observation satellites at low altitude, namely Alsat1B, Alsta-2A, Alsat-2B. The last two are twins forming a constellation shifted by 180° to increase timely coverage of the country. The former Alsat-1 satellite launched in 2002 reaches its end of life in 2010. Some technical specifications about these are given in the Table below.

| Satellite | Date of Launch | Orbit | Resolution | Bands | Swath | Revisit Time | Cameras |
| ---- | ---- | ---- | ---- | ---- | ---- | ---- | ---- | 
| Alsat-2A/ Alsat-2B | 2010/2016 | Sun-synchronous | 2.5m panchromatic and 10m multispectral | RGB and Infrared |17.5 km | 3 days | 2 with 17 km overlapping |
| Alsat-1B | 2016 | Sun-synchronous, altitude 670km | 24m spectral and 12m panchromatic | RG and Infrared | 140 km | - | - |

Alsat-2 has delivered from 2010 to 2016 over 40,000 imagery products, among which 75% cover areas inside the territory. Figures below shows two examples of images captured by this satellite. 

![eo-gi-alg-3](https://user-images.githubusercontent.com/61938896/152679768-85e1fa9a-a4ff-4331-9e90-e7554595497a.png)
*Image from Alsat-2A to show impact of wildfires*


![eo-gi-alg-4](https://user-images.githubusercontent.com/61938896/152679774-a189bfd8-648b-4780-a082-50a5bb0dad36.png)
*Image from Alsat2-A to estimate resource on green parcels*

Alsat-1B was designed to provide more flexibility to coverage of Algerian territory and also any point on the globe. Every point in Algeria can be covered in 29 days. Also, different levels of processing can be obtained, ranging from L0 (raw data) to L1T with precise geolocation and pansharpening.

![eo-gi-alg-5](https://user-images.githubusercontent.com/61938896/152679967-05e4589f-e978-451b-abbe-c3d72811d4d0.png)
*Alsat-2B coverage in Algeria*

### Geodesic and GPS Networks

Geodesic networks are operated and maintained by the [INCT](https://ggim.un.org/country-reports/documents/Algeria-2013-country-report.pdf). The national gravimetric network is composed of two subnetworks: (i) a fundamental network with 12 absolute points observed in 2011 with a mean accuracy of 1.5 μgal; (ii) a secondary network having 1985 points obtained by relative gravity measures and connected to a precise levelling network. These points are generally spread over every 30 km of national roads and maintained at a regular basis. Also, the general leveling network (N.G.A) covers to date 40,255 Kilometers with a mean relative accuracy at the centimeter order. 

With respect to GPS, INCT observed in 1998 in the context of the Tyrenean Geodetic NETwork project a zero order GPS network, where 12 points were observed and processed during 72 hours. The obtained accuracy was at the centimeter range. Another 8 points were also observed in June 2000 during one week resulting in an accuracy of decimeter range. The first order GPS network complements the North classical geodetic network. It is composed of 1180 points distant by 25 to 50 km. The observations were done using dual-frequency receivers during two hours. The relative accuracy of this network is about 3 cm. In 2013, 6 permanent GNSS stations were already installed and fully operational.

### Aerial Photography
Conducting aerial photography missions for cartography is also one of the main attributions of INCT. For this purpose, it operates two Beechcraft KING AIR B200 airplanes. The first acquired in 1996 in equipped with several analogical cameras to adapt different altitudes, while the second one acquired in 2011 in equipped with a digital DMC-I camera capturing high resolution images ranging 0.05 to 1m in RGB and near-infrared bands. Figure below shows the image scales depending on the observed latitudes.

![eo-gi-alg-6](https://user-images.githubusercontent.com/61938896/152680102-8da9b18d-84e4-4f2c-ac41-c55bee933b5e.png)
*Scales of images captured by aerial photography*

## Fundamentals Datasets
### Base Cartography
As with geodesic infrastructure and positioning systems, INCT is also the main national stakeholder for producing base cartography. Back in 1980, a dedicated program started to build regular topographic cartography at 1/50,000 and 1/200,000 scales to upgrade old obsolete cartography. Also, the Lambert conic projection system was abounded for the UTM system and new tiling map has been adopted. 

From 2007, INCT started updating base maps at 1/50,000 scale with the support of satellite images and aerial photography. This a continuous and long-term task where new techniques and tools, such as StereoAnalyst, are regularly introduced.  Tools to derive 1/200 000 scale maps from 1/50 000 data were also developed using generalization techniques. 

A wide range of topographic paper maps are currently available for sale upon a motivated request. Two scales are proposed for these: 1/50,000 for the northern part of the country and 1/200,000 for the southern part. Current limit for 1/50,000 coverage is set to the 34° parallel. Figure 6 shows the covered areas in the north. 
INCT’s catalogue includes also a number of thematic paper maps such as city maps, road maps, geological maps, relief maps, touristic maps, educational maps or Atlases. 

![eo-gi-alg-7](https://user-images.githubusercontent.com/61938896/152682729-b7d3abb6-dc56-40aa-b24f-6ab49cd4d1d5.png)
*Grid of areas covered by 1/50,000 topographic maps at the north; each cell corresponds to 0° 15' both in longitude et latitude*

### Digital Data 
INCT produces through photogrammetric surveys various types of thematic layers at 1/50,000 in vector format (e.g., Shapefiles, DXF) ready to use in GIS software. For example, topographic databases include 10 layers among which are hydrology, planimetry, orography, communication roads or and vegetation. Other databases have been digitized at three scales (1/200,000, 1/500,000, 1/1,000,000 ) from old paper maps providing thematic layers such as infrastructure networks, constructions, POIs, or altimetry. Maps in raster format is also proposed at different scales. 

![eo-gi-alg-8](https://user-images.githubusercontent.com/61938896/152682788-6dc5f23f-0259-4e4b-8c82-1efdfde8d1dc.png)
*Areas with available thematic layers*

## Standardization and SDI Activities
In recent years, standards have been acknowledged in Algeria as a fundamental means to sustain a larger adoption and usage of GI products. Under the authority of the ministry of industry, the IANOR (Institut Algérien de Normalisation) is the main body in Algeria responsible of developing, publishing and distributing industrial standards. It holds the secretaryship of the national council of standardization and the various affiliated technical committees. Standardization activities of geospatial data are included in the technical committee 01 responsible of essential services and norms. In parallel, the CNIG has established in 2018 a standardization committee <sup>[1](#myfootnote1)</sup> working closely with IANOR and composed of 11 representatives from geospatial data producers. 

The CNIG, on behalf of Algeria is an associate member of OGC and an observatory member of the [ISO/TC211 technical committee](https://www.iso.org/committee/54904.html) (Geographical Information/Geomatics). From 2018 to 2019, 35 ISO/TC 211 standards have been adopted as Algerian standards.

It is worth to mention that the CNIG has conducted recently a survey on the usage and adoption of standards among national stakeholders from public administration, data producers and HEI. Some results are shown below.

![eo-gi-alg-9](https://user-images.githubusercontent.com/61938896/152683712-770f9fbe-a542-490b-89be-5d2f69bd05ff.png)
*Survey on geospatial standards usage in Algeria*

![eo-gi-alg-10](https://user-images.githubusercontent.com/61938896/152683767-60688d3d-d6e7-4489-854a-8e438d91b467.png)
*Main barriers that impedes a larger adoption of GI standards*

We can notice that lack of incentive policies and lack of knowledge/capacities necessary to run the standards have been identified as the main barriers. As a consequence, the CNIG launched several initiatives aiming to ensure a larger dissemination of the standards, and organized several training sessions and vulgarization events. As a first step, a unified glossary of 420 words related to GI was edited in three languages in 2019. Also, the 24th National Day on Standardization organized by IANOR was devoted in 2019 to GI standards with the participation of several key stakeholders. The CNIG is planning to edit and publish several handbooks on the required features for GI data produced in Algeria and the best practices in the management of GIS projects.

The design and development of a national SDI in Algeria, named INDG (*National Infrastructure of Geographic Data*) is still in its early phases as the preparatory tasks started in 2019. The project is coordinated by the CNIG and includes the main national stakeholders from data producers (INCT, ASAL, Cadaster, National Order of Land Surveyors) and principal data users across several ministries. The thematic layers that will be part of the INDG are expected to be the following:
* Layer 1 : Topography
* Layer 2 :  Cadaster
* Layer 3 : Orthoimagery
* Layer 4:  Urban areas
* Layer 5:  Coasts
* Layer 6:  Water resources
* Layer 7:  Land use

The first component of the INDG to be deployed gradually from 2021 is the National Referential of Addresses. Besides the stakeholders cited above, other contributors are the [Ministry of Interior](https://www.interieur.gov.dz/index.php/fr/), [Ministry of Posts and Telecommunications](https://www.mpt.gov.dz/en) and URBANIS (Agency for Urbanism and Land Management of Algiers).

## EO/GI Services and Projects 

A number of projects on applications of EO and GI technologies for better management and timely supervision of natural resources or development programs have been undertaken in recent years in Algeria. Typically, they leverage public-public partnerships between data-producers, such as ASAL or INCT, on one side and different client organizations on the other. We discuss in the following the most prominent projects reported in public web resources, classified by activity sector. 

### Cadaster
[The National Cadaster Agency](https://www.an-cadastre.dz/) (ANC), under the authority of the Ministry of Finance, has conducted in recent years an ambitious project to build a nation-wide geospatial database of land ownership<sup>[2](#myfootnote2)</sup> . The developed GIS combines spatial features with ownership data at large scales ranging from 1/250 to 1/5000. The covered area is around 228,000 km2 (about 10% of the territory), which is quite substantial given that over 80% of the territory of Algeria is desert. The numbers of registered parcels and owners are 5,008,613 and 3,957,462, respectively. The main objective of this system is to offer timely and automated web delivery of highly-accurate cadastral documents to relevant authorized public and private parties for better management of lands and tenure issues.  

![eo-gi-alg-11](https://user-images.githubusercontent.com/61938896/152684175-a290669b-1d11-49b5-aedc-535c34bc5c64.png)
*Screenshot of the Cadaster GIS with property limits in red and construction limits in cyan*

Source of data are land registries, aerial photography from INCT and GPS surveys on the ground. Feature coordinates are compliant with the [ISO 6709 standard](https://www.iso.org/standard/39242.html) (adopted in Algeria as NA 18257). Combination of legal and geospatial data are then carefully reviewed and corrected at local antennas. Note that the conceptual model of the system is compliant with the [ISO 19152 standard](https://www.iso.org/standard/51206.html) (adopted in Algeria as NA 18275 on land administration, which specifies the rights, responsibilities and restrictions related to land (or water), and the corresponding geospatial components.

A [web portal](https://www.an-cadastre.dz/wathikacad/WathikaCad.php) to download official documents from the cadastral geospatial database was launched on January 2020. Current users are land experts, notaries and government property agencies. About 70,000 documents have been downloaded within the first month of service. Upon signatures of required legal agreements, access to the portal will be extended to other type of users, such as agricultural agencies and forestry services.

## Management of natural resources

We report here a number of pilot projects developing GI-based systems in the area of natural resource monitoring and exploitation across the country. PAGPA, one of 86 projects adopted in the PSN, is a project promoted by the ministry of fisheries. It brings together two data-producing agencies, INCT and ASAL, and the National Center for Research and Development of Fishing and Aquaculture. The main objective is to set up a unified framework of effective management of Algerian fisheries and to achieve sustainable exploitation of halieutic resources. For this purpose, a dedicated GIS was developed covering the 14 coastal Wilayas (i.e., Counties) starting with 6 pilots areas: Alger, Tipaza, Tlemcen, Mostaganem, Tizi-Ouzou, Skikda.  

![eo-gi-alg-12](https://user-images.githubusercontent.com/61938896/152684402-a62dc236-5354-4a75-bbcf-5d081f4f7e7d.png)
*Coverage zones of GIS for fisheries ([ASAL](https://asal.dz/?page_id=1023))*


Data from various sources have been used: topographic maps, digital elevation models, aerial photography, satellite orthoimages, trawling maps, hydrological profiles, and various sensors. The surface covered initially exceeds 50,000 square kilometers.

Another project worth mentioning aimed to study the potential of solar energy across the country. Started in 2013, it involved the ministry of energy and ASAL, and achieved two objectives: (i) development of an Algerian atlas of solar potential by scaling up the deployed radiometric network; (ii) identification of high-potential areas for the deployment of solar stations using satellite imagery and meteorological data over 10 years.

![eo-gi-alg-13](https://user-images.githubusercontent.com/61938896/152684555-e58dca84-0fc3-44d3-ad19-80b479f5fdcc.png)
*Atlas of solar energy ([ASAL](https://asal.dz/?page_id=1015))*

Exploiting EO technologies to promote agriculture in Sahara was also the purpose of a project conducted in 2013 involving the CDARS (Office for Development of Agriculture in Saharan Regions) and ASAL. The studied area was the Wilaya of El Oued where the following objectives were targeted: the recovery of the palm grove and extension of the oasis ecosystem; agro-pastoral development of surrounding zones.

A last project to mention in this category is related to the hydrological exploration in the basin of Tindouf by analysis and interpretation of optical and radar data. The project involving the ANRH (National Agency of Hydrological Resources) and ASAL was devoted to identify areas with large reservoirs of underground water. The fusion between optical and data images enabled the mapping of lineaments associated to rock fractures, which correspond frequently to high-potential hydrological areas. These data was further combined with a drilling database to classify individual zones as good, average or poor in terms of water capacity. 

#Disaster management and risk reduction

As the largest country in Africa with extremely variable geography and climate from the north to the south, Algeria is exposed to many natural risks, such as flooding, wildfires, earthquakes or desertification. Hence, natural disaster prevention and response was early identified as a top national priority where GI/EO technologies should provide a critical support. In the context of global warming, wildfires, as a seasonal phenomenon in the north of country with majors impacts on development and biodiversity, was the subject of many GI projects. In particular, a long-term ongoing collaboration between ASAL and the DGF (National Agency of Forests) is intended to closely monitor and delimit forest areas traversed by fire using Alsat’s high resolution imagery. 

![eo-gi-alg-14](https://user-images.githubusercontent.com/61938896/152684670-6c181444-8f5c-41ac-a059-1a9f18edd241.png)
*Weekly evolution of the affected areas in the region of Sebt (north-east of the country) in summer 2014 (from [Alsat-2A](https://asal.dz/?page_id=1255))*

Statistics brought by the DGF are fed to a GIS dedicated to wildfire prevention and response. The system is depicted in the following figure where various statistical and meteorological data are combined to derive a risk index for the region of Médéa ranging from low to high.

![eo-gi-alg-15](https://user-images.githubusercontent.com/61938896/152684673-4aa6817f-560f-4a74-a99e-72c65ec664ca.png)
*Derivation of wildfire’s risk indices from statistical and weather forecast maps ([ASAL](https://asal.dz/?page_id=1255))*

Moreover, several parts of Algeria are regularly a target of devastating flooding, which frequently result from overflows of major rivers on agricultural plains. Satellite imagery is extensively used to identify flood zones and apply efficient prevention measures. Figure below shows satellite images before and after a flooding event in the region of Aflou (Wilaya of Laghouat) where flood traces were identified on agricultural plots.

![eo-gi-alg-16](https://user-images.githubusercontent.com/61938896/152684677-28b0f37c-9d6b-4808-8f58-fa2b379898c6.png)
*Flooding damages on agricultural lands in the region of Aflou ([ASAL](https://asal.dz/?page_id=1225))*

Desertification is also a major threat to agriculture and food security in Algeria. A national map of desertification vulnerability was elaborated by CTS (ASAL) and the National Agency of Forest. Study area covers over 27 millions hectares in 12 Wilayas of the central steppe. Various types of base maps, climate data and satellite images were used to produce 1/200,000 land occupation, morphopedological, and silting maps. As shown in the Figure below, a vulnerability level was derived where hot colors correspond to more vulnerable areas.

![eo-gi-alg-17](https://user-images.githubusercontent.com/61938896/152684993-ea225e0e-97d3-4f85-a6d7-b8ce7ccb6820.png)
*Map of vulnerability level of desertification in the Wilaya of Tebessa ([ASAL](https://asal.dz/?page_id=1219))*

## Urban planning and infrastructure
In recent years, a number of GIS projects were undertaken to tackle issues related to urban planning and infrastructure development. The Ministry of Housing and Urbanism started in 2010 a large initiative to develop a GIS dedicated to the supervision of housing programs and urban planning instruments. The project was extended to 18 wilayas in 2011 after the system was successfully deployed on 12 wilayas in the first phase. Other projects executed by ASAL targeted specifically the issues of precarious and illegal housing in various parts the country. As shown in the figure below, a dedicated GIS gives precise counting and monitoring using satellite imagery. 

![eo-gi-alg-18](https://user-images.githubusercontent.com/61938896/152685096-8a00e1ff-0b16-4277-ae56-983a4ad8f4cc.png)
*GIS for monitoring extensions of urban areas ([ASAL](https://asal.dz/?page_id=1195))*

Finally, an ongoing collaboration between SONATRACH, the national oil company, and ASAL resulted in various outputs, such as: 
* A dedicated geodesic network based on GNSS. 
* A GIS supporting the control and management of oil and environmental facilities in the industrial park of Arzew, wilaya of Oran.
* 3D plans using the terrestrial lasergrammetry technique, 1/5000 maps and DEMs of the oil field of Bir-Sebaa, wilaya of Ouargla. 

![eo-gi-alg-19](https://user-images.githubusercontent.com/61938896/152685099-dca62a59-b49c-4e0c-8072-8e3430c0012a.png)
*Oil Facilities at the port of Arzew ([ASAL](https://asal.dz/?page_id=56))*


## References

<a name="myfootnote1">1</a>: Fethi Doukha, CNIG (2020): Algerian experience in the standardization of geospatial information, seventh meeting of UN-GGIM Arab state committee, Algiers 2020.

<a name="myfootnote2">2</a>: ANC (2020): National Agency of Cadaster, Management of large-scale geographic information, seventh meeting of UN-GGIM Arab state committee, Algiers 2020. [in Arabic]

