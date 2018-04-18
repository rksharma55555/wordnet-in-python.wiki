Welcome to the wordnet-in-python wiki!

# What is wordnet used for?
WordNet is a database of English words that are linked together by their semantic relationships. It is like a supercharged dictionary/thesaurus with a graph structure

# Installation of wordnet in python

pip install -U textblob

# Synsets

Synonyms are words that have similar meanings. Synset is a group of synonyms

#Example Synsets
from textblob import Word
import nltk
nltk.download('wordnet')
word = Word("good")
word.synsets[:5]


#What is lemmas in wordnet?
The synonyms contained within a synset are called lemmas. You can access the string versions of these synonyms via a Synset's lemma_names property.

`w1 = word.synsets[1]`
`print(w1.lemma_names())`
#['good', 'goodness']

## ## Wordnet Hierarchy
# What is hypernyms?
**hypernyms **are the synsets that are more general

**hyponyms **are the synsets that are more specific

`print(w1.hypernyms())`
#[Synset('morality.n.01')]

`print(w1.hyponyms())`

#[Synset('beneficence.n.02'), Synset('benignity.n.01'), Synset('kindness.n.01'), Synset('saintliness.n.01'), #Synset('summum_bonum.n.01'), Synset('virtue.n.01'), Synset('virtue.n.04')]

Few more terms:
**holonyms **are things that the item is contained in
**meronyms **are components or substances that make up the item



