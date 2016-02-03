# Release 1.02
This is the 1.02 release of the Open DELTA suite.

#### New Features

The Windows installer is now bundled with the Java 1.7.0\_u55 JRE.

#### Bug Fixes
  * ISSUE 236 (on Google Code) - Hardcoding implicit state fails
  * ISSUE 250 (on Google Code) - Intkey unable to open some files form crustacea.net
  * ISSUE 251 (on Google Code) - Inconsistent taxon highlighting after character deletion.


# Release 1.01

This is the 1.01 release of the Open DELTA suite.

## Known Problems
  * ISSUE 140 (on Google Code) - PClass not implemented.
  * ISSUE 141 (on Google Code) - NSim not implemented.
  * ISSUE 205 (on Google Code) - Mac OS installer file associations don't work correctly.

## DELTA Editor Release Notes

#### New Features
None.

#### Bug Fixes
  * ISSUE 212 (on Google Code) - Export directives should warn if the dataset has not been saved
  * ISSUE 213 (on Google Code) - Open saved DELTA (.dlt) file
  * ISSUE 220 (on Google Code) - scrolling corrupted in grid view if header row is resized
  * ISSUE 243 (on Google Code) - Deleting character states associated with a controlling character causes editing problems


#### Known Problems
  * ISSUE 126 (on Google Code) - The import dialog exclusion filter doesn't seem to work correctly on Windows XP.
  * ISSUE 127 (on Google Code) - Opening an action set in the editor marks the data set as needing to be saved.
  * ISSUE 134 (on Google Code) - Pressing ESC in the attribute editor commits changes instead of cancelling them.
  * ISSUE 214 (on Google Code) - Missing keyboard shortcuts from DELTA editors
  * ISSUE 222 (on Google Code) - Coding an overlapping range in a directive can result in strange output
  * ISSUE 223 (on Google Code) - Errors in font size conversion in the DELTA Editor
  * ISSUE 228 (on Google Code) - Default "Centre in box" preference not respected by the image editor
  * ISSUE 232 (on Google Code) - Increase the size of the output window in Action Sets and make abnormal termination more prominent.
  * ISSUE 233 (on Google Code) - no scroll bar for states in grid view
  * ISSUE 234 (on Google Code) - unable to reopen dlt file
  * ISSUE 236 (on Google Code) - Hardcoding implicit state fails in DELTA editor
  * ISSUE 237 (on Google Code) - Character descriptions not matching in nexus files (+ two other issues)
  * ISSUE 238 (on Google Code) - Variant attributes not importing correctly
  * ISSUE 239 (on Google Code) - Impossible to rectify some errors in delta editor within open delta
  * ISSUE 244 (on Google Code) - Various DELTA Editor issues reported by Mike Dallwitz via DELTA-L

## Intkey Release Notes

#### New Features
None.

#### Bug Fixes
  * ISSUE 215 (on Google Code) - Error "Index 13, Size 13" when running input file
  * ISSUE 216 (on Google Code) - Text from intkey OUTPUT directives appears in output file in incorrect order
  * ISSUE 224 (on Google Code) - Newlines and semicolons in Intkey dataset titles cause problems with preferences
  * ISSUE 230 (on Google Code) - Some intkey datasets fail to load with a nullpointerexception.


#### Known Problems
  * ISSUE 156 (on Google Code) - Attempting to view character images when there are none causes issues in Intkey
  * ISSUE 163 (on Google Code) - Double click issues in Intkey
  * ISSUE 167 (on Google Code) - Font size in RTF reports
  * ISSUE 169 (on Google Code) - Hanging styles should be used in windows displaying hierarchical information
  * ISSUE 170 (on Google Code) - Integer values are sometimes displayed with a decimal point
  * ISSUE 174 (on Google Code) - When there is more than 1 level in a menu, the pop-up help is obscured by the next level
  * ISSUE 178 (on Google Code) - Cannot select states, characters, taxa using the keyboard
  * ISSUE 179 (on Google Code) - Cannot select from keywords and lists simultaneously
  * ISSUE 183 (on Google Code) - The character-notes window should be positioned away from the underlying dialog when possible
  * ISSUE 187 (on Google Code) - When any state-selection window is canceled, or a state-selection text window is closed, the focus should move to the next character
  * ISSUE 192 (on Google Code) - Should be able to selection multiple items with single clicks in state selection windows.
  * ISSUE 200 (on Google Code) - Popup windows have no options for maximizing or minimizing
  * ISSUE 204 (on Google Code) - RTF renderer does not centre text in some circumstances
  * ISSUE 217 (on Google Code) - Cannot append output to multiple files in Intkey

## CONFOR Release Notes

#### Bug Fixes
  * ISSUE 218 (on Google Code) - Incorrect formatting in tonatr output
  * ISSUE 225 (on Google Code) - tokey not excluding characters
  * ISSUE 226 (on Google Code) - tokey writing incorrect values for item abundances
  * ISSUE 242 (on Google Code) - ToInt in some cases writes character values to the wrong items

#### Known Issues
  * ISSUE 245 (on Google Code) - Various CONFOR issues reported by Mike Dallwitz via DELTA-L
  * ISSUE 136 (on Google Code) - page break directives not implemented (NEW LISTING PAGE, NEW PRINT PAGE, PAGE LENGTH)
  * ISSUE 137 (on Google Code) - DATA COMPRESSION not implemented
  * ISSUE 138 (on Google Code) - CHINESE FORMAT not implemented
  * ISSUE 139 (on Google Code) - INSERT UNCODED ATTRIBUTES not implemented
  * USE LANGUAGE not implemented
  * ALTERNATE LANGUAGES not implemented
  * ISSUE 219 (on Google Code) - EXCLUDE CHARACTERS directive corrupts
  * ISSUE 221 (on Google Code) - Omitted prefix due to LINK CHARACTERS not the same as CONFOR in some circumstances
  * ISSUE 235 (on Google Code) - confor tonex not producing correct Nexus file
  * ISSUE 240 (on Google Code) - inability to edit directive files
  * ISSUE 241 (on Google Code) - confor tonatsr generates individual .rtf files that will not display in Open-Delta Intkey


## KEY Release Notes

#### Bug Fixes
  * ISSUE 227 (on Google Code) - KEY fails to open dataset
  * ISSUE 231 (on Google Code) - Formatting errors with taxon names in tabulated KEY output
  * ISSUE 229 (on Google Code) - Open DELTA produces different KEY than original

# Release 1.0

This is the 1.0 release of the Open DELTA suite.

