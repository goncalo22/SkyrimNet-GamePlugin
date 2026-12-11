---
id: memory-recall
title: Memory System
displayed_sidebar: tutorialSidebar
---

#  SkyrimNet Memory System


<p align="center">
  <img src="/SkyrimNet-GamePlugin/img/greybeard.png" alt="vast" width="450"/>
</p>


SkyrimNet’s memory system gives NPCs long-term, context-aware memory — enabling immersive behaviors, dynamic relationships, and narrative consistency. Each memory is generated from actual in-game events and can influence dialogue, emotional state, or behavior.

---

## 📌 Overview

NPCs in SkyrimNet remember what happens around them. Their memories aren’t static — they form, change, and are recalled based on relevance. These memories are built from real events, like conversations, combat, or discoveries, and can persist for the entire game.



### 🧠 How Memories Work in SkyrimNet


In **SkyrimNet**, characters can remember what happens around them — just like people. These memories help shape their responses, personalities, and decisions.

Every time something important occurs (like a conversation, a fight, or a strange encounter), a memory may be created. These memories store:

- **What happened** (a short story or description)
- **Where it happened**
- **Who was involved**
- **How they felt about it**
- **How important it was**

A memory search query generator runs regularly, producing summaries of recent dialogues and events. These summaries are used to search each NPC’s memory and retrieve the five most relevant entries for the current context. In addition, the **player’s last input** to an NPC is also used, verbatim, as a query to pull related memories. This ensures that the injected memories are shaped not only by the broader situation and recent activity, but also by the player’s most recent words to the NPC.
You can check what memories are being sent to the npc in the API requests log, in the dashboard. Look in the prompt request related to the dialogue LLM being used, for that npc.

> Example:  
> A vampire NPC might remember turning a player into a thrall, and that memory could make them act possessively or feel proud. These memories help make SkyrimNet characters feel more alive and consistent.

---

## 🔄 Memory Lifecycle

### 1. **Event Collection**
NPCs continuously observe and participate in game events:
- Conversations
- Combat
- Item transactions
- Proximity to notable actions or actors

Each event is timestamped and stored with metadata (e.g., actors, location, emotion, tags).

### 2. **Segmentation**
Events are grouped into **memorable segments** based on:
- Time gaps (`max_gap`: 60 minutes)
- Duration limits (10–480 minutes)
- Number of events (min: 5, max: 200)

This forms coherent memory blocks like:
- A full dungeon crawl
- A heated argument and its aftermath
- A romantic or traumatic moment

### 3. **Memory Generation**
An LLM summarizes the event segment into a first-person narrative:
- Describes **what happened**, **who was there**, and **how it felt**
- Uses specific places, names, and emotional context
- Follows configurable prompts for tone, detail, and format

Each memory is stored with:
- A **summary** and **details**
- **Emotion tag** (`joyful`, `angry`, `fearful`, etc.)
- **Importance score** (0.0–1.0)
- **Tags** (people, places, activities, items, emotions)
- **Memory type** (e.g., `EXPERIENCE`, `TRAUMA`, `RELATIONSHIP`)

### 4. **Embedding & Storage**
Each memory is embedded using `MiniLM-L6-v2` (384-dimensional vectors) and stored in a **SQLite** database with an **HNSW vector index** for similarity search.

**What is all-MiniLM-L6-v2?**

It's a small llm,  part of the Sentence Transformers family, specifically optimized for mapping sentences and short paragraphs to a 384-dimensional dense vector space.

The model is built on top of Microsoft's MiniLM-L6-H384-uncased as a base and is fine-tuned on over 1 billion sentence pairs using a self-supervised contrastive learning objective.

It is exceptionally lightweight and fast, featuring only around 22 million parameters, making it ideal for real-time and resource-constrained environments.

- MiniLM-L6-v2 → gives you semantic embeddings.

- HNSW index → makes searching those embeddings scalable & fast.



Sstorage, for after the embeddings, can be optimized with a number of settings. Some default ones are:
- Max memories per actor: `1000`
- Min importance to store: `0.2`
- Async memory generation: 10 threads × 100 batch size

---

## 🧠 Memory Retrieval

When an NPC needs to recall, SkyrimNet uses:

### 🔎 Semantic Vector Search
- Uses HNSW + cosine similarity

**What is HNSW?**

HNSW = Hierarchical Navigable Small World graph.
It’s an approximate nearest neighbor (ANN) search algorithm.

