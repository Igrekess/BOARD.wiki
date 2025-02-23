# Quick Start Guide

## 1. Start **Capture One**
## 2. Start **BOARD** 
Script menu/Board/Board or use your shortcut - by default ctrl+option+command+L)
## 3. Click on "Preferences"
## 4. Setup the photographers' name.
## 5. Click on "SAVE"

## 6. Check the settings of your board:

![Screenshot of the main interface](https://github.com/Igrekess/BOARD/blob/main/imgs/MainBoard_Colored.png)

**Choose Photoshop**

### 1. Board size & color:

a. Choose the unit (px, in, cm, mm). 
> By default: pixel

b. Set resolution in DPI. 
> by default: 300dpi

c. Option to add a Drop Zone. 
> by default: unchecked

d. Set the board dimensions (Width & Height)according to the unit you choose. 
>  By default: 7680x4320 for a 8k board (if there is a drop zone, it will add extra dimension) 

e. Configure layout and margin colors in hexadecimal. 
> by default a dark gray for the Layout 202020, and white for the border inside the cells.


### 2. Size of the cells:


**Those sizes will be adapted to keep the same ratio but fit the board size.**

a. Select from pre-defined presets or choose "custom..." to create a custom setup
> by default: "custom..." 

b. Define a custom setup:
 * Choose the unit for the cells (px,in,cm,mm)
> by default: mm
 * Define the type of board layout between Spread and Single
> by default: Spread
 * Define width and height for a cells. The width is the total width, for a spread you have to double the size of a page. 
> by default: 800x500 for 4X5 ratio cell. 

### 3. Overlay above each cell (optional):

a. if you want to set up the same overlay above each cell:
 * select an overlay file with the dimension of a cell. Supported format : png, tiff, psd, psb.

b. if you want to setup different overlays above each cell:
 * select a folder with the overlay files at the right dimension. Supported format : pgn, tiff, psd, psb.

> by default: empty

### 4. Number of cells:

a. Define the number of column(s) you want in the board
> by default: 4

b. Define the number of row(s) you want in the board
> by default: 3

c. Check if you want photoshop guide lines in the board.
> by default: unchecked

### 5. Border inside cells and spacing between cells:**

**Those sizes will be adapted to keep the same ratio but fit the board size.**

a. Define the space between each cell in Spacing Size
> by default: 40

b. Define the size of the borders inside each cell
>by default: 20

c. Define the unit for the spacing and the borders
> by default: mm

### 6. Baseline for the board:

a. Define the baseline that will be put on the bottom right corner of the board.
> by default the baseline will be formated with 
[Photographer :] + [Name define in preferences] + [date of the day] + [name of the session or catalog]

> if session name is set in three part separated with an underscore ( XXX_YYYYYY_ZZZZZ for example) BOARD will take the third part instead of the full name of the session, so the baseline will be : [Photographer :] + [Name define in preferences] + [date of the day] + [ZZZZZ]

b. Choose the size for the baseline
> by default: 12

### 7. Logo for the board (optional)

a. Select a folder to disable the option

b. Select a supported file to place a logo on the top left corner of the board.
> by default: the folder document, option is disabled.

### 8. Save with the name:

a. Define the name of the psb or the indd board you're about to create
> By default **BOARD** will use the name of the session or the catalog to define the name of the board psb or indd. If your session or catalog name is "MYSESSION", the psb or indd will be named by default "BOARD_MYSESSION" 

### 9. Save to the folder:

a. Define the folder where you want to save the board your about to create.
> By default: in the folder of the session, or in documents for a catalog.