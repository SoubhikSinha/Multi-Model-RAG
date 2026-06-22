# **Multi-Modal RAG @ `OpenAI`**

This repository implements a multimodal Retrieval-Augmented Generation (RAG) pipeline that enables unified understanding and retrieval across textual and visual content extracted from documents using [OpenAI](https://openai.com/) models and the [LangChain](https://github.com/langchain-ai/langchain) ecosystem. The architecture is centered around `1-multiModelOpenAI.ipynb`, where PDF ingestion, multimodal embedding generation, retrieval, and response orchestration are implemented as a single end-to-end workflow. PDF parsing and content extraction are performed using [PyMuPDF](https://pymupdf.readthedocs.io/) while preserving both textual and embedded visual information for downstream retrieval.

A unified embedding layer is constructed using [OpenAI CLIP](https://github.com/openai/CLIP) (`clip-vit-base-patch32`) through the [Transformers](https://huggingface.co/docs/transformers/index) library, allowing images and text to be projected into a shared semantic vector space. Extracted document text is segmented using LangChain text splitting utilities, transformed into multimodal embeddings, and stored within a [FAISS](https://github.com/facebookresearch/faiss) vector index for efficient similarity retrieval across modalities. Image processing and preprocessing pipelines are supported using [Pillow](https://python-pillow.org/) together with [PyTorch](https://pytorch.org/) for model execution and tensor operations.

At query time, user prompts are embedded into the same CLIP representation space and matched against stored document chunks through semantic search. Retrieved text passages and associated document images are dynamically assembled into structured multimodal prompts and forwarded to `gpt-4.1` through [LangChain OpenAI](https://python.langchain.com/docs/integrations/chat/openai/) abstractions, enabling generation grounded simultaneously in extracted document text and visual context. The retrieval pipeline supports contextual reasoning directly over diagrams, figures, and document layouts rather than relying exclusively on OCR-derived text.

The implementation demonstrates a practical foundation for multimodal document intelligence workflows including visual question answering, document understanding, image-aware retrieval, and contextual knowledge extraction from complex PDFs. Development and experimentation are designed to run interactively through Jupyter notebooks with reproducible dependency management and modular retrieval stages that can be extended into production-grade multimodal agent architectures.
<br>
<br>

## **References**
[Krish Naik](https://github.com/krishnaik06)