Instead of scanning all vectors (which is slow when you have millions), it organizes vectors into a layered graph structure:

Upper layers: sparse "shortcuts" for quickly moving across the vector space.

Lower layers: denser connections for fine-grained nearest-neighbor search.

This structure allows:

Sub-millisecond queries even on millions of vectors.

High recall (close to exact search, but much faster).

Logarithmic scaling as dataset size grows.

🔹 Why use HNSW with MiniLM embeddings?

MiniLM gives you 384-dimensional vectors.

HNSW lets you search those vectors very quickly.

Perfect for semantic search, recommendation systems, clustering.


### 🧮 Relevance Scoring Weights
Each candidate memory is scored with the following weights:

| Signal                | Weight |
|-----------------------|--------|
| Semantic similarity   | 0.35   |
| Temporal proximity    | 0.20   |
| Actor involvement     | 0.20   |
| Emotional match       | 0.10   |
| Keyword relevance     | 0.10   |
| Location match        | 0.05   |

Memories are ranked by score, and only those passing thresholds are considered relevant. You can change those in the settings, but for instance, raising the minimum relevance score would mean that the memories are still stored but npcs wont remember the very mundane events. 

By default there are five memories that are retrieved ( changeable from 1 to 10), ranked by importance and relevance to the ocasion.

---

## 🧪 Memory Types

- `EXPERIENCE`: General lived moments
- `RELATIONSHIP`: Interpersonal dynamics
- `KNOWLEDGE`: Learning or realization
- `LOCATION`: Place-linked impressions
- `SKILL`: Practice or improvement
- `TRAUMA`: Fearful or harmful events
- `JOY`: Happiness, pride, or relief

---

## 🔥 Use Cases

- **Dynamic Dialogue**: NPCs reference past conversations, betrayals, or help.
- **Behavioral Logic**: Memory of fear or violence can make NPCs hostile or cautious.
- **Relationship Tracking**: NPCs track favor, betrayal, romance, or tension.
- **Emergent AI**: The world remembers what you do — and reacts accordingly.

---

## 🛠 Technical Stack

- **Embedding Model**: `MiniLM-L6-v2`
- **Vector Store**: SQLite + HNSW (Ef=200, M=16)
- **Prompt Templates**: Editable `.inja` files for each memory type
- **Memory Processing**: Fully in-DLL, async-safe, mod-editable
- **Interaction**: Via Custom Actions, YAML logic, and LLM context queries

---

## 🧰 Related Tools

- `Memory Creator`: Generates full first-person narrative memories.
- `Memory Ranker`: Scores and selects relevant memories for LLM prompts.
- `Event Analyzer`: Filters raw event streams for memory-worthiness.
- `Custom Action Designer`: Hooks behavior to memory conditions.

---

## 📦 Example Memory

```json
{
  "content": "I still remember watching the prisoner bleed out that Thalmor agent at Northwatch Keep. I wasn’t ready for how fast it happened.",
  "location": "Northwatch Keep",
  "emotion": "surprised",
  "importance_score": 0.85,
  "tags": ["prisoner", "thalmor", "northwatch", "murder", "fear", "stealth", "betrayal"],
  "type": "TRAUMA"
}

``` 

## 🧩 Integration

SkyrimNet can feed these memories into:

- **NPC Dialogue Generation**  
  NPCs can reference specific events, locations, or past interactions dynamically.

- **Relationship Decay or Growth**  
  Memories influence long-term emotional state and trust toward other actors, including the player.

- **LLM-Driven Decision-Making**  
  When NPCs choose actions, they can consult recent or emotionally weighted memories to guide their response.

- **Arousal / Reactivity Systems**  
  High-importance or traumatic memories can affect NPC alertness, combat stance, or dialogue tone.

It also supports:

- **Contextual Memory Chaining** – linking memories in dialogue or planning.
- **Emotional Triggers** – activating responses when a memory matches the current mood or situation.
- **Filtered Recall** – using YAML or Papyrus-based logic to determine which memories are relevant to the current AI context.


SkyrimNet collects in-game events and groups them into memory segments. Events include interactions, dialogue, combat, actors, locations and other relevant information. Once a segment is ready, an LLM processes it into a narrative memory, which is stored in the database together with metadata such as importance, emotional classification and tags.
Memory processing and storage
Background processing handles memory generation independently of dialogue interactions. Segmentation determines which events belong together:


