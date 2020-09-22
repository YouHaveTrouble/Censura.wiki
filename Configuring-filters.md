<h2>How filters function</h2>

Plugin has 3 filters - light, normal and severe.

Filtered messages are checked in order of severe, normal, light.

Severe filter has priority and it's meant for racial slurs / highly offensive words.

Normal filter is checked if nothing is detected by severe filter. This one is designed for normal swear words.

Light filter is checked if nothing is detected by severe and normal filters. It's designed mostly for nsfw words.

If one of the filters detects a match, only its punishments will be acted upon. For ex. if normal filter detects a match - only normal punishments will execute.

ALL detections will cause the action to be cancelled, even if you don't set up any punishments!

<h2>How to add words to the filters</h2>
Open config.yml file in Censura directory. You should see "filter" section that contains light, normal and severe filters. Find the section you want to add the word to and simply type the word under "match" section. You will also need to add "exceptions" section for every word.

<h2>Exceptions</h2>
Exceptions are key to prevent false positives. If a word you add to the filter is contained within another, safe word, you can add that safe word to the exceptions list to have it filtered out before filters do their work. Be careful with adding exceptions, because a mistake can cause bypasses to appear. You can see an example of using exceptions in the <a href="https://github.com/YouHaveTrouble/Censura/wiki/Default-config">default configuration</a>