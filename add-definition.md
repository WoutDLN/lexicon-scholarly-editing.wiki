## Add a definition to the lemma

Once you've [added your lemma to the Lexicon](https://github.com/WoutDLN/lexicon-scholarly-editing/wiki/add-lemma), we now can move on to the final step of adding your definition to the Lexicon. 

### Create a definition file

Once you've forked the Lexicon's GitHub repo, and cloned it onto your own device, you'll find the Lexicon's definitions in the `_definitions` directory. Create a new markdown file for your definition. For the filename of your new markdown file, use the filename of the definition's lemma, and append the definition's publication year and the (first) author('s last name) -- separated from each other by underscores. A good example would be the definition of the concept of _avant-texte_ (under the lemma `avantTexte.md` in the `_lexicon`) from Deppman, Ferrer, and Groden's ''Introduction'' to their book on _Genetic Criticism_: `avantTexte_2004_Deppman.md`.  

### Write the definition's front matter

Like the [contributor](https://github.com/WoutDLN/lexicon-scholarly-editing/wiki/add-contributor/) and [lemma](https://github.com/WoutDLN/lexicon-scholarly-editing/wiki/add-lemma/) files, lemma files need YAML front matter. YAML front matter is written in between two triple dash `---` lines, and consists of valuables with their values. Each definition will need the following variables:

#### lemma
The value to this variable needs to be exactly the same as the value to the lemma's `name` variable. In this case: `avant-texte`.

#### source
The value to this variable is the `@key` of the BibTeX entry of the source as it's listed in `lexicon.bib`. In this case: `deppman_introduction_2004`. 

#### page
This variable takes the page number (or range) of the definition you're quoting as its value -- in this case: `8`. If the source has no page numbers, some other locator can be used here (e.g. section or paragraph number, as in `page: §4.3`). If no relevant locator can be used, you can simply enter `n.p.` (for 'no page'). 

#### language
This variable takes the language in which the definition is written as its value. This is the full name of the language, in English. In this case, it would therefore be `English`. A definition from an Italian source would receive the value `Italian`. 

#### contributor
This variable takes the `username` of the contributor who originally provided the definition as its value. In this case, that is `wout`. 

#### last_updated_by
This variable takes the `username` of the contributor who has made the last change to the definition as its value. When you're putting the definition in there yourself, both `contributor` and `last_updated_by` will refer to your username. If you are making a change (e.g. fixing a typo) to someone else's definition, the original poster's `username` remains in the `contributor` field, but you can replace the `last_updated_by` value to your own `username`. In the case of the present example, the `last_updated_by` variable also has `wout` as its value. 

For a complete example of the front matter and definition for `avantTexte_2004_Deppman.md`, see below.

### Write the definition
Below the file's front matter is where the actual definition will go. Write these using markdown conventions, trying to mimic the original typography as closely as possible (using `_italics_`, `**bold**`, etc.). As with regular markdown, you can also use HTML tags with CSS in the `@style` attribute for more complex styling (e.g. `<span style="letter-spacing:2px>` for words that are spaced differently, or `<span style="font-variant:smallcaps">` for small caps). 

### Add links to other definitions
If you know that your definition mentions concepts that are already present in the Lexicon, it would be a great help if you can also add links to those concepts in the definition you're uploading. You can do that by using the standard markdown format of `[linked text](URL)`. The `[linked text]` contains the word(s) that will receive a hyperlink, and the `(URL)` contains a relative link to the definition you're linking to. In the Lexicon, that comes down to `lemmaFileName.html`. 

So for example, if your definition contains the word `documents` and you want to link this to the lemma `document.md`, you would write: `[documents](document.html)`. 

### A full example of a definition as a point of reference
```
---

lemma: avant-texte
source: deppman_introduction_2004
page: 8
language: English
contributor: wout
last_updated_by: wout

---

Such an ambitious program required a new critical vocabulary. It seemed especially important to do away with the philological notion of "[variant](variant.html)," which implies owe text with alternative formulations. To make a clean break, Bellemin-Noël used the neologism "avant-texte" to designate all the [documents](document.html) that come before a [work](work.html) when it is considered as a text and when those documents and the [text](text.html) are considered as part of a system. This proposal has been generally and enthusiastically accepted: the term "avant-texte" has become the hallmark of the new approach and is used by [geneticists](criticGenetic.html) of all persuasions. They use the term in somewhat different ways, some more precisely than others, but "avant-texte" always carries with it the assumption that the material of textual genetics is not a given but rather a critical construction elaborated in relation to a postulated terminal--so-called [definitive](definitive.html)--state of the work.
```

### Done!
Save the file, stage, commit and (eventually) push your file, and that's it -- you're done! You've successfully added a definition to the Lexicon. We are very grateful for your contributions! 
