`goqur` data source is a CSV file with one row per Ayaha and a header. Each row has the following columns:
- Surah number
- Surah Arabic name
- Surah English name
- Surah Arabic type i.e. madani or makki
- Surah English type i.e. madani or makki
- Surah #ayahs
- Ayah number
- Number of Ayah words
- All tags: Arabic and English attributes to characterize the Ayah. 

The richer the attributes/tags are, the richer the results would be. This can be contributed to by bunch of people. Perhaps we would able to provide diferent search indices for different content.  

The main search document is therefore `Ayah`. Please see [auran-ayahs.csv](auran-ayahs.csv) for a sample source file. 

> The CSV file that is saved from Excel does not contain double-quotes on every field. There is a specific [[Prepare for Upload|Prepare for Upload]] tool that prepares the CSV file for upload `prepare-ayahs-4-upload.pd1`. 



