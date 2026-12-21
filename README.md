# Awesome Open Answer Engines

A curated list of open source answer engines, deep research agents, search backends, benchmarks and papers for building AI search that answers questions from the web with sources.

A classic search engine returns a list of links and leaves the reading to you. An answer engine goes one step further: it sends your question to one or more search engines, fetches the top pages, pulls out the relevant passages and asks a language model to write an answer that cites where each claim came from. "Deep research" agents repeat that loop many times, planning follow-up searches and writing a longer report. Well-known hosted examples exist, but every part of the pipeline can also be run with open source software on your own machines, with your own choice of search backend and model. This list collects those open projects, the self-hostable search engines they sit on, and the benchmarks and papers used to measure whether their answers are correct.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are related to the maintainers of this list; see [Disclosure](#disclosure).

## Contents

- [Answer engines](#answer-engines)
- [Deep research agents](#deep-research-agents)
- [Search backends](#search-backends)
- [Training search agents](#training-search-agents)
- [Benchmarks](#benchmarks)
- [Research](#research)
- [Related lists](#related-lists)

## Answer engines

- [Khoj](https://github.com/khoj-ai/khoj) - Self-hostable personal assistant that answers questions from your documents and the web, with citations (AGPL-3.0).
- [LLM Answer Engine](https://github.com/developersdigest/llm-answer-engine) - Next.js example of a Perplexity-style answer engine that combines web search results, a language model and follow-up questions.
- [Morphic](https://github.com/miurla/morphic) - AI search engine with a generative user interface that can run with several model providers and search backends.
- [Onyx](https://github.com/onyx-dot-app/onyx) - Self-hostable chat and search interface over connected workplace apps and the web, with cited answers. Community Edition is MIT licensed; ee directories use a separate enterprise licence.
- [Polymathy](https://github.com/Skelf-Research/polymathy) - Rust web service that queries SearxNG, fetches the result pages and returns chunked passages with their sources, as a backend for answer engines (maintained by the list authors).
- [Scira](https://github.com/zaidmukaddam/scira) - Minimal AI search engine, formerly MiniPerplx, that answers questions with web search and citations (AGPL-3.0).
- [slorg](https://github.com/Skelf-Research/slorg) - Node.js search tool that extracts entities from a query into a knowledge graph, searches the web and ranks results with a language model (maintained by the list authors).
- [Vane](https://github.com/ItzCrazyKns/Vane) - Self-hostable AI answering engine, formerly Perplexica, that uses SearxNG and local or hosted models.

## Deep research agents

- [Deep Research](https://github.com/dzhng/deep-research) - Small TypeScript agent that runs iterative web searches and writes a research report.
- [GPT Researcher](https://github.com/assafelovic/gpt-researcher) - Autonomous agent that plans research questions, searches the web or local documents and writes a cited report.
- [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) - Research assistant that runs iterative searches with local or hosted models and keeps data on your machine.
- [node-DeepResearch](https://github.com/jina-ai/node-DeepResearch) - Jina AI agent that keeps searching, reading pages and reasoning until it finds an answer or uses up its token budget.
- [Open Deep Research (smolagents)](https://github.com/huggingface/smolagents/tree/main/examples/open_deep_research) - Hugging Face example of a deep research agent built with smolagents.
- [STORM](https://github.com/stanford-oval/storm) - Stanford system that researches a topic through simulated conversations and writes a full-length, cited article.

## Search backends

- [DDGS](https://github.com/deedy5/ddgs) - Python metasearch library that aggregates results from several web search services.
- [Marginalia Search](https://github.com/MarginaliaSearch/MarginaliaSearch) - Independent search engine with its own crawler and index, focused on text-oriented websites (AGPL-3.0).
- [SearXNG](https://github.com/searxng/searxng) - Self-hostable metasearch engine with a JSON API, used as the search backend by many open answer engines (AGPL-3.0).
- [YaCy](https://github.com/yacy/yacy_search_server) - Peer-to-peer web search engine and intranet search appliance with its own crawler (GPL-2.0 or later).

## Training search agents

- [Search-R1](https://github.com/PeterGriffinJin/Search-R1) - Reinforcement learning framework for training language models to reason and call search engines in turn.

## Benchmarks

- [FRAMES](https://huggingface.co/datasets/google/frames-benchmark) - Google dataset of multi-hop questions for evaluating factuality, retrieval and reasoning in retrieval-augmented systems.
- [simple-evals](https://github.com/openai/simple-evals) - OpenAI evaluation code that includes the SimpleQA and BrowseComp benchmarks for short factual answers and web browsing.

## Research

- [Assisting in Writing Wikipedia-like Articles From Scratch with Large Language Models](https://arxiv.org/abs/2402.14207) - Paper describing STORM.
- [BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents](https://arxiv.org/abs/2504.12516) - Paper introducing a benchmark of hard-to-find facts that require persistent web browsing.
- [Fact, Fetch, and Reason: A Unified Evaluation of Retrieval-Augmented Generation](https://arxiv.org/abs/2409.12941) - Paper introducing the FRAMES dataset.
- [FreshLLMs: Refreshing Large Language Models with Search Engine Augmentation](https://arxiv.org/abs/2310.03214) - Paper introducing the FreshQA benchmark and a prompting method that adds search results to answers.
- [Measuring short-form factuality in large language models](https://arxiv.org/abs/2411.04368) - Paper introducing the SimpleQA benchmark.
- [Search-R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning](https://arxiv.org/abs/2503.09516) - Paper describing the Search-R1 training method.
- [WebGPT: Browser-assisted question-answering with human feedback](https://arxiv.org/abs/2112.09332) - Early paper on a language model that browses the web and cites sources in its answers.

## Related lists

- [Awesome-Deep-Research](https://github.com/DavidZWZ/Awesome-Deep-Research) - Papers and resources on agentic deep research.
- [Awesome-Perplexity-Alternative](https://github.com/Yevanchen/Awesome-Perplexity-Alternative) - Earlier list of open source Perplexity alternatives (no longer updated).

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by Skelf-Research, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
