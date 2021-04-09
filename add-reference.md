## Add a reference to the bibliography

Once you [added your personal contributor file](https://github.com/WoutDLN/lexicon-scholarly-editing/wiki/add-contributor) to the Lexicon, you're ready to contribute! The first thing to do, is to get the source you're quoting the definition from into the Lexicon. Is it already there, because you or someone else already quoted a definition from your source? Great! Then you get to skip this step. If not, we'll need to add it to our bibliography. 

### Get your reference in the BibTeX format

Our bibliography file, that contains all of our references, is written in the [BibTeX](http://www.bibtex.org) format (`.bib`). This is a very useful and widely used data format for references, that allows us to store all of the relevant information, and worry about formatting that information later. So you'll need a version of your bibliographic reference in the BibTeX notation. If you already know [how BibTeX works](http://www.bibtex.org/Format/), and what the names for the relevant data fields of your reference type are, you might just want to quickly write it yourself. But there are also a wide range of tools available to you, to do this automatically. This is especially useful if you have a bunch of references that you need to convert to BibTeX. And there are a lot of advantages to working with these tools on a regular basis, when you are doing your research anyway. So give them a try, you might end up saving a lot of formatting time in the long run.

The most comprehensive and useful open source tool for keeping track of your references (and exporting them to BibTeX if you want), is [Zotero](https://www.zotero.org). This is a free and easy to use tool for organising and collecting bibliographic references. References that you'll later be able to export in any style (MLA, APA, Chicago, ...) you'd like -- when you're writing your new journal article or book chapter. And it offers browser plugins to quickly help you scrape all the relevant information about your source straight from the browser -- or automatically generate all the information from a DOI, URL, arXiv ID, ISBN, or PMID. Once your reference is in Zotero, just select the entry, press `right mouse click` and click on `Export Item`. Then you choose the `BibTeX` format and specify a location to save your `.bib` file. If you open the file you've created in a text editor, you'll be able to copy paste the information and put it in the Lexicon. A similar method should also work in the proprietary software [EndNote](https://endnote.com) -- if you have access to it.

If you don't want to go through the trouble of installing such software on your computer, you can also use their [ZoteroBib](https://zbib.org) web service, that will allow you to just create a bibliography (or export BibTeX files) on the fly. A similar non-open source alternative web service would be [EasyBib](https://www.easybib.com) -- and there are probably many more such services out there. 

What you could also do, is get the BibTeX notation straight from [Google Scholar](https://scholar.google.com). If you find your source listed there, you can click on the little `Cite` icon (in the bottom left of each listed reference, it looks like a double quotation mark), and then, on the bottom left of the pop-up window, click on the BibTeX link. That should lead you straight to the BibTeX notation in your browser, from where you can -- again -- just copy paste it to put it in the Lexicon.

### Put the reference in the Lexicon

Once you get the BibTeX notation from your reference -- using whatever method you see fit -- you can add it to the Lexicon. Once you've forked the Lexicon's GitHub repo, and cloned it onto your own device, you'll find the `lexicon.bib` file in the `_bibliography` directory. Just copy paste the reference into the file (at the top, the bottom, in between other entries -- it doesn't matter), save, stage, commit, and push. That's it, your source is in the Lexicon.

### Extra points: check your source's BibTeX Key

For the `@keys` of BibTeX entries in the `lexicon.bib` file, I like to use a strict naming system. Having predictable keys just makes it a lot easier to fill out reference data in definitions, in software with autocomplete functions like Atom. The predictable naming system I use is largely based on the keys that Zotero outputs automatically. So if you're using Zotero to write your BibTeX entries, chances that we can just use the BibTeX entry as is. For good measure, though, I'm posting my key-making process below.


***


#### BibTeX Key Format

```
author_title_year
```

each item in 1 word, contracted, downcase

where:

- **only letters and underscores** `[a-z, _]`
- **`author`** = last name of first author
- **`title`** = first word of title EXCEPT articles in any language (e.g. _a, an, the_ for English)
- **`year`** = year of publication, but if a book was published in multiple volumes, `_volumenumber` is appended to the `year`

##### Examples:

- **`author`**

```
author = {Biasi, Pierre-Marc de} 
> biasi
```
```
author = {Deppman, Jed and Ferrer, Daniel and Groden, Michael}
> deppman
```
```
author = {D’Iorio, Paolo}, 
> `diorio`
```
```
author = {Bellemin-Noël, Jean}
> belleminnoel
```
- **`title`**

```
title = {A {New} {Dictionary} of the {English} {Language}} 
> new
```
```
title = {Introduction: {Textual} {Criticism} and {Theory} in {Modern} {German} {Editing}} 
> introduction
```
```
title = {Les manuscrits. {Nouvelle} édition revue.} 
> manuscrits
```
```
title = {Qu’est-ce qu’une édition génétique numérique?}
> questce
```
- **`year`**

```
title = {Digitale {Editionsformen}-{Teil} 2: {Befunde}, {Theorie} und {Methodik}}
author = {Sahle, Patrick},
year = {2013}
volume = {2}
> sahle_digitale_2013_2
```
