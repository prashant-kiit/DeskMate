# Multimodal RAG — Very Concise Tutorial

## What it is

RAG retrieves relevant data from a knowledge base and gives it to an LLM with the user's question. **Multimodal RAG** does this with text plus images, and can handle video/audio by converting them into frames and a transcript.

## Architecture

```mermaid
flowchart TD
    A[Video / documents] --> B[Extract frames + audio]
    B --> C[Audio → text transcript]
    B --> D[Image frames]
    C --> E[Text embeddings]
    D --> F[Image / multimodal embeddings]
    E --> G[(LanceDB: text collection)]
    F --> H[(LanceDB: image collection)]
    Q[User question] --> R[Retriever / similarity search]
    G --> R
    H --> R
    R --> S[Relevant text + original images]
    M[Video metadata] --> L[Multimodal LLM]
    S --> L
    Q --> L
    L --> O[Answer]
```

**Core flow:** ingest → embed/store → retrieve top matches → send the question, retrieved text/images, and metadata to a vision-capable LLM.

## Minimal video example

The transcript's implementation uses MoviePy to extract frames/audio, Whisper for transcription, LlamaIndex for the multimodal index, LanceDB for storage, and a vision-capable LLM for generation.

### 1. Install

```bash
pip install moviepy openai-whisper llama-index llama-index-vector-stores-lancedb llama-index-multi-modal-llms-openai
```

Set `OPENAI_API_KEY` and `VISION_MODEL` in your environment. The transcript mentions GPT-4 Vision and Gemini Pro Vision; use a model identifier supported by your provider.

### 2. Turn video into frames + transcript

```python
from pathlib import Path
import os
import json
import whisper
from moviepy.editor import VideoFileClip

VIDEO = Path("input_video.mp4")
DATA = Path("mixed_data")
DATA.mkdir(exist_ok=True)
AUDIO = DATA / "audio.wav"
TRANSCRIPT = DATA / "transcript.txt"

# Video → image frames (0.2 frames/second, as in the transcript)
clip = VideoFileClip(str(VIDEO))
clip.write_images_sequence(str(DATA / "frame_%04d.png"), fps=0.2)
clip.audio.write_audiofile(str(AUDIO))

# Audio → text → later embedded as text
asr = whisper.load_model("base")
transcript = asr.transcribe(str(AUDIO))["text"]
TRANSCRIPT.write_text(transcript, encoding="utf-8")

metadata = {"source_video": VIDEO.name}
(DATA / "metadata.json").write_text(json.dumps(metadata), encoding="utf-8")
clip.close()
```

### 3. Index text + images in LanceDB

```python
from llama_index.core import Document, StorageContext
from llama_index.core.schema import ImageDocument
from llama_index.core.indices import MultiModalVectorStoreIndex
from llama_index.vector_stores.lancedb import LanceDBVectorStore

text_store = LanceDBVectorStore(uri="./lancedb", table_name="text_collection")
image_store = LanceDBVectorStore(uri="./lancedb", table_name="image_collection")
storage = StorageContext.from_defaults(
    vector_store=text_store,
    image_store=image_store,
)

text_docs = [Document(text=transcript, metadata=metadata)]
image_docs = [
    ImageDocument(image_path=str(path), metadata=metadata)
    for path in sorted(DATA.glob("frame_*.png"))
]

index = MultiModalVectorStoreIndex.from_documents(
    text_docs + image_docs,
    storage_context=storage,
)
retriever = index.as_retriever(
    similarity_top_k=3,       # text matches
    image_similarity_top_k=5, # image matches
)
```

### 4. Retrieve, then generate with text + images

```python
from llama_index.multi_modal_llms.openai import OpenAIMultiModal

question = "Explain the main idea shown in this video."
hits = retriever.retrieve(question)

text_context = "\n".join(
    hit.node.get_content()
    for hit in hits
    if hit.node.get_content().strip()
)

# Keep the original retrieved images available to the multimodal LLM.
retrieved_images = []
for hit in hits:
    node = hit.node
    path = getattr(node, "image_path", None) or node.metadata.get("file_path")
    if path and Path(path).is_file():
        retrieved_images.append(ImageDocument(image_path=str(path)))

llm = OpenAIMultiModal(
    model=os.environ["VISION_MODEL"],
    api_key=os.environ["OPENAI_API_KEY"],
    max_new_tokens=300,
)
prompt = f"""Answer using only the supplied retrieved context and images.
Video metadata: {json.dumps(metadata)}
Retrieved text: {text_context}
Question: {question}
If the evidence is insufficient, say so."""

answer = llm.complete(prompt, image_documents=retrieved_images)
print(answer)
```

> **Note:** The transcript describes these components and steps, but does not provide a complete, version-pinned script. LlamaIndex image-node fields and multimodal model APIs can vary by release; adjust the retrieval-result image-path extraction to the installed version. Keep the original images, not just their embeddings, so they can be passed to the vision model.

## Two patterns mentioned in the transcript

1. **Direct retrieval:** embed text and images, retrieve matches, pass the retrieved text and original images to a multimodal LLM.
2. **Summary retrieval:** generate text summaries for images/tables, embed and retrieve those summaries, then pass the summaries plus the original source data to the LLM.

**Remember:** embeddings help find relevant items; the multimodal LLM generates the final answer from the question and retrieved evidence.
