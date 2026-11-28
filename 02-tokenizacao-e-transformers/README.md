# Tokenização e Transformers

Tokenização por palavras, caracteres e subpalavras (BPE), arquitetura Transformer (encoder e decoder), geração autoregressiva, temperatura, estratégias de sampling, SFT e alinhamento.

**Apresentação:** [Geração de Texto Autoregressiva](Geracao_de_Texto_Autoregressiva.pdf) — Gustavo Luiz Bueno Pereira, Artur Matos Andrade e Thiago Pedroso de Jesus

> **Começando do zero?** A apresentação [Introdução ao NLP (Iniciante)](../extras-grupo-nlp/Introducao_ao_NLP_Iniciante.pdf), do Grupo de Estudos de NLP, explica o BPE passo a passo.

## Para começar
- [Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) — Andrej Karpathy. Implementa BPE do zero.
- [Capítulo de Tokenizers do curso da Hugging Face](https://huggingface.co/learn/llm-course/chapter6/1)
- [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — Jay Alammar
- [The Illustrated GPT-2](https://jalammar.github.io/illustrated-gpt2/) — Jay Alammar. Foco no decoder e na geração.
- [How to generate text](https://huggingface.co/blog/how-to-generate) — Hugging Face. Greedy, beam search, top-k e top-p.

## Para aprofundar
- [Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY) — Karpathy ([código: nanoGPT](https://github.com/karpathy/nanoGPT))
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762) — Vaswani et al., 2017. Artigo original do Transformer.
- [Neural Machine Translation of Rare Words with Subword Units](https://arxiv.org/abs/1508.07909) — Sennrich et al., 2016. BPE aplicado a NLP.
- [Language Models are Unsupervised Multitask Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) — Radford et al., 2019. GPT-2.
- [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) — Ouyang et al., 2022. InstructGPT: SFT + RLHF.
- [Direct Preference Optimization](https://arxiv.org/abs/2305.18290) — Rafailov et al., 2023. Alinhamento direto com pares escolhida/rejeitada.