## Known Problems
  * ISSUE 140 (on Google Code) - PClass not implemented.
  * ISSUE 141 (on Google Code) - NSim not implemented.
  * ISSUE 205 (on Google Code) - Mac OS installer file associations don't work correctly.

## DELTA Editor Release Notes

#### New Features
  * ISSUE 212 (on Google Code) - Added a warning if exporting a dataset that has not yet been saved.

#### Bug Fixes
None.

#### Known Problems
  * ISSUE 126 (on Google Code) - The import dialog exclusion filter doesn't seem to work correctly on Windows XP.
  * ISSUE 127 (on Google Code) - Opening an action set in the editor marks the data set as needing to be saved.
  * ISSUE 134 (on Google Code) - Pressing ESC in the attribute editor commits changes instead of cancelling them.

## Intkey Release Notes

#### New Features
None.

#### Bug Fixes
  * ISSUE 210 (on Google Code) - User prompted to add dataset URLs to dataset index when the URL has already been added
  * ISSUE 59 (on Google Code) - Intkey hangs when loading remotely hosted images
  * ISSUE 33 (on Google Code) - Intkey character layout can be untidy

#### Known Problems
  * ISSUE 156 (on Google Code) - Attempting to view character images when there are none causes issues in Intkey
  * ISSUE 163 (on Google Code) - Double click issues in Intkey
  * ISSUE 167 (on Google Code) - Font size in RTF reports
  * ISSUE 169 (on Google Code) - Hanging styles should be used in windows displaying hierarchical information
  * ISSUE 170 (on Google Code) - Integer values are sometimes displayed with a decimal point
  * ISSUE 174 (on Google Code) - When there is more than 1 level in a menu, the pop-up help is obscured by the next level
  * ISSUE 178 (on Google Code) - Cannot select states, characters, taxa using the keyboard
  * ISSUE 179 (on Google Code) - Cannot select from keywords and lists simultaneously
  * ISSUE 183 (on Google Code) - The character-notes window should be positioned away from the underlying dialog when possible
  * ISSUE 187 (on Google Code) - When any state-selection window is canceled, or a state-selection text window is closed, the focus should move to the next character
  * ISSUE 192 (on Google Code) - Should be able to selection multiple items with single clicks in state selection windows.
  * ISSUE 200 (on Google Code) - Popup windows have no options for maximizing or minimizing
  * ISSUE 204 (on Google Code) - RTF renderer does not centre text in some circumstances

# Release Candidate 4

The Open DELTA Release Candidate 4 (RC4) release has been created primarily to address bugs identified via feedback on RC3 received from the community.

## Known Problems
  * ISSUE 140 (on Google Code) - PClass not implemented.
  * ISSUE 141 (on Google Code) - NSim not implemented.
  * ISSUE 205 (on Google Code) - Mac OS installer file associations don't work correctly.

## DELTA Editor Release Notes

#### New Features
None.

#### Bug Fixes
  * ISSUE 211 (on Google Code) - Treat as variant checkbox not updating character state unless other fields are changed at the same time.

#### Known Problems
  * ISSUE 126 (on Google Code) - The import dialog exclusion filter doesn't seem to work correctly on Windows XP.
  * ISSUE 127 (on Google Code) - Opening an action set in the editor marks the data set as needing to be saved.
  * ISSUE 134 (on Google Code) - Pressing ESC in the attribute editor commits changes instead of cancelling them.

## Intkey Release Notes

#### New Features
None.

#### Bug Fixes
  * ISSUE 198 (on Google Code) - The minimum size of taxon image windows is too large
  * ISSUE 199 (on Google Code) - Intkey image scaling issues
  * ISSUE 203 (on Google Code) - Images and RTF descriptions viewed from the Web are not cached
  * ISSUE 197 (on Google Code) - Multiple windows displayed via the ‘Taxon Information’ dialog are not automatically tiled
  * ISSUE 171 (on Google Code) - The displays generated by the ‘differences’ buttons should show non-overlapping differences in bold.
  * ISSUE 191 (on Google Code) - Fix double click in image selection windows
  * ISSUE 193 (on Google Code) - In a state-selection image window hotspots should be invisible
  * ISSUE 177 (on Google Code) - Double click required for selection of character
  * ISSUE 190 (on Google Code) - Should be able to double-click to select in text list selection windows
  * ISSUE 184 (on Google Code) - The state-selection dialog in Normal mode should have a reduced set of buttons
  * ISSUE 202 (on Google Code) - It should be possible to open a Web dataset by specifying a URL in the ‘Open’ dialog
  * ISSUE 161 (on Google Code) - Datasets index is not implemented
  * ISSUE 182 (on Google Code) - Incorrect fonts are used in image overlays
  * ISSUE 180 (on Google Code) - Options that require data files should be grey in the menus if data files are not present

#### Known Problems
  * ISSUE 59 (on Google Code) - Intkey hangs when loading remotely hosted images
  * ISSUE 156 (on Google Code) - Attempting to view character images when there are none causes issues in Intkey
  * ISSUE 163 (on Google Code) - Double click issues in Intkey
  * ISSUE 167 (on Google Code) - Font size in RTF reports
  * ISSUE 169 (on Google Code) - Hanging styles should be used in windows displaying hierarchical information
  * ISSUE 170 (on Google Code) - Integer values are sometimes displayed with a decimal point
  * ISSUE 174 (on Google Code) - When there is more than 1 level in a menu, the pop-up help is obscured by the next level
  * ISSUE 178 (on Google Code) - Cannot select states, characters, taxa using the keyboard
  * ISSUE 179 (on Google Code) - Cannot select from keywords and lists simultaneously
  * ISSUE 183 (on Google Code) - The character-notes window should be positioned away from the underlying dialog when possible
  * ISSUE 187 (on Google Code) - When any state-selection window is canceled, or a state-selection text window is closed, the focus should move to the next character
  * ISSUE 192 (on Google Code) - Should be able to selection multiple items with single clicks in state selection windows.
  * ISSUE 200 (on Google Code) - Popup windows have no options for maximizing or minimizing
  * ISSUE 204 (on Google Code) - RTF renderer does not centre text in some circumstances

# Release Candidate 3
The Open DELTA Release Candidate 3 (RC3) release has been created primarily to address bugs identified via feedback on RC2 received from the community.

## Known Problems
  * ISSUE 140 (on Google Code) - PClass not implemented.
  * ISSUE 141 (on Google Code) - NSim not implemented.
  * ISSUE 205 (on Google Code) - Mac OS installer file associations don't work correctly.

