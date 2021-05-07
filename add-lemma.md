## Add a lemma to the Lexicon

Once you've [added your source to the Lexicon's bibliography file](https://github.com/WoutDLN/lexicon-scholarly-editing/wiki/add-reference), we can move on to the specific definition you want to add to the Lexicon. The first thing that definition will need, is a lemma. This is the entry that will group together all definitions of the same concept on a single page. If your definition's lemma is already in the Lexicon, great. Just take note of it (you can look it up in the `_lexicon` directory, and copy the relevant lemma's `name` variable that you'll need in the next step). If the definition's lemma is not added to the Lexicon yet, the following will explain how you can do just that. 

### Create a new lemma file 

Once you've forked the Lexicon's GitHub repo, and cloned it onto your own device, you'll find the Lexicon's lemmas in the `_lexicon` directory. Create a new markdown file for your lemma. For the filename of your new markdown file, just use the lemma itself, in lower case. If the lemma is a compound, capitalise the first letter of the second word (and any subsequent word) in the compound. A good example here is the lemma `digitalLibraryProject.md`. If the word is an abbreviation (such as TEI, DTD, HTML, etc.), you can just use all caps in the file name (e.g. `TEI.md`). 

### Write the lemma's front matter

Like the [contributor](https://github.com/WoutDLN/lexicon-scholarly-editing/wiki/add-contributor/) and [definition](https://github.com/WoutDLN/lexicon-scholarly-editing/wiki/add-definition/) files, lemma files need YAML front matter. In fact, that's all the lemma file will consist of. YAML front matter is written in between two triple dash `---` lines, and consists of valuables with their values. 

#### name
The only necessary variable here is `name`, which provides the lemma's name, written in full. This is the name that will be called in each of its definition's front matter, and also determines how the lemma will be listed in the Lexicon. Again, please use lower case here, and make sure you don't use colons (`:`) or commas (`,`). You can split up compounds to their individual words, and lower case each of those words too. For `digitalLibraryProject` that would be:
```
name: digital library project
```

If the word is an abbreviation, it's good practice to put the expanded version in `(`parentheses`)`. Like with `HTR.md`:
```
name: HTR (Handwritten Text Recognition)
```

#### name_diacritics
If the lemma you're trying to add to the lexicon includes diacritical signs in its name, we make a distinction between the lemma's `name` (using no diacritical signs), and its `name_diacritics` (which does include the diacritical signs). This is to make sure the diacritical signs do not mess with the alphabetical order of the entries in the Lexicon. A good example would be that of `ecritureAProcessus.md`:
```
---

 name: ecriture a processus
 name_diacritics: écriture à processus
 categories: [Genetic Criticism]
 tags: [processus-programme]

---
```

#### categories and tags
As the example above already illustrates, lemmas can have categories and tags too. Thus information is used for constructing categories that group lemmas together, and for listing so-called 'related terms'. You can make some suggestions here, but they will always be assessed by the general editor -- especially because they need to be exactly the same across the whole lexicon. The values of these variables are always lists (i.e. written between `[`square brackets`]`, and separated by a comma), like with `digitalLibraryProject.md`:
```
---
 
 name: digital library project
 categories: [Editions, Digital Scholarly Editing]

---
```

### Done!

Save the file, stage, commit and (eventually) push your file, and that's it -- you're done! You've successfully added a profile page to the Lexicon, allowing us to reference your work on the website. You can now move on to the final step: add the definition itself to the Lexicon.

