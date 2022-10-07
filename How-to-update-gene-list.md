*To edit or update it is required to be a member of this project (questions contact petroskilp@gmail.com)
## Data structure

The column structure required by the file are:

* Protein-name
* gene-symbol
* gene-name
* ensembl-code
* gene-description
* splicing-references
* ncbi-link
* uniprot-link
* genecards-link
* string-db-link
* gtex-ens-version



## Steps to edit or add new genes to the worksheet:
1. Open shared google spreadsheet
2. Edit in the "atlas" tab, filling at least the mandatory columns listed above
3. Remove blank lines
4. Additional columns are fine, however these will be ignored for the site
5. Export spreadsheet "atlas" tab to csv
  * `File > Download > Comma Separated Values (.csv).`
![Print-screen how to download csv from google spreadsheet](https://github.com/PUCPR-BioInformatics/atlas/blob/main/img/posts/tutorial_download_csv.png?raw=true)
6. Rename the downloaded file to "`Atlas.csv`"
7. Open the repository on atlas github [https://github.com/PUCPR-BioInformatics/atlas](https://github.com/PUCPR-BioInformatics/atlas)
8. open the `_data` folder
9. Click on the button `Add file > Upload files` and choose the file "`Atlas.csv`" previously downloaded on step 5 and 6
![print-screen from github add new file](https://github.com/PUCPR-BioInformatics/atlas/blob/main/img/posts/tutorial_add_file.png?raw=true)
10. Add a "Commit" message like "Update gene list"
11. Click on button `Commit changes`
![print-screen how to commit new file](https://github.com/PUCPR-BioInformatics/atlas/blob/main/img/posts/tutorial_commit.png?raw=true)
11. Wait between 20 and 30 minutes for the site to be updated.
