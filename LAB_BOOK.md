# Lab Book: E-commerce Product Search Project

**Course:** DIS17.1 Search Engine Technologies, WS 2026/27  
**Team:** Team 1  
**Members:** Alessandro Fiorello, Artjoms Porosins, Nadja Malalla, Sajjad Rajabi

## Contents

1. [Use case](#1-use-case)
2. [Available resources](#2-available-resources)
3. [Project outline](#3-project-outline)
4. [Approach 1: LM Dirichlet and field weighting](#4-approach-1-lm-dirichlet-and-field-weighting)
5. [Approach 2: DFR and phrase re-ranking](#5-approach-2-dfr-and-phrase-re-ranking)
6. [Evaluation plan](#6-evaluation-plan)
7. [References](#references)

---

## 1. Use case

An online shop is losing sales because its customers often can't find the products they're looking for. Our job is to explain what causes this issue and build a better search engine.

At the moment the shop runs a simple keyword search, with the standard analyzer and BM25 over the title and description fields. This baseline gets NDCG@100 = 0.2603, Recall@100 = 0.3243 and a reciprocal rank of 0.3966. A good solution can be measured against these metrics.

### Typical issues

- **Queries including many keywords:** The 8,952 development queries have 3.9 words on average, and more than half of them have four words or more, for example "magic chef mini fridge without freezer" or "zipper sweaters for women without hoodie". The keywords may differ in relevance, and a plain keyword search cannot handle negations. The query "fridge without freezer" would currently produce results showing fridges with a freezer.
- **Customers and shops use different words:** Someone searching for "sneakers" may be looking for products listed as "running shoes", which a keyword search would miss. This is known as the vocabulary mismatch problem.
- **Long product descriptions:** Descriptions have 312 words on average and almost 8,000 at most, so metadata like brand or colour can get lost in a lot of other text.
- **Messy titles:** e.g. "Women's Light-Weight Bikini Pants (Black/White) - Size: L".

The use case covers most of what the course is about: building an index with an analysis pipeline, choosing a ranking model, adding words to a query, sorting the top results again and testing all of it with qrels and trec_eval. We can try each of these on real product data and see what it changes.

We use sparse retrieval, which matches the words of a query with the words in the products. Product queries often contain exact terms like brand names or model numbers, and a word match finds these well. Our data analysis also showed that only 1.45% of the query words appear in no product at all, so most of what customers type is in the data. Sparse retrieval runs in Elasticsearch on our laptops without turning 1.1 million products into vectors first, and we can see which word matched in which field. That helps us explain why an approach works or doesn't.

## 2. Available resources

All data comes from the TREC 2024 Product Search Track, which is based on Amazon products.

| Resource                  | Contents                                                                                                         | Use                                          |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| Product corpus              | 1,118,658 products with docid, title, description                                                                  | The products we search in                      |
| Product catalogue           | Extra information/metadata per product, e.g. brand, colour, bullet points. Linked to the corpus by trecid = docid | Add more useful fields to the index (System A) |
| Development queries + qrels | Queries with relevance labels from 0 (not relevant) to 3 (perfect match)                                           | Test our ideas with trec_eval                  |
| Tools                       | Elasticsearch, Python, trec_eval, project template                                                                 | Build and evaluate the search engines          |

To better understand the current issues, we added the metadata and ran an exploratory data analysis on the queries and products. The catalogue has an entry for every product in the corpus, all from the US shop, and most metadata fields are filled. Relevant products are the ones with label 2 or 3 in the development qrels.

| Catalogue field   | Filled, all products   | Filled, relevant products   |
|---------------------|--------------------------|-------------------------------|
| Title               | 100.0%                   | 100.0%                        |
| Brand               | 94.1%                    | 95.5%                         |
| Bullet points       | 86.7%                    | 89.5%                         |
| Colour              | 67.9%                    | 71.3%                         |
| Description         | 52.7%                    | 50.8%                         |

| Development queries                 | Value   |
|---------------------------------------|-----------|
| Number of queries                     | 8,952     |
| Average length                        | 3.9 words |
| Queries with 4 or more words          | 54.8%     |
| One-word queries                      | 3.2%      |
| Query words that appear in no product | 1.45%     |
| Queries with at least one such word   | 5.5%      |

The qrels contain 19 products per query on average, and 79% of these products are judged to be relevant.

## 3. Project outline

Our goal is to beat the baseline on NDCG@100, Recall@100 and MRR (mean reciprocal rank, called reciprocal rank in the baseline results). The data analysis showed problems on two sides. On the product side, descriptions are long and brand or colour get lost in them. On the query side, queries are long, some contain a negation, and they don't always use the shop's words. We propose two approaches that both use the full product data, including the metadata, but try to fix these problems in different places. Approach 1 works on how the products are stored: every piece of information gets its own field and weight, so a word in the title or the brand counts more than the same word somewhere in a description of 312 words. Approach 2 works on how the query is processed and how the results are ordered, since 54.8% of the queries have four or more words and 8.1% contain a negation, which a plain keyword match handles badly. Both are sparse retrieval, so they match the words of a query with the words in the products, and neither builds on the other.

Both approaches go through the same workflow:

1. Analyse the corpus and the metadata
2. Integrate the metadata
3. Define the analyzer
4. Create the index
5. Apply the retrieval model
6. Produce the ranking
7. Create the run files
8. Run trec_eval
9. Compare the metrics
10. Choose the best system

Steps 1, 2 and 7 to 10 are the same for both approaches, so the comparison is fair. Steps 3 to 6 are where they differ:

| Step                                  | Approach 1                                                                                               | Approach 2                                         |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------|
| 1. Analyse the corpus and the metadata | Shared data analysis of products, catalogue and queries                                                    | Same as Approach 1                                   |
| 2. Integrate the metadata              | Brand, bullet points and colour added from the catalogue                                                   | Same as Approach 1                                   |
| 3. Define the analyzer                 | Custom analyzer with stemming                                                                              | Keeps product names and model numbers, adds synonyms |
| 4. Create the index                    | Five separate fields with their own weights: title^3, brand^2, bullet_points^1.5, description^1, color^0.5 | One combined field with all five texts, no weights   |
| 5. Apply the retrieval model           | LM Dirichlet                                                                                               | DFR, negations as must_not                           |
| 6. Produce the ranking                 | One search                                                                                                 | Top 100 re-ranked by phrase match                    |
| 7. Create the run files                | Top 1000 products per development query                                                                    | Same as Approach 1                                   |
| 8. Run trec_eval                       | Same development qrels                                                                                     | Same as Approach 1                                   |
| 9. Compare the metrics                 | NDCG@100, Recall@100, MRR                                                                                  | Same as Approach 1                                   |
| 10. Choose the best system             | Higher NDCG@100 goes into the online evaluation                                                            | Same as Approach 1                                   |

```mermaid
flowchart TB
  subgraph A1["Approach 1"]
    direction LR
    q1[Query] --> s1["Search in title, brand, bullet points,<br/>colour and description (LM Dirichlet)"] --> r1[Results]
  end
  subgraph A2["Approach 2"]
    direction LR
    q2[Query] --> n2[Synonyms and negations] --> s2["Search in one combined field (DFR)"] --> rr2[Re-ranking of the top 100] --> r2[Results]
  end
```

Every change is tested on the development queries with trec_eval. We keep the configuration that works best, but each approach keeps its main idea even if one step doesn't help, and we document those results too.

## 4. Approach 1: LM Dirichlet and field weighting

Approach 1 improves how the products are stored in the index. All of it can be done with settings in Elasticsearch.

**Step 1: add metadata to the products.** We take brand, bullet_points and color from the catalogue and add them as extra fields. Brand is filled for 94% of the products and bullet points for 87%, so these two should help to find the right products. Colour is missing for about a third of the products, which is why it gets the lowest weight.

**Step 2: define a custom analyzer.** We take our analyzer from Assignment 1, which splits on spaces and punctuation, lowercases and removes English stopwords, and add stemming. Stemming cuts words down to their basic form, so a search for "shirts" also finds "shirt".

**Step 3: index the fields separately and weight them.** A word in the title says more about a product than a word somewhere in a long description, so the fields get different weights: title \> brand \> bullet_points \> description \> color, for example title^3, brand^2, bullet_points^1.5, description^1 and color^0.5. This is also our answer to the long descriptions, because brand and colour get their own fields and the description gets a low weight.

**Step 4: rank with LM Dirichlet.** Instead of BM25 we use a language model with Dirichlet smoothing, also known as the query likelihood model. In Elasticsearch this is one setting in the index. The smoothing depends on how long a document is, which matters with descriptions of 312 words on average.

**Hypothesis 1:** brand and bullet points exist for about 90% of the relevant products, so we expect Approach 1 to beat the baseline on Recall@100 and NDCG@100. The colour field should help less, since it is missing for 29% of the relevant products.

## 5. Approach 2: DFR and phrase re-ranking

Approach 2 uses the same product data, including the metadata from the catalogue, but puts all of it together with the title and description into one combined field without weights. Instead of the product side it works on the query and the ranking.

**Step 1: define an analyzer that keeps product names and model numbers.** It also lowercases, removes stopwords and uses stemming, but it doesn't break model numbers apart. Our analyzer from Assignment 1 turns "AP120H-SL" into "ap120h" and "sl", which can match many unrelated products. Approach 2 keeps the whole number as one token as well.

**Step 2: query expansion with synonyms.** We write a small list of product synonyms like tee = t-shirt, sneakers = trainers or couch = sofa. To find them we look at the development queries where the baseline does badly. Elasticsearch adds the synonyms to the query with a synonym filter, which should help with the vocabulary mismatch problem. We want to keep the list small, about 50 entries, because too many synonyms can pull in wrong products.

**Step 3: handle negations.** 8.1% of the development queries contain "without", "no", "not" or "non", and "without" alone appears in 5.7% of them, for example "magic chef mini fridge without freezer". A keyword search treats "freezer" like any other word and shows fridges with a freezer. Approach 2 takes the word after the negation out of the query and adds it as a must_not condition, so products that mention it are left out. This can also drop good products whose description says "no freezer", and we'll check how often that happens in Assignment 3.

**Step 4: rank with DFR.** DFR (divergence from randomness) is another ranking model that Elasticsearch offers as a setting. It scores a word higher the more its frequency in a product differs from what chance would give. Using it here means our two approaches also compare two different retrieval models.

**Step 5: re-rank the top 100 with a phrase match.** Elasticsearch first finds the results as usual and then re-sorts the top 100 with a second, stricter query. Products whose title contains the query words in the same order move up. A simple first query is followed by a more exact second one, and this only needs the rescore option in the search request.

**Hypothesis 2:** most queries have four words or more and 8.1% contain a negation, so we expect Approach 2 to improve the order of the results most, mainly MRR and NDCG@100. Synonyms should help less, because only 1.45% of the query words appear in no product at all. A synonym can still help when a word exists in the collection but not in the relevant product, and we'll check that in Assignment 3.

### Overview of both approaches

|                                    | Approach 1                                                                | Approach 2                                                                                       |
|------------------------------------|-----------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| Focus                            | How the products are stored                                                 | How the query is processed and the results are ordered                                             |
| Problem from the data analysis   | Long descriptions (312 words on average) in which brand and colour get lost | Long queries (54.8% with four or more words), negations (8.1%), different words for the same thing |
| Product data                     | Corpus plus brand, bullet points and colour                                 | Same as Approach 1                                                                                 |
| Index                            | Five fields with weights                                                    | One combined field without weights                                                                 |
| Query processing                 | Query used as typed                                                         | Model numbers kept, synonyms added, negations as must_not                                          |
| Retrieval model                  | LM Dirichlet                                                                | DFR                                                                                                |
| Ranking                          | One search                                                                  | Top 100 re-ranked by phrase match                                                                  |
| Expected strength                | Recall@100, NDCG@100                                                        | MRR, NDCG@100                                                                                      |

## 6. Evaluation plan

Offline, we create a run file with the top 1000 products per query for each approach and evaluate it with trec_eval on the development queries. We look at three measures:

- **NDCG@100:** are the relevant products near the top? This is our main measure and it's also used for the leaderboard.
- **Recall@100:** how many of the relevant products do we find at all? Both approaches use the metadata, so both should improve on the baseline here.
- **MRR:** how high up is the first relevant product, averaged over all queries? This should get better with the re-ranking in Approach 2.

For the online evaluation we use the approach with the higher NDCG@100 on the development queries and note our choice in the lab book with Assignment 3. Combining both approaches is the obvious next step, and we'd look at it once both runs are evaluated.

## References

- Bernard, N. (2026). Search Engine Technologies, lectures L1–L6, TH Köln.
- [TREC Product Search Track](https://trec-product-search.github.io/).
- Manning, C. D., Raghavan, P. and Schütze, H. (2008). [Introduction to Information Retrieval](http://nlp.stanford.edu/IR-book/). Cambridge University Press.
