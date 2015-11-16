This page must be translated into English (or reviewed). Use French pages model. Thank you for your contributions

# Platform overview 

on this CAT platform, we have assembled a set of free software (MyCat, MyTerm, myPREP  distributed by the Olanto foundation). The idea is to be able to support full management of the translation cycle. This platform is designed for teachers, students. But it can also be used by professional translators.

* Collect bitexts to create a domain corpus and view them with a concordancer
* Find reference documents for a new translation (find documents of the domain)
* Manage domain terminologies and export the format TBX
* Create translation memories from bitexts (TMX)
* translate with an environment wich includes TMX and TBX Resources.

The idea is that each translation also enriches the existing corpus and thus facilitate the next translation.

We have gathered in this environment, tools that are used daily in large organizations.

### myCAT - Concordancer and finding References

MyCat is a concordance , that is to say, a search engine that , in addition to displaying relevant documents , also shows their translation ( if they have already been translated ) versions and automatically aligns the source language and target language on the occurrences of the search terms . MyCat has two modules :
* The aligner displays text and automatically aligns the source and target versions of a given document .
* The quote detector compares a document to be translate with all documents already translated  to detect any passages. It displays, and then aligns the source and target versions of this reference document.

Example of search in the corpus
![global1](https://github.com/olanto/EDUCATION/blob/master/image/global1.png)

Example of quote detection
![global2](https://github.com/olanto/EDUCATION/blob/master/image/global2.png)

Example of quote detection statistics
![global3](https://github.com/olanto/EDUCATION/blob/master/image/global3.png)

### myPREP - build TMX translation memories

myPREP is a text aligner, that is to say, a tool that automaticly aligns  two documents in a multilingual corpus. The result of the alignment is a translation memory in TMX format. The alignment is done at sentence level. myPREP also allows : 
* build training corpus for statistical translation (Moses format). These corpora are divided into several parts for training, tuning and evaluation.
* align comparable corpora. The result of this alignment is a sentence pair (associated with a score, the number of aligned words, the length of sentences; they are used to filtering sentences)
* build Bitext (similar to Terminotix)

Example of TMX file produced by the alignment
![global5](https://github.com/olanto/EDUCATION/blob/master/image/global5.png)

Example of Bitext file produced
![global6](https://github.com/olanto/EDUCATION/blob/master/image/global6.png)

### myTERM - managing TBX terminologies 

MyTerm is a terminology manager based on TBX allowing to import terminologies in several formats. It also allows to edit terms.

Interface to search term
![global4](https://github.com/olanto/EDUCATION/blob/master/image/global4.png)

### OmegaT - Translate in a suitable environment

OmegaT is an editor for the translator. It is also proposed in free software license([official site OmegaT](http://www.omegat.org/fr/omegat.html)) is a software which offers all the standard functions of a CAT tool: creation, import and export of translation memories, fuzzy matches from the translation memory, search in glossaries, as well as in the references and concordancer.

Environment: translation editor including TMX and glossaries
![global7](https://github.com/olanto/EDUCATION/blob/master/image/global7.png)

### Other modules

The Olanto foundation offers other modules that are not part of this platform.

myMT is an automatic translation tool based on Moses(link is external), i.e. the open-source statistical translation software. myMT is composed of two parts: the translation servers (back-end) and the management server (front-end). The translation models are stored on the translation servers that are responsible for the translation. The management server is responsible for the division into sentences of texts to be translated and manages the translations depending on the languages. myMT makes possible the construction of complex infrastructures that have numerous translation servers enabling the simultaneous translation of several sentences at once and the management of several language pairs.

How2Say is a terminological exploring tool for multilingual corpora. It allows to find for a given expression such as Pommes de terre:
* the super terms « fécule de pomme de terre »
* translation propositions for a target language « potatoes »
* eventually some synonyms « papas (ES) »

How2Say works only with the terms used in the corpora. Consequently, it gives the most exact description of the terminological usage within a specific organization and/or a specific domain.