## DELTA Editor Release Notes

#### Bug Fixes
  * ISSUE 148 (on Google Code) - CONFOR does not recognise punctuation at end of a directive during data import
  * ISSUE 149 (on Google Code) - DELTA Editor does not recognise non-contiguous character numbers in CHARACTER NOTES directive
  * ISSUE 152 (on Google Code) - Editor problems with import and export of ITEMS file apparently due to very large text character content

#### Known Problems
  * ISSUE 126 (on Google Code) - The import dialog exclusion filter doesn't seem to work correctly on Windows XP.
  * ISSUE 127 (on Google Code) - Opening an action set in the editor marks the data set as needing to be saved.
  * ISSUE 134 (on Google Code) - Pressing ESC in the attribute editor commits changes instead of cancelling them.

## Intkey Release Notes

#### New Features
None.

#### Bug Fixes
  * ISSUE 150 (on Google Code) - Intkey deadlock when prompting for input while processing the startup file
  * ISSUE 151 (on Google Code) - Intkey prompting for input during startup when the original does not.
  * ISSUE 158 (on Google Code) - Should be able to delete character values by selecting no value in prompt then clicking OK
  * ISSUE 159 (on Google Code) - Best ordering should be recalculated when error tolerance is changed
  * ISSUE 160 (on Google Code) - Issue with controlling characters and inapplicability
  * ISSUE 162 (on Google Code) - Maximum number of recent datasets should be increased
  * ISSUE 164 (on Google Code) - Font sizing
  * ISSUE 165 (on Google Code) - Text in main pane touches left boundary
  * ISSUE 166 (on Google Code) - The limits on the position of the vertical pane divider should be relaxed
  * ISSUE 168 (on Google Code) - Font in output of SHOW command
  * ISSUE 172 (on Google Code) - The ‘Best’ and ‘Natural’ order buttons should be grey when not applicable
  * ISSUE 173 (on Google Code) - The ‘Information’ button should work when no taxa are selected
  * ISSUE 175 (on Google Code) - ‘Display CharacterOrder’ should default to ‘Natural’ in Advanced mode
  * ISSUE 176 (on Google Code) - ‘Display images’ should default to ‘Manual’ in Advanced mode.
  * ISSUE 181 (on Google Code) - Some directives incorrectly fail due to no dataset being loaded
  * ISSUE 185 (on Google Code) - Incorrect message when Identification complete
  * ISSUE 186 (on Google Code) - When a state-selection image window is closed the text version of the window should be displayed.
  * ISSUE 188 (on Google Code) - In ‘Natural’ order the focus should move to the next character after a character is used
  * ISSUE 189 (on Google Code) - Focus on first character when character order recalculated or identification is restarted
  * ISSUE 194 (on Google Code) - The ‘Illustrate Characters’ command doesn’t display the first illustrated character in the set
  * ISSUE 195 (on Google Code) - When a character is re-used, currently set states should be in the dialog
  * ISSUE 196 (on Google Code) - Issues with Display Images command
  * ISSUE 201 (on Google Code) -  Setting the size of the main window via ‘Window > Tile’ is not implemented

#### Known Problems
  * ISSUE 59 (on Google Code) - Intkey hangs when loading remotely hosted images
  * ISSUE 156 (on Google Code) - Attempting to view character images when there are none causes issues in Intkey
  * ISSUE 161 (on Google Code) - Datasets index is not implemented
  * ISSUE 163 (on Google Code) - Double click issues in Intkey
  * ISSUE 167 (on Google Code) - Font size in RTF reports
  * ISSUE 169 (on Google Code) - Hanging styles should be used in windows displaying hierarchical information
  * ISSUE 170 (on Google Code) - Integer values are sometimes displayed with a decimal point
  * ISSUE 171 (on Google Code) - The displays generated by the ‘differences’ buttons should show non-overlapping differences in bold.
  * ISSUE 174 (on Google Code) - When there is more than 1 level in a menu, the pop-up help is obscured by the next level
  * ISSUE 177 (on Google Code) - Double click required for selection of character
  * ISSUE 178 (on Google Code) - Cannot select states, characters, taxa using the keyboard
  * ISSUE 179 (on Google Code) - Cannot select from keywords and lists simultaneously
  * ISSUE 180 (on Google Code) - Options that require data files should be grey in the menus if data files are not present
  * ISSUE 182 (on Google Code) - Incorrect fonts are used in image overlays
  * ISSUE 183 (on Google Code) - The character-notes window should be positioned away from the underlying dialog when possible
  * ISSUE 184 (on Google Code) - The state-selection dialog in Normal mode should have a reduced set of buttons
  * ISSUE 187 (on Google Code) - When any state-selection window is canceled, or a state-selection text window is closed, the focus should move to the next character
  * ISSUE 190 (on Google Code) - Should be able to double-click to select in text list selection windows
  * ISSUE 191 (on Google Code) - Fix double click in image selection windows
  * ISSUE 192 (on Google Code) - Should be able to selection multiple items with single clicks in state selection windows.
  * ISSUE 193 (on Google Code) - In a state-selection image window hotspots should be invisible
  * ISSUE 197 (on Google Code) - Multiple windows displayed via the ‘Taxon Information’ dialog are not automatically tiled
  * ISSUE 198 (on Google Code) - The minimum size of taxon image windows is too large
  * ISSUE 199 (on Google Code) - Intkey image scaling issues
  * ISSUE 200 (on Google Code) - Popup windows have no options for maximizing or minimizing
  * ISSUE 202 (on Google Code) - It should be possible to open a Web dataset by specifying a URL in the ‘Open’ dialog
  * ISSUE 203 (on Google Code) - Images and RTF descriptions viewed from the Web are not cached
  * ISSUE 204 (on Google Code) - RTF renderer does not centre text in some circumstances

# Release Candidate 2
The Open DELTA Release Candidate 2 (RC2) release has been created primarily to address a serious problem with Intkey.

## Known Problems
  * ISSUE 140 (on Google Code) - PClass not implemented.
  * ISSUE 141 (on Google Code) - NSim not implemented.

## DELTA Editor Release Notes

#### New Features
  * The DELTA Editor will now restore the most recently selected Look & Feel on startup

#### Bug Fixes
  * ISSUE 145 (on Google Code) - Maximised internal frame on Mac OS still has a large drop shadow border.
  * ISSUE 144 (on Google Code) - Spurious validation error when opening Character Editor on Linux
  * ISSUE 41 (on Google Code) - Importing items into an existing data set is now supported.
  * ISSUE 142 (on Google Code) - The todis directive file wasn't being included in a new dataset due to an import error.
  * ISSUE 120 (on Google Code) - Actions - Results dialog has hardcoded english labels.

