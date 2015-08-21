## Overview

The goal of this GSoC project was to improve DBpedia Spotlight's entity disambiguation performance by replacing the current sparse context vector model by dense, continuous-space word embeddings, such as those learned by Word2Vec.

More specifically speaking, a new `VectorContextSimilarity` class (with a `MemoryVectorStore` class) has been added to Spotlight, to serve as a drop-in replacement for the currently used `GenerativeContextSimilarity` class if a vector store (`vectors.mem`) is found by Spotlight in the model data folder. Since using arbitrary vector space models for similarity measurements mathematically "breaks" the current probabilistic approach used by Spotlight, a log-linear model was also added, in the form of a `LogLinearFeatureMixture` class, along with training data generation (`CreateLLMTrainData.scala`, which uses the new `RanklibTrainingDataWriter` class) and a training script (`bin/train_llm.sh`) for training appropriate LLM weights using RankLib.

For actually creating vectors, Wiki2Vec was used (using Gensim for model training). Vector models generated using Wiki2Vec can be transformed to csv files using a conversion script within Wiki2Vec, and from those csv's a `vectors.mem` store can be created using `CreateVectorStore.scala` in the `index` module of Spotlight, which internally uses the newly added `MemoryVectorStoreIndexer` (also used in `CreateSpotlightModel.scala`).

This essentially sums up all of the major classes that were added in the course of this project, and their usage. The next sections will describe how to use them to train and convert vectors, get weights for the LLM, evaluate Spotlights disambiguation, and some notes on the performance of the new model.

## Training a vector model

For vector training, it's easiest to start by use Wiki2Vec to train a Gensim model. Check out my [local fork](https://github.com/phdowling/wiki2vec) for the code that I used to train and convert models.

To prepare a corpus, just use 
```bash 
sudo prepare.sh en_US <output-path>
```
This should download dependencies and a Wikipedia dump, and convert the Wikipedia dump to a readable line-corpus where DBpedia entities are annotated with the prefix `DBPEDIA_ID/`. There is also a post-processing step I added that uses regex to find and remove all punctuation from words that are not DBpedia entities, which will result in a cleaner output corpus.

To train a Gensim word2vec model, you can use 
```bash
resources/gensim/wiki2vec.sh CORPUS OUPUTFOLDER MIN_COUNT ENTITY_MIN_COUNT VECTOR_SIZE WINDOW_SIZE
```
I've found MIN_COUNT=10, ENTITY_MIN_COUNT=3, VECTOR_SIZE=300 and WINDOW_SIZE=10 to be good default values. If you want more entity or vocabulary coverage, adjust their counts down as adequate (although lower count will also mean lower quality vectors in most cases).

The resulting model is Gensim compatible, but since we want to use it in Spotlight, there are some conversion steps to go through. Still in Wiki2Vec, first call 
```bash
python resources/gensim/convert_model.py PATH_TO_MODEL
```
To generate `${PATH_TO_MODEL}.syn0.csv` and `${PATH_TO_MODEL}.wordids.txt`. These files can now be used to generate a vector store file `vectors.mem`, to be used by Spotlight. To do this, go into the Spotlight root directory and execute
```bash
MAVEN_OPTS='-Xmx15G' mvn -pl index exec:java -Dexec.mainClass=oorg.dbpedia.spotlight.db.CreateVectorStore -Dexec.args="CONVERTED_WORD2VEC_FILES_PATH VECTOR_STORE_OUTPUT_PATH"
```
with your paths adjusted. The `vectors.mem` file should go into the same folder as all the other Spotlight model store files.

Note: The last command can be used to just convert the vectors. However, if you're building a whole Spotlight model from scratch anyway, this step also automatically gets executed by the `bin/index_db.sh` script (more specifically, within `CreateSpotlightModel.scala`), so there's no need to run it again in that case.

## Training the log-linear model weights
The vector model alone can already be used for disambiguation, however much better performance can be attained by using trained weights in a `LogLinearFeatureMixture`. Training these weights will happen automatically if you run `bin/index_db.sh`, however it might be desirable to train weights separately, for instance after a new vector model has been added.

To train weights, simply use the `bin/train_llm.sh` script like so:
```bash
./train_llm.sh wdir en_US /data/spotlight/stopwords.list English /data/spotlight/output_model_folder
```
Note that this will trigger a download of Wikipedia, since that data is used as annotated ground-truth data for testing. If you already have a Wikipedia dump, or even a `heldout.txt` file, you can just uncomment the corresponding lines in that shell script. The output of this script is a `ranklib-model.txt` file, which should be placed within the Spotlight model data directory (parent folder of where the `vectors.mem` store goes).

## Evaluating Spotlight's disambiguation

To evaluate the new disambiguator, use
```bash
MAVEN_OPTS='-Xmx15G' mvn -pl eval exec:java -Dexec.mainClass=org.dbpedia.spotlight.evaluation.EvaluateParagraphDisambiguator -Dexec.args="/data/spotlight-model-data" 
```
Note that you need to have a file with labelled data to run evaluation (which ideally should not be the same as the labelled data you trained your weights on). I used the MilneWritten corpus from [http://cogcomp.cs.illinois.edu/Data/ACL2011WikificationData.zip](http://cogcomp.cs.illinois.edu/Data/ACL2011WikificationData.zip), unpacked and placed in `spotlight-model-data/evaldata`. If you use a different data set, you may need to adjust `EvaluateParagraphDisambiguator.scala` to use the correct wrapper for it.

## Specifying/changing/adding features used for disambiguation

## Performance