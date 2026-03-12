# Luminance Tag Highlighter+ 2.5 Beta
Luminance Tag Highlighter is a fork of Emp++ Tag Highlighter 0.7.9

Emp++ Tag Highlighter .7x by allebady has been one of my most valued plugins. This rewrite started out as a few "minor" changes to alter some of the colors and category names to my liking. I then decided that maybe adding this color and naming configuration to the settings interface would be nice... and down the rabbit hole I went rewriting things, adding this and that. The primary ideas are all still here: It highlights tags, hides torrents with certain tags, hides useless tags, and more.  

Like anyone, I have certain preferences that don't quite fit into the default category listing. This version allows the end user to define their own categories and customize almost everything. 

# IMPORTANT
- I made this for me. It comes without warranty or support. I'll do my best to try and fix any reported bugs or add any requested features.  
- I tested this pretty thoroughly on empornium, happyfappy, and femdomcult. Homeporntorrents has been down, but it should work on any luminance based site (hence the name change). 
- I tested on all of the themes and, currently it works across them all. (Report if not) 
- Export and save your settings from 0.7 (or my 2.0 release) if coming from there - You can use that export to go back to 0.7.9 if it's not working as expected, or if you just dont like it. 
- I tested importing my 0.7.9 data a few times now... I found no issues. 
- You can also copy the space separated list from 0.7.x under each tab and import them that way if the import fails for 0.7.x exports. 

# Compatibility
Used heavily with the following userscripts without issue:
- Whatcd gazelle direct thumbnails
- Hoverbabe
- NoShitEmpornium

# Major Change Details:
All tag categories are generic with 7 primary categories and at least 2 children. Tags are "Tags1a, Tags1b, Tags1c, Tags2a, Tags2b etc." Whatever cutom name you assign is what you should see throughout the interface. "Liked", "Loved", "Blacklisted" etc.... 

## New Settings Page Layout

### General Page
- ---- **Torrent Options** ----
- **Tag Layout** - Allows you to adjust the way tags are displayed in many places from compact to roomy. 
- **Use Percent Bar** - The torrent listing page will display a bar showing the tag ranking positive vs negative %
- **Percent Bar HTML Tooltip** - Hoving on the percentbar will show a table of the positive / negative (good / bad) calulations. Disabling this will show basic info on hover. 
- **Use Opacity on Torrents** - All original code here. fades a row if the total tags negative (bad) % is high. 
- **Use Color on Torrents** - Will highlight torrents green or red based on overall positive / negative %. (Adjusts for dark vs light themes) Generally looks better on light themes. Considering adding user customizable color and saturation settings for this. 
- **Use Blacklist Notice** - If using the blacklist to hide torrents, this will display a notice that the torrent was hidden.
- **Blacklist Notice - Bookmarks** - If using the blacklist to hide torrents, this will display a notice that the torrent was hidden on the bookmarks page.
- **Blacklist Notice - Collages** - If using the blacklist to hide torrents, this will display a notice that the torrent was hidden on the collages page.
- **Hide torrents with Blacklisted Tags** - Because categories can now be renamed, this is actually "Tags7c" and the word "Blacklisted" is whatever you happen to name this. If you happen to reuse this, you may no longer want these hidden. This will toggle hiding these torrents. 
- **Hide Useless Tags** - Because categories can now be renamed, this is actually "Tags7d" and the word "Useless" is whatever you happen to name this. If you happen to reuse this, you may no longer want these hidden. This will toggle hiding these tags on the torrent details page. 
- **Disable Italic Tags (List Page)** - I dislike the italics font choice for tags. This disables that. 
- **Use Wider Layout (Widescreen)** - If you have a wide monitor, you may want to use that wasted space and allow the site to expand beyond the hard coded max. 
- ---- **Site Specific** ----
- **HappyFappy - Neutral Bubblegum Theme** - I prefer a light theme for the highlighting. HappyFappy only has one, and it's... not my preference. I remove the pink background, and the obnoxious (my opinion) header, and just make it a better (my option) light theme. Because this script runs AFTER page load, you see the pink for a second. It's an option based on my preference.


<img alt="image" src="https://hamsterimg.net/images/2025/12/15/image001ad5cb680d4b10.png" />


### Tag Styles
- **Name** - Define tag category names with the pencil icon. Use whatever names you prefer based on your own tastes.
- **Enable** - Enable / Disable the tags you want to use. Tags are still hierarchical. 7 primary, and each has 2 or 3 subcategories. This is necessary to limit the buttons on uncategorized tags. 
- **Hide** - Hide the buttons if you wish to save space without disabling the highlighting.
- **Value** - Custom rating for the percent bar, coloring, and opacity options. Rate any category from +20 to -20 to affect the torrent rating. 0 has no effect. 
- **Colors + Borders** - Set the background, text, and border colors. Set border weight and styles. 
- **Sample** - See a real-time sample of what your tags will look like. 

