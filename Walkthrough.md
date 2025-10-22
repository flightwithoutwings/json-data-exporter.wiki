# Walk-through

## Home Screen
Welcome to JSON Data Extractor!
![home screen](https://images2.imgbox.com/34/23/mRV63Mdv_o.jpg?download=true)

## Import HTML file
Future versions will utilize AI to intuitively import from any source. For now I used a poplar online shopping store. 
1. Find digital comic book on website (popular online shopping), press `ctrl+s` and chose save HTML only (wait until download complete. if you venture away it will cancel download). 
1. When file has downloaded, click box to import from file or drag and drop into square. Also single or batch upload!
1. Once you uploaded all you want, click extract data button
![image importer](https://images2.imgbox.com/2a/72/8hY4b4Ng_o.jpg?download=true)

## Data
Here is the data extracted from the HTML file. You can edit before exporting. Also if you batch upload, it wont show each data block. You will have to click the edit button next to the name of the comic book from the final export list (see below)
![exported data](https://images2.imgbox.com/e3/39/RMFB136u_o.jpg?download=true)

## Export List
Once you have the items you need you can export list. Before you go you can edit items or delete from list. 
![export list](https://images2.imgbox.com/f6/21/I1Lzu6ti_o.jpg?download=true)

## JSON object structure for export
Here is an example of what a blank JSON object of the data collected.

``` bash
{
  "title": "",
  "author": "",
  "year": "",
  "description": "",
  "imageUrl": "",
  "sourceUrl": "",
  "printLength": "",
  "fileSize": "",
  "id": ""
 }