# Luminance Tag Highlighter+ 2.5 Beta
Luminance Tag Highlighter is a fork of Emp++ Tag Highlighter 0.7.9

Emp++ Tag Highlighter .7x by allebady has been one of my most valued plugins. This rewrite started out as a few "minor" changes to alter some of the colors and category names to my liking. I then decided that maybe adding this color and naming configuration to the settings interface would be nice... and down the rabbit hole I went rewriting everything over and over. The primary ideas are all still here.

Like anyone, I have certain preferences that don't quite fit into the default category listing. This version allows the end user to define their own categories and customize almost everything. 

# IMPORTANT
- I made this for me. It comes without warranty or support. I'll do my best to try and fix any reported bugs or add any requested features.  
- I tested this pretty thoroughly on empornium, happyfappy, and femdomcult. Homeporntorrents has been down, but it should work on any luminance based site.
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

<img width="1051" height="612" alt="image" src="https://hamster.is/images/2025/12/15/image98e76cf1487e0a0e.png" />
<img alt="image" src="https://hamster.is/images/2025/12/15/image98e76cf1487e0a0e.png" />


### Tag Styles
- **Name** - Define tag category names with the pencil icon. Use whatever names you prefer based on your own tastes.
- **Enable** - Enable / Disable the tags you want to use. Tags are still hierarchical. 7 primary, and each has 2 or 3 subcategories. This is necessary to limit the buttons on uncategorized tags. 
- **Hide** - Hide the buttons if you wish to save space without disabling the highlighting.
- **Value** - Custom rating for the percent bar, coloring, and opacity options. Rate any category from +20 to -20 to affect the torrent rating. 0 has no effect. 
- **Colors + Borders** - Set the background, text, and border colors. Set border weight and styles. 
- **Sample** - See a real-time sample of what your tags will look like. 

### Tag List Manager
Tag list manager replaces the old top row tabs (one per tag category). It was getting too crowded. You now have buttons that match the category style. Press the button for a popup with the original functionality to list the tags in that category with the options to bulk add or bulk remove with a space separated list. 

You can filter the list for all categories, or just those you have enabled. 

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

### Torrent Details Page
- **Moved Tags and Cover Image** - This will move the Tags from a single list on the right, to the center of the screen in 3 columns. (I just found HappyFappy does some of this by default) 
- **Hide Tag Buttons** - For smaller screens + long tags. If you cant read the tag, turning of the buttons temporarily will help expose the full tag name. 
- **Refresh Button** - Mostly added for the "Hoverbabe" userscript. Hoverbabe adds camera icons to known actresses. Pressing refresh helps re-sort alphabetically, and icons sort before letters... so all known actresses sort first.
- **Useless Tags Move** - If you are using useless tags and set them to be hidden, they will move in and out of the hidden area when you set or unset them as useless. 

### Tags Page
- You can now go directly to the tags.php page and categorize your tags from there. For space, the buttons are hidden until you hit edit. When you edit, some columns are hidden to allow long tags to be read on smaller screens. 
- Synonyms are not currently supported. This is on my.. "maybe figure that out" list.  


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

<img width="1371" height="722" alt="image" src="https://github.com/user-attachments/assets/e75e2c41-ab1c-4d0c-9872-808ac5f33809" />

<img width="1369" height="1026" alt="image" src="https://github.com/user-attachments/assets/c295cd27-34c1-420d-908f-9e4b32bc1333" />

<img width="1370" height="451" alt="image" src="https://github.com/user-attachments/assets/9b8efe79-1b4f-4806-83c3-288902ef5071" />

<img width="1392" height="597" alt="image" src="https://github.com/user-attachments/assets/e19e445f-e345-4081-a640-8533c1a38e1e" />

<img width="1034" height="857" alt="image" src="https://github.com/user-attachments/assets/b8fc511b-23f0-4d36-8847-efa5203e1e11" />

<img width="1035" height="628" alt="image" src="https://github.com/user-attachments/assets/90a0041d-b45c-4163-a187-af88945f99e9" />

<img width="1044" height="626" alt="image" src="https://github.com/user-attachments/assets/c074c610-0f85-4d32-bddb-d82a856b451d" />

<img width="1051" height="612" alt="image" src="https://github.com/user-attachments/assets/f63a828b-48cd-43d7-a07d-738730eb675f" />





