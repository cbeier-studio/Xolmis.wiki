There are various methods to import files into Xolmis, which vary based on the file's origin and format. Each option is outlined below.

# Import wizard

Working on it!

# Xolmis Mobile

Xolmis have a mobile companion, the [Xolmis Mobile](https://github.com/cbeier-studio/xolmis_mobile) app. It enables the collection of data in the field and its exportation in the form of text files, either in CSV or JSON format. Here is how to import these files in JSON format.

Begin by opening the import wizard located in the main menu: **File > Import > Xolmis mobile**. The dialog that opens should appear as shown below.

![Import Xolmis mobile](https://github.com/user-attachments/assets/ba62eaef-2782-449f-b0ee-ddc8beaf3a14)

Choose a file in the source file field. The file will be accessed and its content type displayed. If the content is an inventory, the specific inventory type will also be shown.

Choose the observer who gathered the data in the file. If the inventory type is a MacKinnon list, provide the sequential number of the list.

If the file contains inventory or nest data, it will prompt for a survey or nest, respectively. Should the survey or nest already exist in the database, locate and select it in the appropriate field. Otherwise, create a new entry by clicking the respective button, which will open a dialog to add a new record. If you select an existing record, click the **Next** button to proceed. If you have created a new record, it will advance to the next step once you save it.

![Import inventory data](https://github.com/user-attachments/assets/4a1a92d7-96a2-4051-b670-20a651655896)

The importation process will then commence and display its progress in the dialog. You can halt the importation at any time by clicking the **Cancel** button located at the bottom of the dialog.

Upon completion, the dialog will display the result, whether successful or not. If a problem occurred, no data will be saved. You may attempt the process again by clicking the **Try Again** button. Alternatively, you can save the import log by clicking the **Save Log** button to investigate the cause of the problem before retrying.

# eBird records

To import a file exported from the eBird platform, simply select the menu option **File > Import > eBird records**. This will open a dialog box to locate and select the desired file for import. Once the file is selected, the import process will begin and a message will be displayed upon completion. It is just that simple!

# Banding data

To import banding data in CSV format, select the menu option **File > Import > Banding Data**. This action will open the corresponding dialog.

![Import banding data dialog](https://github.com/user-attachments/assets/85af73b4-24f7-476c-9922-94704e51487e)

There are three types of banding data available for import. You must select at least one file to initiate the import, but you have the option to select all three. Once the import begins, the dialog will display the progress and results of the process.

# Nests data

Working on it!

# Geographical coordinates

Files containing geographical coordinates, such as KML and GPX files, can be imported and utilized across various tables in Xolmis via the **Coordinates Editor**.

Simply click on the menu option "Files > Import > Geographical Coordinates" and choose the file you wish to import. The system will display the progress and notify you upon completion. 
