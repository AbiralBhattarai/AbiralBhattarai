<p align="center">
  <a href="https://www.abiral-bhattarai.com.np/"><img src="assets/hero.svg" width="100%" alt="Hi, I'm Abiral, an AI/ML engineer in Kathmandu. I train the model, then build everything it takes to ship it."></a>
</p>

<p align="center">
  <a href="https://www.abiral-bhattarai.com.np/"><b>portfolio</b></a> &nbsp;/&nbsp;
  <a href="https://www.abiral-bhattarai.com.np/abiral-bhattarai-cv.pdf"><b>cv</b></a> &nbsp;/&nbsp;
  <a href="https://www.linkedin.com/in/abiral-bhattarai/"><b>linkedin</b></a> &nbsp;/&nbsp;
  <a href="mailto:abiralbh.101@gmail.com"><b>email</b></a>
</p>

### `ls ~/shipped`

<p align="center">
  <a href="https://github.com/AbiralBhattarai/sectra"><img src="assets/sectra.svg" width="390" alt="Sectra: a local AI video studio and MCP server. Long videos in, captioned clips out."></a>
  <a href="https://github.com/AbiralBhattarai/riny"><img src="assets/riny.svg" width="390" alt="riny: typed, validated WebSocket messages for async Python."></a>
  <a href="https://github.com/AbiralBhattarai/retenos"><img src="assets/retenos.svg" width="390" alt="Retenos: an MCP server that turns AI study sessions into sourced flashcards."></a>
  <a href="https://github.com/AbiralBhattarai/usus"><img src="assets/usus.svg" width="390" alt="Usus: workflow memory for Claude Code."></a>
</p>

```bash
uvx sectra-mcp                           # long videos -> captioned clips
pip install riny                         # typed websockets for async python
claude mcp add retenos -- uvx retenos    # study sessions -> flashcards
uv tool install usus                     # claude does it once, remembers it after
```

### `cat paper.bib`

<p align="center">
  <a href="https://doi.org/10.3126/jacem.v11i1.84250"><img src="assets/paper.svg" width="100%" alt="A peptide sequence fed to LSTM, TCN and Transformer models to predict MHC-II binding."></a>
</p>

**Comparative Study of Deep Learning Models for MHC-II and Epitope Binding Affinity Prediction**, JACEM 2025. [Paper](https://doi.org/10.3126/jacem.v11i1.84250) / [case study](https://www.abiral-bhattarai.com.np/work/binding-affinity/) / [code](https://github.com/AbiralBhattarai/Protein_Pep_Binding_Affinity_Pred)

### `git log --questions`

| I wondered | so I built |
| :-- | :-- |
| Is this link safe to click? | [Kawach](https://www.abiral-bhattarai.com.np/work/malicious-url/), an LSTM that reads URLs inside a Chrome extension |
| Can an agent ask before it acts? | [Marketing agent](https://github.com/AbiralBhattarai/marketing_agent), a LangGraph agent that stops twice for a human |
| Are these two faces the same person? | [Face matching](https://github.com/AbiralBhattarai/Face_matching), a Siamese network |
| Can Whisper follow how Kathmandu actually talks? | [Nepanglish Whisper](https://www.abiral-bhattarai.com.np/work/nepanglish-whisper/), fine-tuned on mixed Nepali and English |
| Can a chatbot tell it has heard a question before? | [SemanticRag](https://github.com/AbiralBhattarai/SemanticRag), RAG with a semantic cache |

### `python -m abiral`

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class Abiral:
    role: str = "Jr. AI/ML Engineer @ Veel"
    base: str = "Kathmandu, Nepal"
    utc_offset: float = 5.75  # yes, the .75
    stack: dict[str, list[str]] = field(default_factory=lambda: {
        "agents":  ["LangGraph", "LangChain", "MCP", "OpenAI SDK", "Google Gen AI SDK"],
        "ml":      ["PyTorch", "Keras", "scikit-learn", "spaCy", "NLTK", "pandas", "seaborn"],
        "backend": ["FastAPI", "Django", "Pydantic", "Strawberry GraphQL", "gRPC", "asyncio"],
        "data":    ["PostgreSQL", "MySQL", "SQL Server", "SQLite", "Redis", "Kafka", "S3"],
        "ops":     ["Docker", "Kubernetes", "Argo CD", "GitHub Actions"],
        "langs":   ["Python", "C++", "C", "SQL"],
        "wires":   ["Arduino"],
    })

    def should_use_ai(self, plain_code_wins: bool) -> bool:
        return not plain_code_wins

    def thinking_about(self) -> list[str]:
        return [
            "cost optimization",
            "progressive tool calling",
            "context management",
            "memory for MCP clients",
        ]
```

<p align="center">
  <b>नमस्ते, कुरा गरौं।</b> Always up for talking AI, agents, open source and product.<br><br>
  <img src="https://komarev.com/ghpvc/?username=abiralbhattarai&label=profile%20views&color=ffb31f&style=flat-square" alt="Profile view counter">
</p>
