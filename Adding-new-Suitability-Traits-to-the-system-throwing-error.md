**Issue:** Adding new Suitability Traits to the system throwing error<br>
**Type of Issue** System and Master Data Issue<br>

**Resolution(s):**<br>
1. Get the information about the new Suitability Traits to be added to the system<br>
2. Make sure the traits to be added to the system are already present on the system or they have similar **name** as existing traits.<br>
3. The google spreadsheet with required data should be formatted according to [this] (https://docs.google.com/a/jombay.com/spreadsheets/d/15OAL-ObJsQeZ5ylSn9rqmWXFJzcHlhH387DgFsxoOEw/edit?usp=drive_web) <br>
   1. Please take note of following things: <br>
5. **uid** column value should be blank for new traits. 
6. Set factor order according to last added trait on the system. This is the value that we have to set manually. This is always numerical value.
7. Set "parent" column value blank
3. Make sure you put right company ID and Company name in the import sheet.</br>
4. Create one assessment with newly added traits. Check all related data like PAGL, FNBD, Scorer logs etc. on the generated report.

**Precautions:**<br>
1. **Do not** delete these values if we are importing (modifying) existing suitability traits.<br>
2. Confirm with Product always before adding any trait(s) to the system<br>
3. Make sure you add the traits **always** to the system on Staging environment first. Once those are added onto the system successfully, follow the same practice to add those on Production environment.
