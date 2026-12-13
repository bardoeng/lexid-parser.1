# LexID Parser 🇮🇩⚖️

[![PyPI version](https://img.shields.io/badge/pypi-v0.4.2-blue.svg)](https://pypi.org/project/lexid-parser/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)

**LexID Parser** is a lightweight, zero-dependency Python library designed to parse and structure raw Indonesian statutory documents (`UU`, `PP`, `Perpres`, `Permen`, and `Perda`) into clean, machine-readable JSON or Markdown formats.

## Why LexID Parser?
Most legal NLP and document-parsing libraries focus exclusively on US/EU legislative structures. Indonesian regulations follow distinct hierarchical conventions (*Menimbang*, *Mengingat*, *Bab*, *Bagian*, *Paragraf*, *Pasal*, and *Ayat*). LexID Parser turns unstructured statutory text into structured AST/JSON objects ready for search indexing, citation graphs, and RAG pipelines.

## Installation

```bash
pip install lexid-parser