#### Known Problems
  * ISSUE 126 (on Google Code) - The import dialog exclusion filter doesn't seem to work correctly on Windows XP.
  * ISSUE 127 (on Google Code) - Opening an action set in the editor marks the data set as needing to be saved.
  * ISSUE 134 (on Google Code) - Pressing ESC in the attribute editor commits changes instead of cancelling them.

## Intkey Release Notes

#### New Features
  * ISSUE 143 (on Google Code) - Intkey imagepath a problem for site maintenance.

#### Bug Fixes
  * ISSUE 146 (on Google Code) - Not doing well with intkey.ink (intkey datasets with no heading or sub heading would not load).
  * ISSUE 147 (on Google Code) - Can't open recent files with spaces in the path or filename.

#### Known Problems
  * ISSUE 33 (on Google Code) - Intkey character layout can be untidy.
  * ISSUE 59 (on Google Code) - Intkey hangs when loading remotely hosted images.
  * ISSUE 99 (on Google Code) - Information panels' "Mulitple Images" button inoperative.

# Release Candidate 1
The Open DELTA Release Candidate 1 (RC1) release consists predominantly of bug fixes.
Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

## New Features
  * The implementation of the Key program has been completed.
  * The embedded JRE version has been updated to 1.6.0\_31

## General fixes
  * ISSUE 125 (on Google Code) - Removed .svn folder from installer.

## Known Problems
  * ISSUE 140 (on Google Code) - PClass not implemented.
  * ISSUE 141 (on Google Code) - NSim not implemented.

## DELTA Editor Release Notes

#### New Features
  * ISSUE 117 (on Google Code) - Long feature descriptions will be displayed in a tooltip if you hover the mouse over a character feature description.

#### Bug Fixes
  * ISSUE 36 (on Google Code) - Can't add new character in grid view when there are zero characters
  * ISSUE 37 (on Google Code) - Help is still missing
  * ISSUE 49 (on Google Code) - The character edit dialog can be closed, and the selected character can change even if a validation error is present.
  * ISSUE 50 (on Google Code) - Multistate characters with zero states are not validated
  * ISSUE 55 (on Google Code) - Add new states always adds to the end instead of highlighted position.
  * ISSUE 73 (on Google Code) - Exporting intkey directives with unix end of lines cause the original Inkey to crash.
  * ISSUE 89 (on Google Code) - The DELTA Editor should launch Intkey in a new process
  * ISSUE 96 (on Google Code) - Delta Editor import pre-selected home dir in wrong place.
  * ISSUE 97 (on Google Code) - Action Sets Panel doesn't sort columns when column headings clicked
  * ISSUE 108 (on Google Code) - deleting characters will affect layout for CONFOR
  * ISSUE 109 (on Google Code) - The editor export is not handling items / items.txt well.
  * ISSUE 114 (on Google Code) - Key not properly integrated with the DELTA Editor
  * ISSUE 116 (on Google Code) - Offer to link the .dlt file extension to the Delta Editor on install
  * ISSUE 118 (on Google Code) - Image Settings dialog sometimes opens too small
  * ISSUE 115 (on Google Code) - Images won't upload, image path can't be specified
  * ISSUE 123 (on Google Code) - Saving a DLT file on top of an existing DLT file is allowed and causes problems
  * ISSUE 124 (on Google Code) - Internal frame titles are not updated during the saveAs operation
  * ISSUE 129 (on Google Code) - taxon names don't redraw in matrix viewer while scrolling
  * ISSUE 130 (on Google Code) - "treat items as variant" causes items file and item outputs to be truncated for the variant and all subsequent items
  * ISSUE 131 (on Google Code) - tonatr confor directives leaves .rtf output file locked.
  * ISSUE 121 (on Google Code) - process cannot access file because another process has locked portion of the file
  * ISSUE 132 (on Google Code) - Triggering a validation error using the "next/previous" character spinner results in too many error dialogs
  * ISSUE 133 (on Google Code) - Attribute editors don't commit until "Enter" is pressed.
  * ISSUE 122 (on Google Code) - Issues with directives files validation


#### Known Problems
  * ISSUE 41 (on Google Code) - Delta Editor doesn't support importing Items into an existing data set.
  * ISSUE 120 (on Google Code) - Actions - Results dialog has hardcoded english labels.
  * ISSUE 126 (on Google Code) - The import dialog exclusion filter doesn't seem to work correctly on Windows XP.
  * ISSUE 127 (on Google Code) - Opening an action set in the editor marks the data set as needing to be saved.
  * ISSUE 134 (on Google Code) - Pressing ESC in the attribute editor commits changes instead of cancelling them.
  * ISSUE 142 (on Google Code) - 	Some directive file templates don't import correctly when a new dataset is created

## CONFOR Release Notes

#### New Features
  * DECIMAL PLACES has been implemented
  * PRINT ALL CHARACTERS has been implemented
  * ACCEPT DUPLICATE VALUES has been implemented
  * STOP AFTER ITEM has been implemented
  * OMIT LOWER FOR CHARACTERS has been implemented

#### Bug Fixes
  * ISSUE 122 (on Google Code) - Validation and error handling during directives parsing has been sign
  * ISSUE 83 (on Google Code) - Various issues with PRINT CHARACTER LIST (from Mike Dallwitz via DELTA-L)
  * Numeric attributes are now output in the same way as the original CONFOR during natural language translation (which is five significant figures (with no rounding of non-decimal digits) by default).
  * ISSUE 106 (on Google Code) - Duplicate APPLICABLE CHARACTERS/INAPPLICABLE CHARACTERS / DEPENDENT CHARACTERS error reduced to a warning.

#### Known Problems
  * ISSUE 136 (on Google Code) - page break directives not implemented (NEW LISTING PAGE, NEW PRINT PAGE, PAGE LENGTH)
  * ISSUE 137 (on Google Code) - DATA COMPRESSION not implemented
  * ISSUE 138 (on Google Code) - CHINESE FORMAT not implemented
  * ISSUE 139 (on Google Code) - INSERT UNCODED ATTRIBUTES not implemented
  * USE LANGUAGE not implemented
  * ALTERNATE LANGUAGES not implemented

## DELFOR Release Notes
No changes

## DIST Release Notes
No changes

## Intkey Release Notes:

