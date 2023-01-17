# Introduction
The Wordnet Synonym Extractor is a means of creating a json file of synonyms that may be used by for example, a language plugin for use in the PxStat application. 

# Background
A wordnet is a database for the relationship between words in a specific language. The code in this application is setup to extract from a wordnet like the Princeton University Wordnet for the English language - https://wordnet.princeton.edu/. However this application should work for any wordnet in any language provided it conforms to the same structure as the Princeton University Wordnet.

Since 2019 the Princeton Wordnet has been published by the Open English Wordnet hosted by NUI Galway - https://en-word.net/. You may find the database files at https://github.com/globalwordnet/english-wordnet

# Wordnet Synonym Extractor
The Wordnet Synonym Extractor is a C# .Net 6 application that creates a synonym json file by reading some of the files in the Wordnet. You may choose to add or ignore synonyms based the following word types:
* Nouns
* Verbs
* Adjectives
* Adverbs

# Configuration
