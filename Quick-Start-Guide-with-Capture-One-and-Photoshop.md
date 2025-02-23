# Quick Start Guide

## Basic Workflow Principle:
- Create a new contact sheet in Photoshop using **BOARD**.  
- Select one or multiple variants in Capture One and use **BOARDing** to export them into the previously created contact sheet.  

# Step by step guide

## 1. Start **Capture One**  

## 2. Start **BOARD**  
In Capture One, go to **Script menu > BOARD > BOARD** 
> or use your shortcut (default: `ctrl + option + command + L`).
 
## 3. Click on "Preferences"  

## 4. Set up the photographer's name

You can leave the other options for now...

![Screenshot of board preferences window](https://github.com/Igrekess/BOARD/blob/main/imgs/BoardPreferences.png)  

## 5. Click on "SAVE"  

## 6. Check the settings of your board 

![Screenshot of the main interface](https://github.com/Igrekess/BOARD/blob/main/imgs/MainBoard_Colored.png)  

## **Choose Photoshop**  

### 1. Board size & color  

a. Choose the unit (`px`, `in`, `cm`, `mm`).  
> **Default:** `px`  

b. Set the resolution in DPI.  
> **Default:** `300 dpi`  

c. Option to add a Drop Zone.  
> **Default:** `unchecked`  

d. Set the board dimensions (Width & Height) according to the chosen unit.  
> **Default:** `7680x4320` for an 8K board (if a Drop Zone is enabled, extra space will be added).  

e. Configure layout and margin colors in hexadecimal.  
> **Default:** `Dark gray (#202020)` for the layout and `white` for the borders inside the cells.  

### 2. Size of the cells  

**These sizes will be adapted to maintain the same ratio while fitting the board size.**  

a. Select from predefined presets or choose **"Custom..."** to create a custom setup.  
> **Default:** `"Custom..."`  

b. Define a custom setup:  
 * Choose the unit for the cells (`px`, `in`, `cm`, `mm`).  
> **Default:** `mm`  
 * Select the board layout type: **Spread** or **Single**.  
> **Default:** `Spread`  
 * Define the width and height of a cell. The width represents the total width; for a **spread**, you need to double the size of a page.  
> **Default:** `800x500` for a `4:5` ratio cell.  

### 3. Overlay above each cell (optional) 

a. To apply the same overlay above each cell:  
 * Select an overlay file with the same dimensions as a cell.  
   Supported formats: `png`, `tiff`, `psd`, `psb`.  

b. To apply different overlays above each cell:  
 * Select a folder containing the correctly sized overlay files.  
   Supported formats: `png`, `tiff`, `psd`, `psb`.  

> **Default:** `Empty`  

### 4. Number of cells  

a. Define the number of columns in the board.  
> **Default:** `4`  

b. Define the number of rows in the board.  
> **Default:** `3`  

c. Enable Photoshop guide lines in the board.  
> **Default:** `unchecked`  

### 5. Borders inside cells and spacing between cells  

**These sizes will be adapted to maintain the same ratio while fitting the board size.**  

a. Define the space between each cell in **Spacing Size**.  
> **Default:** `40`  

b. Define the size of the borders inside each cell.  
> **Default:** `20`  

c. Choose the unit for spacing and borders.  
> **Default:** `mm`  

### 6. Baseline for the board  

a. Define the baseline displayed in the bottom right corner of the board.  
> **Default:**  
   `[Photographer:]` + `[Name set in Preferences]` + `[Current Date]` + `[Session or Catalog Name]`  

> If the session name consists of three parts separated by an underscore (`XXX_YYYYYY_ZZZZZ`), BOARD will use the third part (`ZZZZZ`) instead of the full session name.  
> The baseline will then be formatted as:  
   `[Photographer:]` + `[Name set in Preferences]` + `[Current Date]` + `[ZZZZZ]`.  

b. Choose the size of the baseline text.  
> **Default:** `12`  

### 7. Logo for the board (optional)  

a. Select a folder to disable the option.  

b. Select a supported file to place a logo in the top left corner of the board.  
> **Default:** `Documents folder (option disabled).`  

### 8. Save with the name  

a. Define the name of the `psb` board you are about to create.  
> **Default:** **BOARD** will use the session or catalog name.  
> Example: If your session or catalog name is **"MYSESSION"**, the board file will be named **"BOARD_MYSESSION.psb"** or **"BOARD_MYSESSION.indd"**.  

### 9. Save to the folder  

a. Define the folder where the board will be saved.  
> **Default:**  
   - **For a session:** The board is saved in the session folder.  
   - **For a catalog:** The board is saved in the `Documents` folder.  

### 10. Click on "Create a New Board"  
Photoshop will automatically start if it is not already open, and a new board will be created.  

At the end of the process, a window will appear:  
- Click **"Save"** if you are satisfied with the result.  
- Click **"Modify"** to adjust the settings.  
- Click **"Cancel"** to terminate the process and close the Photoshop document without saving.  


## You have finish your first BOARD. Congratulation !

![An example of an empty board made with photoshop](https://github.com/Igrekess/BOARD/blob/main/imgs/BOARD_DEMO.png)

# IMPORTING PHOTOS INTO YOUR BOARD:

### 1. In Capture One, select one or multiple variants.  

### 2. In Capture One, go to **Script menu > BOARD > BOARDing** 
> or use your shortcut (default: `ctrl + option + command + D`).  

a. **BOARDing** will process the selected file(s) using the recipe named **"BOARD"**.  
> **Default output location:** `output folder/BOARD_JPEG`  

b. **BOARDing** will import the processed file(s) into the Photoshop board.  
> **By default, BOARDing will locate the first empty cell and place the file(s) there.**  