#### Bug Fixes

  * ISSUE 100 (on Google Code) - In Intkey multiple images cannot be Cascaded, Tiled or Closed
  * ISSUE 98 (on Google Code) - Information panel's "Illustrations" and "Other" display doesn't tile or cascade
  * ISSUE 90 (on Google Code)  - Minor Intkey problem
  * ISSUE 77 (on Google Code) - Intkey web search
  * ISSUE 104 (on Google Code) - Inktey is not defaulting to iitems and ichars if FILE directives missing
  * ISSUE 113 (on Google Code) - Intkey: conflict between different characters using same control
  * ISSUE 112 (on Google Code) - Inkey doesn't resize large taxon images to tile in current window
  * ISSUE 76 (on Google Code) - Intkey online help
  * ISSUE 59 (on Google Code) - Intkey UI can be unresponsive when generating reports or loading files.

#### Known Problems
  * ISSUE 33 (on Google Code) - Intkey character layout can be untidy.
  * ISSUE 59 (on Google Code) - Intkey hangs when loading remotely hosted images.
  * ISSUE 99 (on Google Code) - Information panels' "Mulitple Images" button inoperative.

## Key Release Notes

  * ISSUE 101 (on Google Code) - The implementation of KEY has been completed.

# Milestone 10
The Milestone 10 (M10) release has progressed work on KEY, Intkey and CONFOR.  The DELFOR program has been implemented.
Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

## DELTA Editor Release Notes

#### New Features
  * Improved integration with CONFOR / Intkey / DIST / KEY.

#### Bug Fixes
  * ISSUE 64 (on Google Code) - Something is wrong with inapplicability checking after an import.
  * ISSUE 85 (on Google Code) - chars, items, specs only exported second time.
  * ISSUE 86 (on Google Code) - Intkey doesn't launch from the Editor if DELTA was installed with the .exe
  * ISSUE 87 (on Google Code) - Intkey DEFINE CHARACTERS / DEFINE TAXA are not imported / exported correctly.

#### Known problems
  * ISSUE 36 (on Google Code) - Can't add new character in grid view when there are zero characters
  * ISSUE 37 (on Google Code) - Help is still missing
  * ISSUE 41 (on Google Code) - Editor does not support importing chars or items into an existing data set.
  * ISSUE 49 (on Google Code) - The character edit dialog can be closed, and the selected character can change even if a validation error is present.
  * ISSUE 50 (on Google Code) - Multistate characters with zero states are not validated
  * ISSUE 55 (on Google Code) - Add new states always adds to the end instead of highlighted position.
  * ISSUE 73 (on Google Code) - Exporting intkey directives with unix end of lines cause the original Inkey to crash.
  * ISSUE 89 (on Google Code) - The DELTA Editor should launch Intkey in a new process

## CONFOR Release Notes
#### New Features
  * TRANSLATE INTO PAYNE FORMAT is now supported
  * TRANSLATE INTO HENNING86 FORMAT is now supported
  * PRINT SUMMARY is now supported.
  * Error handling has been improved.

#### Bug Fixes
  * ISSUE 61 (on Google Code) - problem: Action set: Translate into Intkey format (intkey.ink) not output correctly

#### Known Problems
  * Validation and error handling during directives parsing is not complete.
  * ISSUE 83 (on Google Code) - Various issues with PRINT CHARACTER LIST (from Mike Dallwitz via DELTA-L)
  * USE LANGUAGE not implemented
  * ALTERNATE LANGUAGES not implemented
  * page break directives not implemented (NEW LISTING PAGE, NEW PRINT PAGE, PAGE LENGTH)
  * PRINT ALL CHARACTERS not implemented
  * ACCEPT DUPLICATE VALUES not implemented
  * DATA COMPRESSION not implemented
  * STOP AFTER ITEM not implemented
  * OMIT LOWER FOR CHARACTERS not implemented
  * CHINESE FORMAT not implemented
  * INSERT UNCODED ATTRIBUTES not implemented

## DELFOR Release Notes
DELFOR has been implemented.  A change from the original DELFOR is that the items file is required as an INPUT FILE.  This change has been made in the reorder file included with the sample.

## Intkey Release Notes

#### Bug Fixes
  * ISSUE 79 (on Google Code) - Intkey RTF report dialog find menu.

## KEY Release Notes
KEY has been partially implemented.  The key can be created and printed but only a subset of the directives are implemented.


# Milestone 9

## General Release Notes:
The Milestone 9 (M9) release has progressed work on CONFOR, DIST, KEY and Intkey.

The DELTA software is considered an alpha release.  Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

## DELTA Editor Release Notes:

#### New Features
  * KEY, DIST and IntKey are integrated into the DELTA Editor action sets.

#### Bug Fixes
  * ISSUE 82 (on Google Code) - Date / Times in the Action Sets dialog are nonsense.
  * ISSUE 74 (on Google Code) - Missing expand all on right click menu in tree view.
  * ISSUE 67 (on Google Code) - RTF despace routine fails with unicode chars
  * ISSUE 42 (on Google Code) - Action Sets running original programs

#### Known Problems
  * ISSUE 36 (on Google Code) - Can't add new character in grid view when there are zero characters
  * ISSUE 37 (on Google Code) - Help is still missing
  * ISSUE 41 (on Google Code) - Editor does not support importing chars or items into an existing data set.
  * ISSUE 49 (on Google Code) - The character edit dialog can be closed, and the selected character can change even if a validation error is present.
  * ISSUE 50 (on Google Code) - Multistate characters with zero states are not validated
  * ISSUE 55 (on Google Code) - Add new states always adds to the end instead of highlighted position.
  * ISSUE 64 (on Google Code) - Inapplicable characters sometimes don't show up after an import.
  * ISSUE 73 (on Google Code) - Exporting intkey directives with unix end of lines cause the original Inkey to crash.

## CONFOR Release Notes
#### New Features
  * TRANSLATE INTO NEXUS FORMAT is now supported
  * TRANSLATE INTO PAUP FORMAT is now supported
  * TRANSLATE INTO HENNING86 FORMAT is now supported
  * PRINT UNCODED CHARACTERS is now supported.
  * Error handling has been improved.

