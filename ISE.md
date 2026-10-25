Please use the right-sidebar to navigate the pages of interest.

**Instructor**: Paolo Ferragina (paolo.ferragina@santannapisa.it) 
 
**Language**: English

**Duration**: 20h, February-March 2025.

**Room**: TBD (Lectures are held in person)

**Description**:  The goal of this course is to introduce with a light technical, yet rigorous, educational approach the main methodologies, algorithms, and AI techniques that underlie the design of modern search engines and, in general, Information Retrieval systems. The lectures will be structured so that we will describe, study, and analyze the main components of a search engine: Crawler, Parser, Indexer, Query resolver, Query and Document annotator, and Results Ranker. We will also deal with the novel Generative AI tools and how they contribute to shaping a new search task. The structure of the lectures will also allow us to talk about text mining and text analytics in general, thus stimulating multi-disciplinary discussions that pertain to other applications, not limited to (web) search.

**Materials**: 
- C.D. Manning, P. Raghavan, H. Schutze. [Introduction to Information Retrieval](http://nlp.stanford.edu/IR-book/information-retrieval-book.html). Cambridge University Press, 2008. 
- P. Ferragina. [Pearls of Algorithm Engineering](https://www.cambridge.org/core/books/pearls-of-algorithm-engineering/95061352D7263CCCBD4F243018236EB2). Cambridge University Press, 2023. [see [errata corrige](https://docs.google.com/document/d/1FhZ6HbhOxulCDzuAaGdUN8zEkTQbeCO3jJlOFklB6gM)]
- Slides and other support materials for this course will be made available through this repository.

**Topics of the lectures**: 

- Topic 1 (Introduction, [slides](https://www.dropbox.com/scl/fi/04a59u49d5idzrvo0i5ug/Topic-1.ppsx?rlkey=065bxpt9v3f2xyl726algavcl&dl=0)) [MRS: Chap 1, and Sect. 2.3-2.4]: 
  - Modern IR, not just search engines! 
  - Web search engine's structure.
  - A history lasting 30 years: from Altavista to ChatGPT and Perplexity. 

- Topic 2 (Parsing, [slides](https://www.dropbox.com/scl/fi/ggl8v3vxot5h225wjr0eg/Topic-2.ppsx?rlkey=d9iqd1pee2ujbjynrh82y2qu0&dl=0)) [MRS: Sect 2.1, 2.2, 5.1, 19.2] 
  - Sketch of crawling: properties of the Web graph (a note on the Bloom Filter).
  - Sketch of document parsing: tokenization, normalization, lemmatization, stemming, thesauri. 
  - The Zipf, Heaps, and Luhn laws.

- Topic 3 (Storage, [slides LSH](https://www.dropbox.com/scl/fi/ytl65t0u19wsnfo9iy1om/Topic-3a.ppsx?rlkey=cpqmpemkrcobtpu06wkbxbblo&dl=0), [slides IL and docs](https://www.dropbox.com/scl/fi/88hbe1j4h4du06hv7xzvl/topic-3b.ppsx?rlkey=tadm74r5lsxaiqd1a7epu86ts&dl=0)) [F: Chap 11, Sect 5.3, 19.6]: 
  - Document deduplication (exact or approximate): Classic versus Locality-sensitive hashing (LSH).
  - LSH: basics, shingling & Jaccard similarity (min-hashing, with proof), hamming distance (proof of the probability bounds), cosine similarity.
  - LSH: use in offline and online settings. 
  - Posting list compression and its codes: gamma, variable bytes (t-nibble), Elias-Fano.
  - Document compression: LZ-parsing, delta-compression, compressing a group of files.

- Topic 4 (Indexing) [MRS: Chap 3 and Sect 5.2] 
  - The Inverted List (IL): dictionary + postings, building the IL. 
  - The boolean retrieval model. How to implement AND, OR, NOT queries, skip pointers. 
  - The IL with positional information: solving phrase queries and proximity queries. Zone indexes.
  - _Sketch of how to search over the dictionary_

- Topic 5 (Content-based Ranking, [slides](https://www.dropbox.com/scl/fi/k91uxxmunjn9spx6a6jw8/topic-4-5.ppsx?rlkey=ih9kv9vkeqswvvcr84nhohbvb&dl=0)) [sect 6.2, 6.3, 7.1, 8.1, 9.1]
  - Text-based ranking: tf-idf.
  - Vector space model and cosine similarity doc-doc and query-doc. Sketch of fast top-k retrieval (high idf, clustering).
  - Performance measures: precision, recall, F1, DCG, and NDCG. 

- Topic 6 (Network-based ranking, [slides](https://www.dropbox.com/scl/fi/qxr5ies0h9rxvjdqe5nk0/topic-6.ppsx?rlkey=gyvf363ynami3jiyvpai0y6no&dl=0)) [Chap 21].
  - Random Walks. Link-based ranking: PageRank.
  - Topic-specific PageRank. Personalized PageRank.  
  
- Topics 7 (Advanced topics, [slide annotators](https://www.dropbox.com/scl/fi/26qyogc7rc7bql151ju3a/Topic-7a.ppsx?rlkey=crsljbpvi1le0osqpvpjhx54v&dl=0), [slide GenAI](https://www.dropbox.com/scl/fi/vdfqpquvvwg5t81paizym/Topic-7b.ppsx?rlkey=53csodfinzs98dj97jdo0gjq7&dl=0)):
  - Entity linking and Knowledge graphs ([Tagme and other tools](https://sobigdata.d4science.org/web/tagme/service-overview), [Python hands-on](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ISE/tagme.ipynb))
  - Generative AI and [Retrieval Augmented Generation (RAG)](https://www.linkedin.com/posts/weaviate-io_struggling-to-keep-up-with-new-rag-variants-activity-7272294342122192896-iMs1/): definition, features, components.
  - Hands-on on [Weaviate](https://weaviate.io/): text-based and embedding-based search ([Python code](https://github.com/EMbeDS-education/ComputingDataAnalysisModeling20242025/blob/main/ISE/SearchEngineWeaviate.ipynb)).


**Possible projects**:

- Project #1 (software):
  - Play a bit with reordering those file collections using fingerprint-orderings, or graph-based ideas
  - Two groups of files: [Java dataset](https://www.dropbox.com/scl/fi/986l4xzxy87bvwgmto3kb/Java.zip?rlkey=asapn6lijpa8i94i3jraxtfkw&dl=0) and [Python dataset](https://www.dropbox.com/scl/fi/frmw43hoakmc88wer8g4h/Python.zip?rlkey=2a42oszufc7q6cu737h22zcz6&dl=0)
  - May be useful to read our paper on [SWH compression](https://www.dropbox.com/scl/fi/1tblokfkmx17bpwszl2uu/_JSS__On_compressing_large_source_code_datasets-submission-2-paper.pdf?rlkey=aezg4ole8ddgk0a4fvcr31w89&dl=0)
  - Browse also the literature to find similarity measures for files other than the ones in my paper. 
  - This [paper](https://www.dropbox.com/scl/fi/9wm6mrwue0k7b418l4fxz/Clustering-labeled-graph.pdf?rlkey=8ee32gaalr7d20v66nm7zyxya&dl=0) could be of inspiration

- Project #2 (journal club):
  - Group of [papers](https://www.dropbox.com/scl/fi/vkrfh66romo9128px51h8/1.-Indexing-sparse-dense-vectors.zip?rlkey=w1zbvrqt0i2gfduukdl4khul5&dl=0) that explain how to implement Vector DBs, and which are the open problems.

- Project #3 (journal club):
  - A key step in vector DBs is compute the embeddings and evaluate their [similarity](https://www.dropbox.com/scl/fi/lztximrwoxzwn5krlj6vb/Deep_Learning_Approaches_for_Similarity_Computation_A_Survey.pdf?rlkey=9h7vif25fzf4mccdnfvnq5fvf&dl=0). This survey is a good starting point to make a presentation on this subject, and indicate some open problems.  

- Project #4 (journal club):
  - This project may originate various talks.
  - A new approach to Hybrid AI is given by Retrieval Augmented Generation, which now consists of several variants.
  - Look at this [post](https://www.linkedin.com/posts/weaviate-io_struggling-to-keep-up-with-new-rag-variants-activity-7272294342122192896-iMs1) on LinkedIn or this [simple document](https://www.dropbox.com/scl/fi/rwzeofkjhz467afhv0asw/Weaviate-Agentic-Architectures-ebook.pdf?rlkey=yz2vujv1jva9jbkio0z6eanzc) by Weaviate.
  - In this topic are included the Reasoners, like [co-Scientist](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/).

 
