---
layout: integration
name: Webcite
description: Parse documents to Markdown, search sources and verify claims with citations bound to source passages
authors:
  - name: Webcite
    socials:
      github: strategyconnect
pypi: https://pypi.org/project/webcite-haystack/
repo: https://github.com/strategyconnect/webcite-haystack
report_issue: https://github.com/strategyconnect/webcite-haystack/issues
type: Custom Component
toc: true
version: Haystack 2.0
---

### **Table of Contents**

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

[Webcite](https://webcite.co) is one evidence suite for AI apps and agents: document parsing and OCR to Markdown, claim verification with verdicts, citations bound to source passages, and source search. `webcite-haystack` provides three Haystack components:

| Component | Import | What it does | Credits |
|---|---|---|---|
| `WebciteDocumentConverter` | `haystack_integrations.components.converters.webcite` | PDFs, scans, images, spreadsheets and office files (paths, `ByteStream`s or `https://` URLs) to Markdown `Document`s | Per page, at cost; upload is free |
| `WebciteWebSearch` | `haystack_integrations.components.websearch.webcite` | Sources for a query as `Document`s (passage as content; URL, title, stance in `meta`) and `links` | 2 per search |
| `WebciteClaimVerifier` | `haystack_integrations.components.verifiers.webcite` | A verdict per claim, with the citations it rests on as `Document`s | 4 per claim |

Prices are on [webcite.co/pricing](https://webcite.co/pricing). The Free plan includes 100 credits, renewing every 30 days while credits remain.

## Installation

```bash
pip install webcite-haystack
export WEBCITE_API_KEY=...   # create one at https://webcite.co/api-keys
```

Python 3.10 or newer, Haystack 2.x. The key is read through a Haystack `Secret` (`Secret.from_env_var("WEBCITE_API_KEY")` by default), so pipelines serialize without it.

## Usage

### Convert documents to Markdown

```python
from haystack_integrations.components.converters.webcite import WebciteDocumentConverter

converter = WebciteDocumentConverter()            # mode="lite" for the faster, cheaper read
docs = converter.run(sources=["https://www.irs.gov/pub/irs-pdf/fw9.pdf"])["documents"]
print(docs[0].meta)
print(docs[0].content.splitlines()[0])
```

Output for page 1 of the form, from the response recorded from the API ([webcite.co/samples/doc-irs-w9.json](https://webcite.co/samples/doc-irs-w9.json)):

```text
{'source': 'https://www.irs.gov/pub/irs-pdf/fw9.pdf', 'state': 'complete', 'pages': 1, 'credits': 0.4966}
Form **W-9**
```

Check `meta["state"]`: anything other than `complete` comes with `meta["reason"]` naming what was not read. The request stays open until every page is read; there is no job to poll.

### Verify claims

```python
from haystack_integrations.components.verifiers.webcite import WebciteClaimVerifier

verifier = WebciteClaimVerifier(max_citations=2)
out = verifier.run(claims=["The Great Wall of China is visible from the Moon with the naked eye."])
print(out["verdicts"][0]["result"], out["verdicts"][0]["credits"])
for doc in out["documents"]:
    print(doc.meta["stance"], doc.meta["url"])
```

Output, from the response recorded from the API on 24 November 2026 ([webcite.co/samples/claim-great-wall.json](https://webcite.co/samples/claim-great-wall.json)):

```text
contradicted 4
contradicts https://www.nasa.gov/image-article/great-wall/
inconclusive https://www.britannica.com/question/Can-you-see-the-Great-Wall-of-China-from-space
```

Each document's content is the source passage the citation is bound to. Pass `source_urls` to check claims against given pages instead of a web search. `verdicts[i]["response"]` keeps the full API response.

### Search sources

```python
from haystack_integrations.components.websearch.webcite import WebciteWebSearch

search = WebciteWebSearch(top_k=3)
result = search.run(query="Apple total net sales fiscal 2024")
print(result["links"])
```

### In a pipeline

```python
from haystack import Pipeline

from haystack_integrations.components.converters.webcite import WebciteDocumentConverter
from haystack_integrations.components.verifiers.webcite import WebciteClaimVerifier
from haystack_integrations.components.websearch.webcite import WebciteWebSearch

pipe = Pipeline()
pipe.add_component("convert", WebciteDocumentConverter(mode="lite"))
pipe.add_component("search", WebciteWebSearch(top_k=3))
pipe.add_component("verify", WebciteClaimVerifier(max_citations=2))

result = pipe.run(
    {
        "convert": {"sources": ["https://www.irs.gov/pub/irs-pdf/fw9.pdf"]},
        "search": {"query": "Apple total net sales fiscal 2024"},
        "verify": {"claims": ["The Great Wall of China is visible from the Moon."]},
    }
)
print(result["convert"]["documents"][0].meta)
print(result["search"]["links"])
print(result["verify"]["verdicts"][0]["result"])
```

All three components support `to_dict` and `from_dict`, so pipelines round-trip through YAML.

### License

`webcite-haystack` is distributed under the terms of the [MIT](https://github.com/strategyconnect/webcite-haystack/blob/main/LICENSE) license.