#### Bug Fixes
  * ISSUE 63 (on Google Code) - Inapplicable bit not set in Intkey attributes
  * ISSUE 65 (on Google Code) - Intkey directives and binaries not being created via OpenDelta Editor and Confor.sh
  * ISSUE 68 (on Google Code) - INTKEY translation fails when encountering a numeric attribute coded with only a comment.
  * ISSUE 69 (on Google Code) - Spaces in the value of the CHARACTER FOR OUTPUT FILES result in errors in the INTKEY translation
  * ISSUE 75 (on Google Code) - CONFOR fails on real dataset
  * ISSUE 81 (on Google Code) - CONFOR RTF reports have spaces in the rtf header which MS Word doesn't like

#### Known Problems
  * Validation and error handling during directives parsing is not complete.
  * ISSUE 61 (on Google Code) - problem: Action set: Translate into Intkey format (intkey.ink) not output correctly
  * ISSUE 83 (on Google Code) - Various issues with PRINT CHARACTER LIST (from Mike Dallwitz via DELTA-L)
  * Output from EMPHASIZE CHARACTERS only partially correct.
  * TRANSLATE INTO PAYNE FORMAT not implemented
  * PRINT SUMMARY not implemented
  * USE LANGUAGE not implemented
  * ALTERNATE LANGUAGES not implemented
  * page break directives not implemented (NEW LISTING PAGE, NEW PRINT PAGE, PAGE LENGTH)
  * PRINT ALL CHARACTERS not implemented
  * ACCEPT DUPLICATE VALUES not implemented
  * DATA COMPRESSION not implemented
  * STOP AFTER ITEM not implemented
  * OMIT LOWER FOR CHARACTERS not implemented
  * CHINESE FORMAT not implemented
  * INSERT UNCODED ATTRIBUTES not implemented


## DIST Release Notes
#### New Features
  * DIST has been implemented.

## Intkey Release Notes:

#### New Features
  * All advanced mode directives have now been implemented, with the exception of the DIAGNOSE directive.

#### Known Problems
  * ISSUE 33 (on Google Code) - Intkey character layout can be untidy
  * ISSUE 59 (on Google Code) - Intkey hangs when loading remotely hosted images
  * ISSUE 60 (on Google Code) - Intkey UI can be unresponsi?ve when generating reports or loading files
  * ISSUE 76 (on Google Code) - Intkey online help yet to be implemented
  * ISSUE 77 (on Google Code) - Intkey web search yet to be implemented
  * ISSUE 78 (on Google Code) - Intkey window tiling, cascading and closing yet to be implemeted
  * ISSUE 79 (on Google Code) - Intkey RTF report dialog find menu yet to be implemented
  * ISSUE 80 (on Google Code) - Intkey RTF report printing yet to be implemented

## KEY Release Notes:

#### New Features
  * A basic implementation of key has been completed. The ABASE and REUSE values are currently ignored. Item adundances are currently ignored.

### Known problems
  * The character ordering chosen by the BEST algorithm is in some circumstances slightly different to that chosen by the legacy version of key.
> This problem is being investigated.

# Milestone 8

## General Release Notes:
The Milestone 8 (M8) release has progressed work on CONFOR and Intkey.  Some fixes were made to the DELTA Editor.

The DELTA software is considered an alpha release.  Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

## DELTA Editor Release Notes:

#### New Features
  * Help tooltips have been added to the directives file editor windows.
  * Action Sets now use the ported (Java) CONFOR when running CONFOR directives files.
  * ISSUE 44 (on Google Code) - Search menu missing from Editor

#### Bug Fixes
  * ISSUE 53 (on Google Code) - In grid view the tab key moves focus to the attribute editor.
  * ISSUE 54 (on Google Code) - Number the open windows in the DELTA editor.
  * ISSUE 56 (on Google Code) - Some status updates during export are missing.
  * ISSUE 57 (on Google Code) - Run directives file currently doesn't use the export directory.
  * ISSUE 58 (on Google Code) - Exporting a new data set doesn't work correctly.

#### Known Problems
  * ISSUE 36 (on Google Code) - Can't add new character in grid view when there are zero characters
  * ISSUE 37 (on Google Code) - Help is still missing
  * ISSUE 41 (on Google Code) - Editor does not support importing chars or items into an existing data set.
  * ISSUE 42 (on Google Code) - Action sets hooked up to old CONFOR/KEY/DIST
  * ISSUE 49 (on Google Code) - The character edit dialog can be closed, and the selected character can change even if a validation error is present.
  * ISSUE 50 (on Google Code) - Multistate characters with zero states are not validated

## CONFOR Release Notes
#### New Features
  * PRINT CHARACTER LIST is now supported
  * PRINT ITEM NAMES is now supported
  * PRINT ITEM DESCRIPTIONS is now supported
  * TRANSLATE INTO KEY FORMAT is now supported
  * TRANSLATE INTO DIST FORMAT is now supported
  * OUTPUT FORMAT HTML is now supported

#### Bug Fixes
  * Several fixes to the TRANSLATE INTO INTKEY FORMAT routine.

#### Known Problems
  * Validation and error handling during directives parsing is not complete.

## Intkey Release Notes:

#### New Features

  * "SEPARATE" character ordering
  * Describe report
  * Summary report
  * Other advanced mode commands

The majority of the advanced mode commands have been completed. See "Known Problems" below for a list of those that are yet to be implemented.

#### Known Problems

  * Help and context sensitive help are yet to be completed
  * ISSUE 33 (on Google Code) - Intkey character layout can be untidy
  * ISSUE 59 (on Google Code) - Intkey hangs when loading remotely hosted images
  * ISSUE 60 (on Google Code) - Intkey UI can be unresponsi?ve when generating reports or loading files

The following advanced mode commands are yet to be implemented:

  * DEFINE ENDIDENTIFY
  * DEFINE SUBJECTS
  * DIAGNOSE
  * DISPLAY ENDIDENTIFY
  * DISPLAY CONTINUOUS
  * DISPLAY IMAGES
  * DISPLAY KEYWORDS
  * DISPLAY INPUT
  * DISPLAY SCALED
  * DISPLAY WINDOWING
  * OUTPUT CHARACTERS
  * OUTPUT TAXA
  * OUTPUT DESCRIBE
  * OUTPUT SUMMARY
  * OUTPUT DIAGNOSE
  * OUTPUT DIFFERENCES
  * OUTPUT SIMILARITIES
  * OUTPUT COMMENT
  * PREFERENCES
  * SET DEMONSTRATION
  * STATUS

# Milestone 7

## General Release Notes:
The Milestone 7 (M7) release has progressed work on the DELTA Editor and Intkey.

The DELTA software is considered an alpha release.  Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

## DELTA Editor Release Notes:

#### New Features
  * Implemented the image settings dialog
  * Implemented directive file editing
  * Further work on import/export functionality