<p align="center">
  <img src="/SkyrimNet-GamePlugin/img/MemoriesSaadia.PNG" alt="construction" width="1200"/>
</p>




###Segment Boundaries
Segmentation determines how collected events are grouped before being processed into memories. The goal is to keep related events together while separating unrelated activities into distinct segments.
- Max Time Gap: Defines the maximum allowed time between consecutive events. A longer gap creates a new segment.
- Min Segment Duration: Minimum duration required for a segment to be considered valid for memory generation.
- Max Segment Duration: Forces a new segment when the current segment becomes too long.
- Max Events Per Segment: Limits the number of events grouped into a single segment, preventing excessively large memory-generation tasks.
- Min Events Per Segment: Minimum number of events required for a segment to be considered valid.
These boundaries control how gameplay history is divided into manageable groups. Once a segment meets the validity requirements, it can be processed into a narrative memory.


Stored memories are converted into numerical vectors (embeddings) to support semantic searches. The default embedding model is Bekko Embedding v1, which supports multilingual retrieval. Changing the model requires existing memories to be re-embedded.


<p align="center">
  <img src="/SkyrimNet-GamePlugin/img/thresholds.PNG" alt="construction" width="1200"/>
</p>











When an NPC needs to recall something, SkyrimNet searches its memory index using contextual queries. Retrieval combines semantic similarity with other relevance signals, including temporal proximity, actor involvement, emotional relevance, location and keyword matches.

The default maximum is 5 memories per retrieval. Each actor has an initial memory index capacity of 5,000 entries, which can grow beyond that value.
Performance settings
These settings control background processing and indexing:
Setting	Default	Purpose
Max Concurrent Generations	10	Parallel memory generation tasks
Re-embed Threads	2	CPU threads used for re-indexing
Memory Batch Size	100	Memories processed per cycle
In short, the system has three main stages: collecting and segmenting events, generating and storing memories, and retrieving relevant memories when needed. The settings control when memories are created, which ones are retained, how they are indexed, and how many are supplied to the NPC's context.



### Retrieval Thresholds

Retrieval thresholds control which memories are considered relevant enough to be included in an NPC's context. They determine how closely a memory must match the search query and how related memories are selected.

- **Similarity Threshold:** Minimum semantic similarity required for a memory to qualify for retrieval. Lower values allow broader matches, while higher values return more closely related memories.
- **Min Relevance Score:** Minimum overall relevance score required for a memory to be included. Unlike similarity alone, this considers multiple relevance factors, such as time, actors, emotions, location and keywords.
- **Player Input Memory Floor:** Ensures that when the player speaks to an NPC, the memory most closely related to the player's input can still be included, even if it falls below the normal retrieval thresholds. The similarity must still meet this minimum.
- **Related Player Input Memories:** Number of additional memories related to the one selected from the player's input that can also be included. This helps provide context from surrounding events or the continuation of an interaction.
- **Related Memory Cut:** Minimum similarity required for an additional memory to be considered related to the selected player-input memory. Lower values allow more loosely related memories; higher values require stronger connections.

Together, these settings balance retrieval precision against recall: stricter thresholds reduce unrelated memories, while more permissive thresholds increase the chance of retrieving relevant information that might otherwise be missed.





### Conversation Search

Conversation Search retrieves memories related to the ongoing dialogue. It uses a separate search process from the regular player-input memory search, with its own similarity and relevance settings.

- **LLM Search Query:** When enabled, a meta-model generates a short search query after each NPC reply and player input. This query is used to search for memories relevant to the broader conversation. When disabled, the search uses the recent conversation directly, without an additional LLM call.
- **Conversation Search Similarity:** Minimum semantic similarity required for a memory to qualify for conversation-based retrieval. Higher values make retrieval more selective, while lower values allow broader matches.
- **Conversation Search Min Relevance:** Minimum overall relevance score required for a memory to be included in conversation search. Setting this to `0` disables this additional filter, leaving similarity as the only threshold.

Conversation Search has independent thresholds from regular player-input retrieval, allowing its sensitivity to be configured separately.





### Decision Gate

Decision Gate adds an LLM-based selection step to memory retrieval. Instead of relying exclusively on similarity scores, a decision model examines candidate memories and determines which ones actually relate to the player's current input and which belong to the same underlying subject. This helps distinguish memories that are semantically similar but concern different events or topics.

