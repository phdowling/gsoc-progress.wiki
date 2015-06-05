This week was mostly about finding a good way to deal with vectors in Scala, and importing Word2Vec data to use within Scala. 

## Using Word2Vec in Scala
In order to eventually apply models like Word2Vec in DBpedia Spotlight, it was necessary to find a good way to generate the vectors and use them within Scala. While there are Java tools for computing Word2Vec (e.g. [deeplearning4j](http://deeplearning4j.org/word2vec.html)), we figured that there is actually no need for doing this, since in Spotlight we are only interested in finally using the vectors. I thus decided to use Gensim for generating vector models, and then write simple wrappers for *using* those models in Spotlight. 

I'm using Gensim because I'm already quite familiar with it from my B.Sc. thesis work, and also because there already exists a tool for creating vectors for DBpedia entities using Gensim, [Wiki2Vec](https://github.com/idio/wiki2vec). For now though, I simply generated a very small Word2Vec model using the Brown corpus that comes with NLTK, since I first only need it for testing purposes, namely serializing the necessary model information, loading the model in Scala and computing dot products of different pairs of vectors, basically as a proof of concept. A small model is nice to use there because it takes up very little RAM and playing around with it is a lot faster than with a "full" model.

The first step on the Scala was to find a good library for working with vectors and matrices. I decided Breeze is probably the best choice for a linear algebra library, since it seems to be the most popular (and hopefully best maintained) linear algebra library I came across for Scala. 

Importing the model I generated was basically as simple as serializing the Word2Vec objects `syn0` matrix to csv in Python and using Breeze's `csvload` to load the matrix in Scala, and similarly serializing the Word2Vec objects vocabulary and loading it into a HashMap. The Scala wrapper I ended up writing also supports computing similarities (which is done by looking up the supplied string's ID in the vocabulary, and then selecting the corresponding row in the loaded weights matrix). 

The code for the Python training script I used and the wrapper I wrote can be found here:
[https://github.com/phdowling/gsoc-progress/tree/master/week2](https://github.com/phdowling/gsoc-progress/tree/master/week2)