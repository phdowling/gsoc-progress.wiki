## Overview

The goal of this GSoC project was to improve DBpedia Spotlight's entity disambiguation performance by replacing the current sparse context vector model by dense, continuous-space word embeddings, such as those learned by Word2Vec.

More specifically speaking, a new `VectorContextSimilarity` class (with a `MemoryVectorStore` class) has been added to Spotlight, to serve as a drop-in replacement for the currently used `GenerativeContextSimilarity` class if a vector store (`vectors.mem`) is found by Spotlight in the model data folder. Since using arbitrary vector space models for similarity measurements mathematically "breaks" the current probabilistic approach used by Spotlight, a log-linear model was also added, in the form of a `LogLinearFeatureMixture` class, along with training data generation (`CreateLLMTrainData.scala`, which uses the new `RanklibTrainingDataWriter` class) and a training script (`bin/train_llm.sh`) for training appropriate LLM weights using RankLib.

For actually creating vectors, Wiki2Vec was used (using Gensim for model training). Vector models generated using Wiki2Vec can be transformed to csv files using a conversion script within Wiki2Vec, and from those csv's a `vectors.mem` store can be created using `CreateVectorStore.scala` in the `index` module of Spotlight, which internally uses the newly added `MemoryVectorStoreIndexer` (also used in `CreateSpotlightModel.scala`).

This essentially sums up all of the major classes that were added in the course of this project, and their usage. The next sections will describe how to use them to train and convert vectors, get weights for the LLM, evaluate Spotlights disambiguation, and some notes on the performance of the new model.

## Training a vector model

## Training the log-linear model weights

## Evaluating Spotlight's disambiguation

## Specifying/changing/adding features used for disambiguation

## Performance