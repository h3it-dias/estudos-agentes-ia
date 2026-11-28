# RAG (Retrieval-Augmented Generation)

Transformer encoder e embeddings de sentenças e a pipeline de RAG: chunking, recuperação clássica e semântica, encoders e geração. Inclui leituras sobre RAG avançado (rerankers, RAG como tool, filtros por agentes), tema previsto no grupo cujo encontro não aconteceu.

**Apresentações:**
- [RAG & Encoders](APRESENTACAO_DA_DUPLA_DE_NLP_DA_T7_UFGTeX-Presentation___Showcase.pdf) — Caio Gonçalves Sardinha e Roberto Caetano Neto. Alucinação e limites dos LLMs, origem do RAG, pipeline, técnicas de chunking, TF-IDF e BM25, recuperação semântica, Transformers, BERT, E5 e fine-tuning vs. RAG.
- [RAG (Retrieval-Augmented Generation)](encontro4-1.pdf) — Thiago Pedroso de Jesus, de uma edição anterior do grupo de estudos. Alucinação e limites do treinamento, in-context learning, TF-IDF, busca esparsa vs. densa, pipeline completa (parsing, chunking, retriever, banco vetorial) e uma visão geral de GraphRAG, Agentic RAG, busca híbrida, RAG multimodal e CAG.

## Materiais da apresentação de Caio e Roberto
- [Notebook: RAG com LangChain, Chroma e Ollama](materiais/RAG___FreeCodeCamp.ipynb) — pipeline completa (indexação, chunking, embeddings e geração) usada na demo ao vivo
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](materiais/NeurIPS-2020-retrieval-augmented-generation-for-knowledge-intensive-nlp-tasks-Paper-1.pdf) — Lewis et al., 2020 (PDF)
- [Attention Is All You Need](materiais/1706_03762v7_1.pdf) — Vaswani et al., 2017 (PDF)

## Para começar
- [Learn RAG From Scratch](https://www.youtube.com/watch?v=sVcwVQRHIc8) — curso em vídeo do freeCodeCamp com um engenheiro da LangChain ([código: rag-from-scratch](https://github.com/langchain-ai/rag-from-scratch))
- [The Illustrated BERT](https://jalammar.github.io/illustrated-bert/) — Jay Alammar. Como funciona um encoder.
- [Introducing Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval) — Anthropic. Visão prática de como melhorar a busca num RAG.
- Documentação do [LangChain](https://docs.langchain.com) e do [LlamaIndex](https://developers.llamaindex.ai/python/framework/), com tutoriais de RAG básico e agêntico.

## Ferramentas usadas na apresentação do Thiago
- [PyMuPDF](https://pymupdf.readthedocs.io) — extração de texto de PDFs
- [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) — modelo de embeddings
- [ChromaDB](https://docs.trychroma.com) — banco vetorial

## Para aprofundar: RAG básico
- [BERT](https://arxiv.org/abs/1810.04805) — Devlin et al., 2018
- [Text Embeddings by Weakly-Supervised Contrastive Pre-training (E5)](https://arxiv.org/abs/2212.03533) — Wang et al., 2022. Modelo de embeddings apresentado nos slides. Disponível apenas no arXiv.
- [Sentence-BERT](https://arxiv.org/abs/1908.10084) — Reimers & Gurevych, 2019. Embeddings de frases para busca semântica.
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401) — Lewis et al., 2020. Artigo original do RAG.
- [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997) — Gao et al., 2023. Disponível apenas no arXiv.

## Para ir além: RAG avançado
- [Passage Re-ranking with BERT](https://arxiv.org/abs/1901.04085) — Nogueira & Cho, 2019. Rerankers com cross-encoder. Disponível apenas no arXiv.
- [ColBERT](https://arxiv.org/abs/2004.12832) — Khattab & Zaharia, 2020. Late interaction.
- [HyDE: Precise Zero-Shot Dense Retrieval without Relevance Labels](https://arxiv.org/abs/2212.10496) — Gao et al., 2022
- [Self-RAG](https://arxiv.org/abs/2310.11511) — Asai et al., 2023
- [Corrective RAG](https://arxiv.org/abs/2401.15884) — Yan et al., 2024
- [From Local to Global: A Graph RAG Approach](https://arxiv.org/abs/2404.16130) — Edge et al., 2024. GraphRAG. Disponível apenas no arXiv.
- [Don't Do RAG: When Cache-Augmented Generation is All You Need](https://arxiv.org/abs/2412.15605) — Chan et al., 2024. CAG.
- [Agentic Retrieval-Augmented Generation: A Survey](https://arxiv.org/abs/2501.09136) — Singh et al., 2025. Disponível apenas no arXiv.