#### Known Problems
  * ISSUE 36 (on Google Code) - Can't add new character in grid view when there are zero characters
  * ISSUE 37 (on Google Code) - Help is still missing
  * ISSUE 41 (on Google Code) - Editor does not support importing chars or items into an existing data set.
  * ISSUE 42 (on Google Code) - Action sets hooked up to old CONFOR/KEY/DIST
  * ISSUE 49 (on Google Code) - The character edit dialog can be closed, and the selected character can change even if a validation error is present.
  * ISSUE 50 (on Google Code) - Multistate characters with zero states are not validated

## Intkey Release Notes:

#### New Features
  * Implemented taxon information dialog
  * Added support for remotely hosted datasets
  * Added tooltips for toolbar buttons and menu items
  * Reworked directive handling to support ?,?K,?L and ?S wildcards
  * Implemented DELETE, CHARACTERS and ILLUSTRATE TAXA directives
  * Basic implementation of the DESCRIBE directive
  * Fixed various image display problems

#### Known Problems
  * ISSUE 33 (on Google Code) - Layout of character state image overlays can be untidy

# Milestone 6

## General Release Notes:
The Milestone 6 (M6) release has progressed work on the DELTA Editor and Intkey.

The DELTA software is considered an alpha release.  Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

## DELTA Editor Release Notes:

#### New Features
  * Image Overlays can be added and edited.

#### Known Problems
  * ISSUE 15 (on Google Code) - Real numeric characters cannot be edited in locales with a ',' as a decimal separator.
  * ISSUE 16 (on Google Code) - no key combination to exit Complex-Attribute Editor pane
  * ISSUE 17 (on Google Code) - no key combination to exit Complex-Attribute Editor pane
  * Status updates during import and export are not complete.
  * The cimages and timages directives don't import correctly.
  * Import / Export could use further testing.
  * Hotspots cannot be edited using the dialog.

## Intkey Release Notes:

#### New Features
  * INCLUDE CHARACTERS directive
  * INCLUDE TAXA directive
  * EXCLUDE CHARACTERS directive
  * EXCLUDE TAXA directive
  * SET TOLERANCE directive

  * Characters and taxa can now be searched for in the main window
  * Support for character, taxon, keyword and startup images
  * Buttons can be defined and added to the toolbar using directives files


#### Known Problems
  * Datasets that are hosted on a remote server cannot be used.
  * Image notes and character notes are currently not displayed.
  * Switching to full screen mode when viewing a character, taxon or keyword image does not currently work correctly.
  * Some toolbar buttons defined using directives files may not function correctly due to the directives that they run not yet being implemented. In addition, there is currently no support for the directive wildcards ?, ?K, ?L, ?L1 and ?S. Any buttons that use these wildcards will not function correctly.
  * The text color of image overlays does not invert when the overlay is selected. Hence once an overlay is selected, its text will no longer be visible.


# Milestone 5

## General Release Notes:
The Milestone 5 (M5) release has progressed work on the DELTA Editor and Intkey.

There is now a Spanish language translation available.  (thanks to Roberto Castro-Cortes).

The DELTA software is considered an alpha release.  Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

## DELTA Editor Release Notes:

#### New Features
  * The character dependency editors have been implemented.
  * Character and Taxon images can be displayed including any included overlays.
  * The directive file export function has been implemented.

#### Known Problems
  * ISSUE 15 (on Google Code) - Real numeric characters cannot be edited in locales with a ',' as a decimal separator.
  * ISSUE 16 (on Google Code) - no key combination to exit Complex-Attribute Editor pane
  * ISSUE 17 (on Google Code) - no key combination to exit Complex-Attribute Editor pane
  * Status updates during import and export are not complete.
  * The cimages and timages directives don't import correctly.
  * Import / Export could use further testing.

## CONFOR Release Notes:

#### New Features
  * TRANSLATE INTO DELTA FORMAT has begun implementation.

#### Known Problems
  * The DECIMAL PLACES directive is not supported.
  * If the output file is changed between the items and chars files the last output file will win.

## Intkey Release Notes:

Intkey can now be used to conduct basic investigations. We would appreciate any feedback that the community has at this point.

#### New Features
  * BEST ordering of dataset characters has been implemented
  * DIFFERENCES report has been implemented

#### Known Problems
  * An out of memory exception will be thrown if the content of a differences report is too large
  * Differences report yields incorrect results when Intkey's match type option is set to "Subset". This is an advanced feature and is currently only evident when using the command text bar. This issue needs investigation.

# Milestone 4

## General Release Notes:

The Milestone 4 (M4) release has progressed work on the DELTA Editor and Intkey.

There is now a French language translation available. (thanks to Yves Braet).

The DELTA software is considered an alpha release.  Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

### Bug Fixes
  * ISSUE 11 (on Google Code) - Can't compile from source.

## DELTA Editor Release Notes:

#### New Features
  * The character editor is largely complete.
  * ISSUE 13 (on Google Code) - Select All and Copy Selected Including Headers missing
  * ISSUE 14 (on Google Code) - Character and state editing

#### Bug Fixes
  * ISSUE 12 (on Google Code) - Changing look and feel does not refresh existing views

#### Known Problems
  * Some warnings and validations are missing from the Character Editor.
  * New characters are created as unordered multistate by default.
  * States cannot be reordered using drag and drop in the Tree View.
  * The controlling attributes tab on the character editor is not complete.
  * The image related functionality on the Item editor is not complete.

## Intkey Release Notes
### New Features
  * CHANGE directive implemented
  * USE directive completed

Intkey can now be used to conduct a basic identification of a specimen. Character values can be entered/changed by double clicking on items in the _Available Characters_ and _Used Characters_ panes and following the prompts. Alternatively, _USE_ and _CHANGE_ commands can be entered into the command bar at the bottom of the application window.


---


# Milestone 3

## General Release Notes:

The Milestone 3 (M3) release has progressed work on the DELTA Editor, Intkey and CONFOR.

There is now a Czech language translation available. (thanks to Michal Manas).

The DELTA software is considered an alpha release.  Please make a copy of your existing DELTA data sets before accessing them with any of the Open DELTA programs.

## DELTA Editor Release Notes:

#### New Features
  * Items can be added / inserted / deleted using a right click menu on the tree and grid views.
  * Items can be reordered using drag and drop on the tree and grid views.
  * The attribute editor now supports undo and the behaviour of the enter key can be modified to change the selected item or character.
  * "Simple" attributes can now be edited inline in the tree view.
  * "Simple" multistate attributes can now be edited inline in the tree view or using the check boxes in the attribute editor.
  * Some tidy up of the look and feel (grid row heights, selection highlighting, single click editing).
  * Validation has been added to the item editor.
  * Some support for displaying and editing images to items has been added.  This remains incomplete.
  * The save menu item is only enabled when a dataset has been modified.

