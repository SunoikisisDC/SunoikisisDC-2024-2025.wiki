# Preparing texts and data cleaning

### SunoikisisDC Digital Classics: Session 2

**Date**: Thursday January 23, 2025. 16:00-17:30 GMT.

**Convenors**: Jonathan Blaney (Cambridge University), Gabriel Bodard (University of London), Katharine Shields (King's College London)

**Youtube link**: https://youtu.be/Or-SaNznWz0

**Slides**: [Combined slides](https://github.com/SunoikisisDC/SunoikisisDC-2024-2025/raw/main/Slides/Spring-2-Cleaning-Texts.pdf) (PDF)

## Outline

This session following from the [preceding one](1-Finding-Texts) on sources of open texts, with a discussion of the importance of text cleaning and data preparation to any digital analysis or other process. We consider different processes that are more or less tolerant of "messy" texts, including poor OCR and similar artefacts, and highlight the importance of including a realistic level of text preparation in your project planning budget. We look at a few options for cleaning and repairing large quantities of text, before offering a simple tutorial to regular expressions, which can be used to remove repetitive and predictable unwanted features across one or multiple texts, including at massive scale.

## Required readings

* In lieu of required readings this week **only**, please work through the following tutorial in advance of the class. It will set you in good stead for the exercise and discussion.
  * [Understanding Regular Expressions](https://programminghistorian.org/en/lessons/understanding-regular-expressions) (at Programming Historian)

## Further readings

* T. Blanke, M. Hedges & S. Rajbhandari. 2013. "Towards a Virtual Data Centre for Classics." In S. Dunn & S. Mahony, ed., _The Digital Classicist 2013._ BICS Supplement 122. Pp. 81–90. Available: https://library.oapen.org/handle/20.500.12657/39396
* Boschetti, F., Romanello, M., Babeu, A., Bamman, D., Crane, G. 2009. Improving OCR Accuracy for Classical Critical Editions. In: Agosti, M. et al. ed. _Research and Advanced Technology for Digital Libraries. ECDL 2009._ Lecture Notes in Computer Science 5714. Springer, Berlin, Heidelberg. Available: https://lekythos.library.ucy.ac.cy/bitstream/handle/10797/13882/ECDL024.pdf
* B. McGillivray & A. Vatri. 2018. "The Diorisis Ancient Greek Corpus." _Research Data Journal for the Humanities and Social Sciences_ 3.1, 55–65. DOI: https://doi.org/10.1163/24523666-01000013.

## Resources

* Brief intro to [Regular Expressions](https://en.wikipedia.org/wiki/Regular_expression) at Wikipedia
* [Regex tutorial](https://regexone.com/) from RegexOne
* [Regex cheatsheet](https://cheatography.com/davechild/cheat-sheets/regular-expressions/) or [Quick start](https://www.rexegg.com/regex-quickstart.html)
* [Regex 101 Tester](https://regex101.com/)
* [Regexr Regex Tester](https://regexr.com/)

## Exercise

For this exercise, you will need a text editor that handless Regular Expressions. For example [VisualStudioCode](https://code.visualstudio.com/), [SublimeText](https://www.sublimetext.com/), [Notepad++](https://notepad-plus-plus.org/downloads/), etc.
1. Work through a Regular Expressions tutorial (e.g. [RegexOne](https://regexone.com/); [Programming Historian](https://programminghistorian.org/en/lessons/understanding-regular-expressions)) until you understand the basic syntax.
1. Find a Greek or Latin text that interests you in [Vicifons](https://la.wikisource.org/wiki/Pagina_prima), [Βικιθήκη](https://el.wikisource.org/wiki/%CE%9A%CF%8D%CF%81%CE%B9%CE%B1_%CE%A3%CE%B5%CE%BB%CE%AF%CE%B4%CE%B1/%CE%91%CF%81%CF%87%CE%B1%CE%AF%CE%B1), [Oxford Text Archive (Latin)](https://ota.bodleian.ox.ac.uk/repository/xmlui/discover?filtertype=language&filter_relational_operator=equals&filter=Latin), [Gutenberg (Latin)](https://www.gutenberg.org/browse/languages/la) or [Gutenberg (Ancient Greek)](https://www.gutenberg.org/browse/languages/grc). Copy the plain text into a blank window in your text editor.
1. Use Regex to remove any non-text artefacts (line or chapter numbers, notes, annotations, etc.) from the text.
1. At each step, make a careful note of what you have done, and think about what features you may inadvertently lose through this process. (E.g. numbers that are part of the text; bracketed passages that are not annotations.)

**Optional exercise #1**

This exercises follows on from the demonstration on cleaning bibliographic records. The files used in the session are in [this folder](https://github.com/SunoikisisDC/SunoikisisDC-2024-2025/tree/main/Code).

Using VS Code, a text editor of your choice, or Python, edit the file `sample-bibliography.bib` to:
1. Delete lines containing fields not always present in all the records (such as `lccn` and `edition`).
1. Clean up the ISSNs to remove any hyphens (note that you don't necessarily have to do this in one pass).
1. Reorder the author fields so they are firstname(s) surname rather than surname, firstname(s), eg *Plotnick, Rachel* becomes *Rachel Plotnick*
1. Now try to create the original order using regular expressions. Are there any pitfalls with this?

If you want to use Python but don't have it installed, there is are online, Python-specific regex testers, such as [https://pythex.org/](https://pythex.org/). You can also run Python in various online environments, such as [Google Colab](https://colab.research.google.com/) (requires a Google account).

If you want to install Python on your laptop, you need to install Python 3. There are two main options, the first being a bit easier:
1. Install [Anaconda](https://www.anaconda.com/download) for your operating system. The advantage here is that you get Jupyter Notebook as part of Anaconda. Note that Anaconda becomes your main way of installing Python libraries.
1. Install Python from [Python itself](https://www.python.org/downloads/). You will then need to install Jupyter Notebook separately. With this version of Python you install libraries using the `pip` command, which in this case would be `pip3 install notebook`, run from the command line. If you're not familiar with the command line, and don't want to learn it, the Anaconda option above allows you to avoid it. There are many [pip tutorials](https://python.land/virtual-environments/installing-packages-with-pip); if it seems complicated...it is.

**Optional exercise #2**

1. Download a linguistically annotated text, either from the Diorisis corpus, or from the [Perseus Ancient Greek and Latin Treebank](https://github.com/PerseusDL/treebank_data) (e.g. [Aesop 1–8](https://raw.githubusercontent.com/PerseusDL/treebank_data/master/AGDT2/corpus/stableannotations/Aesop/Aesop_1-8/text_1st_annotator_1-8.xml) (direct link; right-click to download)).
1. Using the advanced Regex methods you have learnt, (a) create a list of _only_ the lemmas in this text, and save as a new file; (b) create a list of only the original forms in this text, and save as a new file.
1. Is there any other information you might have lost from these files? Can you think of a way to retain punctuation, for example? Could you get rid of those multiple line breaks between each word? (Or only some of them, as otherwise your text has become one long paragraph!) 

Keep a careful note of all processes, and be prepared to report your results back to class.