- **Decision Gate:** Enables the additional decision-making step. The model evaluates candidate memories and selects those relevant to the player's input. Requires a configured decisions route (OpenRouter API key). If unavailable or no suitable memories are identified, the normal retrieval process is used.
- **Min Probability:** Controls how confident the decision model must be before accepting a memory. Lower values make retrieval more inclusive but increase the possibility of unrelated memories being selected.
- **Candidates Per Search:** Controls how many potential memories are presented to the decision model from each search source. More candidates provide a wider selection but increase processing requirements.
- **Max Picks:** Limits how many memories can be selected as directly relevant to the player's input. Additional selections must have at least half the probability of the strongest candidate.
- **Support Min Probability:** Sets the confidence required for a memory to qualify as supporting context for another selected memory. This helps retrieve related events, such as what happened before or after a particular incident.
- **Support Picks:** Limits the number of additional supporting memories that can accompany the primary selections.
- **Decision Timeout:** Maximum time allowed for the decision model to respond. If it takes too long, retrieval falls back to the regular search process.
- **Record Recall Debug:** Enables detailed logging of retrieval decisions, including candidate memories, relevance scores, model rankings and final selections. Useful for investigating why particular memories were included or excluded.

**Recommendations:**
- Keep Decision Gate disabled unless you have a configured decisions route and want the additional LLM-based filtering.
- Lower probability thresholds favour recall (finding more potentially relevant memories), while higher thresholds favour precision (avoiding unrelated memories).
- Avoid excessively large candidate counts, as they increase the amount of information the decision model must evaluate.
- Keep the timeout at its default unless you have a specific reason to change it.

Decision Gate is an additional filtering layer, not a replacement for vector search. Its purpose is to evaluate the actual relationship between memories and the current conversation rather than relying solely on embedding similarity.




### Scoring Weights

Scoring weights determine how much each factor contributes to a memory's final relevance score during retrieval. Each candidate memory is evaluated across several dimensions, and their weighted scores are combined to determine which memories are most relevant to the current context.

- **Semantic Weight:** Measures how closely the meaning of a memory matches the search query. This is the main factor for finding memories related to the current topic, even when different words are used.
- **Temporal Weight:** Gives preference to memories based on their time proximity. More recent events can receive higher scores than older ones.
- **Actor Weight:** Measures the relevance of the characters involved in a memory, prioritizing events involving actors relevant to the current interaction.
- **Emotional Weight:** Considers emotional relevance, favouring memories with emotional context related to the current situation.
- **Location Weight:** Gives additional relevance to memories associated with the current location or places related to the interaction.
- **Keyword Weight:** Evaluates direct keyword matches between the search query and stored memory content, complementing semantic similarity.

**Recommendations:**
- Keep Semantic Weight as the dominant factor, since understanding the subject of a memory is generally more important than matching secondary details.
- Actor Weight is particularly useful for NPC-specific recall, helping prioritize memories involving the NPC or relevant characters.
- Avoid giving Temporal Weight too much influence, as important events should remain retrievable even after considerable time has passed.
- Emotional and Location Weights can help refine contextual recall, but should remain secondary factors.
- Keyword Weight complements semantic search and can help retrieve memories containing specific names, places or terms.

The weights should be balanced rather than optimized independently. Increasing one factor changes its influence relative to the others, affecting which memories rank highest during retrieval.








### Vector Index

The vector index controls how memories are organized for similarity searches. SkyrimNet uses HNSW (Hierarchical Navigable Small World), an indexing algorithm that allows efficient searches across large collections of memory embeddings.

- **HNSW Ef Construction:** Controls how thoroughly the index searches for neighbouring vectors when it is being built. Higher values can improve index quality and search accuracy, but increase indexing time and resource usage.
- **HNSW M Parameter:** Controls the number of connections maintained between vectors in the index. Higher values create a more interconnected index, potentially improving retrieval quality at the cost of increased memory usage and indexing overhead.

**Recommendations:**
- Keep Ef Construction around its default unless you have a large memory database and want to experiment with retrieval quality.
- Keep M at its default for most installations. Increasing it can improve search quality, but also increases memory consumption.
- Avoid changing these values unnecessarily. They primarily affect the vector index structure rather than the relevance logic used to rank retrieved memories.

These parameters involve a trade-off between search quality, indexing performance and memory consumption.