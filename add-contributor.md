## Add yourself as a contributor

The first thing you want to do, is to make a little profile page for yourself. This is the page that definitions you add or edit will link to. It says your name, has a short bio, measures your progress in definitions added (and edited), and also tells how long you’ve been contributing to the Lexicon. 

Of course, this is something you only have to do once. If you already have a profile file, you can skip this step and go straight to adding your reference. 

### Make your personal `.md` file

Once you've forked the Lexicon's GitHub repo, and cloned it onto your own device, you'll find the profile files in the `_contributors` directory. Create a new markdown file there (or -- easier still -- duplicate [contribot's](https://raw.githubusercontent.com/WoutDLN/lexicon-scholarly-editing/main/_contributors/contribot.md), and modify the file from there). Name the file after your username, but be sure to use a [slugified](https://slugify.online) version (no symbols, diacritics, spaces, or capitalised letters): `your-username.md`.   

### Add the front matter

At the top of the new file, we'll need to add a [YAML](https://yaml.org) Front Matter block. This is a place where we can set some personal variables, in between two triple-dashed lines, that Jekyll (the software that generates the Lexicon website) will be able to access when it creates web pages. To learn more about how this works, [check out the Jekyll documentation website](https://jekyllrb.com/docs/front-matter/).

In my case, this Front Matter block looks like this:

```
---
username: Wout
name: Wout Dillen
position: Editor
joined: 2012-01-01
---
``` 

Copy this information into your new `.md` file, and adjust the variables to your personal situation. Choose a `username` (the most uniform choice here would be your first name), write out your full `name`, fill out your `position` as a `contributor`, and fill out today's date as the date you joined the Lexicon. This date is written in the `YYYY-MM-DD` format. 

### Write a short bio

When that's done, you can write a short bio under the front matter block. Just a couple of lines about yourself, usually your affiliation and job title, field of interest, that type of stuff. You can use regular [markdown](https://www.markdownguide.org) commands here to put in links, render text in italics, etc. 

### Done!

Save the file, stage, commit and (eventually) push your file, and that's it -- you're done! You've successfully added a profile page to the Lexicon, allowing us to reference your work on the website. You can now move on to [Step 2](https://github.com/WoutDLN/lexicon-scholarly-editing/wiki/add-reference): add your resource to the bibliography.

