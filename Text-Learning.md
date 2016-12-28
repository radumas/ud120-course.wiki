How to transform text documents into observations for algorithms. One fundamental problem is that length of documents is non-standard.

## Bag o' Words
Counts frequency of words based on a dictionary of a particular language, to standardize vector length.
Word order doesn't matter.
Long phrases give different input vectors
Cannot handle complex phrases. 

## In sklearn
`sklearn.feature_extraction.text`

## Not all words are equal
Stopwords are words that are low-information, high-frequency words (e.g. [the,in,for,you,will,have,be])

## `nltk`
Natural Language ToolKit

## Stemmer algorithms
Not all unique words are different, stemmers bundle together many words into a common root. These algorithms can be very complex, and are the realm of computational linguists.

Stemming should be applied before bagging words. 

## TfIdf Representation
*Tf* - Term frequency (like bag of words)
*Idf* - Inverse document frequency (weighting by how often word occurs in corpus, giving rare words more significance)

`max_df` parameter: Maximum document frequency to keep a word. 