<img alt="image" src="https://hamsterimg.net/images/2025/12/15/image5ac4f43f48e80c77.png" />


### Tag List Manager
Tag list manager replaces the old top row tabs (one per tag category). It was getting too crowded. You now have buttons that match the category style. Press the button for a popup with the original functionality to list the tags in that category with the options to bulk add or bulk remove with a space separated list. 

You can filter the list for all categories, or just those you have enabled. 

<img alt="image" src="https://hamsterimg.net/images/2025/12/15/imagedfe05f06c1d513e0.png" />
<img alt="image" src="https://hamsterimg.net/images/2025/12/15/image221f51d4eab3740d.png" />


### Dupe Cleanup
Allows you to locate tags that are in more than 1 category and clean them up. The new code fixes this and it "should not" happen, but imports from 0.7 will most likely have duplicates due to the handling of that version. 

Any listed tags will allow you to pick the right category, and it will remove them from the others. 

### Import / Export
Allows you to backup your configuration (copy) or import configuration (paste)
You This should handle previous versions by keeping your names and using the old default colors. 
This is helpful when switching browsers or machines. 


## Other Features

### Main torrent listing page
- **Toggle Columns Button** - For smaller screens: Turn off columns you don't care about. Easily turn them back on. I turn off uploader, leechers, comments, etc... much of this is visible when you hover on the title. 

<img alt="image" src="https://hamsterimg.net/images/2025/12/15/image78523ebed793962c.png" />


### Torrent Details Page
- **Moved Tags and Cover Image** - This will move the Tags from a single list on the right, to the center of the screen in 3 columns. (I just found HappyFappy does some of this by default) 
- **Hide Tag Buttons** - For smaller screens + long tags. If you cant read the tag, turning of the buttons temporarily will help expose the full tag name. 
- **Refresh Button** - Mostly added for the "Hoverbabe" userscript. Hoverbabe adds camera icons to known actresses. Pressing refresh helps re-sort alphabetically, and icons sort before letters... so all known actresses sort first.
- **Useless Tags Move** - If you are using useless tags and set them to be hidden, they will move in and out of the hidden area when you set or unset them as useless. 

<img alt="image" src="https://hamsterimg.net/images/2025/12/15/imagece8ccdf2dc704c3e.png" />

<img alt="image" src="https://hamsterimg.net/images/2025/12/15/image1dff59ac0187a348.png" />


### Tags Page
- You can now go directly to the tags.php page and categorize your tags from there. For space, the buttons are hidden until you hit edit. When you edit, some columns are hidden to allow long tags to be read on smaller screens. 
- Synonyms are not currently supported. This is on my.. "maybe figure that out" list.  

<img alt="image" src="https://github.com/user-attachments/assets/c074c610-0f85-4d32-bddb-d82a856b451d" />

<img alt="image" src="https://github.com/user-attachments/assets/f63a828b-48cd-43d7-a07d-738730eb675f" />

## Minor features / fixes
- Settings is scrollable for smaller screens.
- Tags added to any category will remove that tag from any other categories to prevent dupes. Downgrading will add that tag back to parent category properly.
- Downgrading "Useless" makes that tag as uncategorized instead of "disliked". - Intentional
- Adding Tags should be handled properly with real-time update (only tested on Empornium) 

## Known Issues
- Setting or Unsetting tags as useless on torrent details page causes them to move immediately which means you have to find them in the list if you were not done. 
- HappyFappy Bubblegum theme fixes take a second to apply flashing pink background.
- Torrent Detail Page - Built-In tag sorting is disabled (Empornium) or causes issues like lost highlighting (HappyFappy).
- HappyFappy Torrent Detail Page - Tags sort alphabetically across rows (horizontally) instead of vertically. This is due to HappyFappy using its own 3 column layout. 


## To Do / Ideas (Maybe)
- Allow separate dark mode / light mode configurations and the ability to apply based on URL. For users who use different modes across sites.
- Allow users to configure colors for "Torrent Coloring" option. If a user wants purple to be good and yellow to be bad... I won't judge. This will allow the user to customize for different themes. 
- Detect the current theme and match the settings panel so the samples can be evaluated on a matching background.
- Potential options for synonyms on the tags.php page. 
- Hoverbabe fix - Sometimes when adding actresses to categories the Hoverbabe camera icon is included. Strip this.
- Considering adding another group of child tags so all 7 categories have 3 children / 4 total options. Now that the config page scrolls, this might work ok.





