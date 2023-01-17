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
You must, at minimum, provide the following configuration:

* outputSynonymJsonFile. This gives the full path and name of the output json file

You must provide at least one wordnet file. For the provision of synonyms, a type of word (e.g. noun, verb etc) is defined by two files i.e. data.[wordType] and index.[wordType], e.g. data.noun and index.noun. You must define a data and index file for each word type you intend using.

Provided the file types exist and you have configured them in App.config, you may call them in Program.cs.

# Example 
In this example, we intend using synonyms based on nouns, verbs and adjectives but on on adverbs. Therefore our App.config will show the full path to the noun, verb and adj files:

```
<configuration>
  <appSettings>
    <add key ="inputNounFile" value="D:\Wordnet\english-wordnet-2021\dict\data.noun"/>
    <add key ="inputNounIndexFile" value ="D:\Wordnet\english-wordnet-2021\dict\index.noun"/>
    <add key ="inputVerbFile" value="D:\Wordnet\english-wordnet-2021\dict\data.verb"/>
    <add key ="inputVerbIndexFile" value ="D:\Wordnet\english-wordnet-2021\dict\index.verb"/>
    <add key ="inputAdjectiveFile" value="D:\Wordnet\english-wordnet-2021\dict\data.adj"/>
    <add key ="inputAdjectiveIndexFile" value ="D:\Wordnet\english-wordnet-2021\dict\index.adj"/>
    <add key ="outputSynonymJsonFile" value ="D:\Wordnet\english-wordnet-2021\dict\synonym.json"/>
  </appSettings>
</configuration>
```

To create the synonyms based on this configuration we need to write the following code in Program.cs
```csharp
using System.Configuration;
using WordnetSynonymExtractor;
string _outputFileName;

Console.WriteLine("Extracting...");
Extractor ex = new Extractor();
//Get the output filename and initiate it
_outputFileName= ConfigurationManager.AppSettings["outputSynonymJsonFile"] ?? "";
Extractor.InitiateOutputFile(_outputFileName);

//Extract the nouns
ex.ExtractWords(ConfigurationManager.AppSettings["outputSynonymJsonFile"] ?? "", ConfigurationManager.AppSettings["inputNounFile"] ?? "", ConfigurationManager.AppSettings["inputNounIndexFile"] ?? "",'n');

//Extract the verbs
ex.ExtractWords(ConfigurationManager.AppSettings["outputSynonymJsonFile"] ?? "", ConfigurationManager.AppSettings["inputVerbFile"] ?? "", ConfigurationManager.AppSettings["inputVerbIndexFile"] ?? "", 'v');

//Extract the adjectives
ex.ExtractWords(ConfigurationManager.AppSettings["outputSynonymJsonFile"] ?? "", ConfigurationManager.AppSettings["inputAdjectiveFile"] ?? "", ConfigurationManager.AppSettings["inputAdjectiveIndexFile"] ?? "", 'a');

//Summarise and terminate
Console.WriteLine("Words found: " + ex.lemmaCount + " , Matches found: " + ex.matchCount);

Extractor.TerminateOutputFile(_outputFileName);

Console.WriteLine("Finished - press any key to end");
Console.ReadLine();
```
# Running the application
Provided the configuration is correct, running the application will result in a json file of synonyms being created based on this data.