#### Known Problems
  * The image related functionality on the Item editor is only partially complete.


## Intkey Release Notes
### New Features

  * DEFINE CHARACTERS directive implemented.
  * RESTART directive partially implemented - optional switches not handled.
  * USE directive partially implemented - users can add values for characters through the command bar or by double-clicking on entries in the "Available Characters" pane. The "Available Characters" and "Used Characters" panes are updated when this is done.
  * Various user interface tweaks including the additional of the toolbar buttons to the "Available Characters" and "Available Taxa" panes.

## CONFOR Release Notes

#### New Features
  * The OMIT TYPESETTING MARKS directive is now supported.
  * The TYPESETTING MARKS directive is now supported.

#### Bug Fixes
  * ISSUE 10 (on Google Code) - default values for directives are now supported, but have not yet been specified for all directives.

#### Known Problems
  * Error detection and validation of DELTA files is not fully implemented.  Any errors encountered are likely to abort the program.


---



# Milestone 2

## General Release Notes:

The Milestone 2 (M2) release has progressed work on the DELTA Editor and produced initial prototypes of
the CONFOR and Intkey programs.
As per Milestone 1, M2 is an alpha release and should not be used with production data.  You should make
a copy of your existing DELTA data sets before accessing them with any of the
Open DELTA programs.

To reflect the additional programs included in M2, the packaging of the downloads have been modified:
  * The installers now install the programs: Intkey, CONFOR and the DELTA Editor.
  * The jar file distribution has been replaced with a .zip/.tar.gz distribution.
  * The JNLP launcher has been removed.



## DELTA Editor Release Notes:

### New Features:

  * Implicit values are displayed correctly (ISSUE 4 (on Google Code))
  * Characters made inapplicable are displayed correctly
  * New datasets can be created
  * DELTA text files can be imported into a new data set (only).
  * The user will be asked to if they want to save before closing a modified data set.
  * The Item/Taxon editor has been created, but item images are not yet supported.
  * Better support for Mac OS 10 menu bar.
  * Enter/shift Enter key in attribute editor advances/reverses selection. (ISSUE 9 (on Google Code))
  * Special characters can be entered using key combinations as per the existing editor
  * The recent file list appears on the File menu.
  * Copy/Paste menus implemented. (ISSUE 5 (on Google Code))
  * A new "Copy All" feature introduced to allow easy copy and paste into Excel. (ISSUE 5 (on Google Code))

### Bug Fixes:

  * ISSUE 3 (on Google Code) - Some non-letter symbols not displayed correctly in states
  * ISSUE 6 (on Google Code) - RTF formatting not displayed correctly
  * ISSUE 8 (on Google Code) - text not scrolling

## CONFOR Release Notes:

### New Features:

  * Supports the following directives:
    * NUMBER OF CHARACTERS
    * MAXIMUM NUMBER OF STATES
    * MAXIMUM NUMBER OF ITEMS
    * CHARACTER TYPES
    * NUMBERS OF STATES
    * CHARACTER LIST
    * ITEM DESCRIPTIONS
    * PRINT FILE
    * LISTING FILE
    * IMPLICIT VALUES

  * Partial support for:
    * TRANSLATE INTO (only NATURAL LANGAUGE currently supported, and only plain text output is produced)
    * PRINT WIDTH
    * OMIT REDUNDANT VARIANT ATTRIBUTES
    * INSERT REDUNDANT VARIANT ATTRIBUTES
    * INSERT IMPLICIT VLAUES


### Known Problems:

  * Error detection and reporting is not fully implemented. (i.e. errors will normally result in program termination).
  * Some directives (not listed above) are partially implemented and may produce incorrect results.
  * Typesetting marks are omitted regardless of whether the OMIT TYPESETTING MARKS directive is used.



## IntKey Release Notes:

### New Features:

  * Intkey data files can be opened and the characters and taxa displayed.
  * The advanced mode command interpreter functionality has been implemented.




---




# Milestone 1

The goals of milestone 1 of the Open DELTA project are:

  * To formally establish the project, including tool chain and build environment
  * To demonstrate and experiment with packaging and publishing options
  * Investigate and address some of the risk issues identified during the scoping exercise:
    * Java port of the slot file (`*`.dlt) backing store
    * RTF processing and editing
    * Context sensitive help system and "Tooltip" style assistance
    * Internationalization and Localization
    * Potential performance issues, including startup time, User Interface responsiveness and general processing performance.


For installation instructions see the [Installation Instructions](InstallationInstructions.md).

**Please note:** Milestone 1 is an alpha release, and should not be used with production data. You should make a copy of your existing Delta data sets before opening them with this version.


## DELTA Editor

### New Features

  * Existing .dlt files can be opened and viewed using the DELTA Editor. Both grid view and tree view attribute editors have been implemented.
  * Save and Save As are implemented
  * Simplified Chinese and Spanish languages. The current locale and language are taken from operating system settings, but can be overridden for demonstration purposes by supplying command line arguments when launching the jar file:
> To view Chinese captions, for example, launch the editor from the command line with the following command (assuming the jar file is in the current working directory):
```
   java -Duser.region=CN -Duser.language=zh -jar delta-editor-1.0-M1-with-dependencies.jar
```

> To view Spanish captions, use:
```
   java -Duser.region=ES -Duser.language=es -jar delta-editor-1.0-M1-with-dependencies.jar
```

**Note** Chinese and Spanish localisations have been chosen arbitrarily for demonstrative purposes. Please contact the project team should you be willing and able to contribute additional language translations.

  * Existing Taxon attributes can be edited, although state check boxes are currently read only
  * Help system (including context sensitive help) demonstration
  * Windows installer with or without a bundled Java Runtime Environment
  * Cross platform support.  Currently the application has been tested on Windows XP, Windows 7, Mac OS 10.6.6 (x86) and Ubuntu Linux.

### Bug Fixes
  * Issue 1 (on Google Code): 	Attached dlt file causes issues

### Known Problems
  * The Save menu item is not enabled only when a file has been modified.
  * Features are still missing from read only mode, including Controlling/Controlled Attributes, Implicit values, Mandatory values.
  * Items and Characters cannot be edited, added, re-ordered or deleted.