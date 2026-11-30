The Geography of Art: Where Does the Met’s Collection Come From?

This project investigates the geographical distribution of textile objects in the collection of the Metropolitan Museum of Art and how the museum's collecting practices have evolved over time. Using publicly available collection metadata from the Metropolitan Museum of Art's Open Access dataset, the project examines the relationship between the geographical associations of textile objects and their accession years. Particular attention is given to the cleaning, standardization, and enrichment of geographical metadata to address inconsistencies and missing information within the dataset. Through interactive maps and data visualizations, the project explores geographical patterns, trends, and potential imbalances in the museum's textile collection.

Rationale Statement 

Museum collections reflect historical, cultural, and institutional decisions about which objects are acquired, preserved, and represented. Textiles are particularly interesting in this context because of their connections to cultural identity, craftsmanship, trade, and exchange across geographical boundaries. This project was motivated by an interest in understanding how the geographical representation of textiles within the Metropolitan Museum of Art has changed throughout its collecting history. Additionally, the project explores the challenges associated with museum metadata, particularly how inconsistent terminology and incomplete geographical information can influence the interpretation of collection data.

Workflow

- Libraries and tools: 
Python in a Jupyter Notebook, using Pandas for data manipulation and analysis and Plotly for interactive data visualization. 

- Data collection: 
Download the Metropolitan Museum of Art's Open Access CSV dataset.

- Data filtering: 
Isolate textile objects and select relevant descriptive, geographical, and accession metadata.

- Data exploration: 
Examine the dataset to identify missing values, inconsistencies, and variations in geographical terminology.

- Data standardization: 
Create a custom Python dictionary to standardize country names and geographical terminology while preserving the original metadata.

- Data enrichment: 
Infer geographical associations from the Culture field, where appropriate, when country information is missing.

- Data provenance: 
Document the source of geographical information to distinguish original metadata from inferred values.

- Data visualization: 
Use Plotly to create interactive geographical maps illustrating the distribution of textile objects.

- Data analysis: 
Examine geographical representation and changes in the museum's collecting practices over time based on accession years.

Future Uses 

The methodology developed for this project could be applied to other object classifications within the Metropolitan Museum of Art or to publicly available datasets from other cultural heritage institutions. Future research could compare the geographical representation of textiles across different museums, investigate acquisition patterns during specific historical periods, or incorporate additional metadata such as credit lines and acquisition methods. The geographical standardization dictionary could also be expanded to accommodate historical territories, regional identities, and more complex geographical associations. More broadly, the project could support research into collection representation, institutional collecting histories, and the quality and limitations of museum metadata.

Relevant Files

- textiles(1).ipynb — Jupyter Notebook containing the Python code used for data filtering, cleaning, geographical standardization, metadata enrichment, analysis, and interactive visualizations.
- textiles_cleaned.csv — Complete processed dataset containing 32,066 textile objects. Includes original collection metadata, standardized country names, geographical attribution types, alternative geographical associations, and the sources of geographical information.
- textiles_geographic.csv — Subset of the cleaned dataset containing 26,209 textile objects with identified geographical associations. Used for geographical and temporal analysis.
- country_counts.csv — Summary dataset containing 87 country entries, the number of textile objects associated with each country, and their percentage of the geographically identified collection.
- unmapped_countries.csv — Dataset containing 203 textile records whose original country metadata could not be standardized during the initial mapping process. Retained for further investigation and transparency.
- unmapped_cultures.csv — Dataset containing 3,510 textile records whose geographical associations could not be determined through their cultural metadata. Retained to document the limitations of the geographical enrichment process and support future research.
- Data Source: The original dataset is available through the Metropolitan Museum of Art's Open Access GitHub repository: https://github.com/metmuseum/openaccess
