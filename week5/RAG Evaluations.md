# RAG System Evaluation: Complete Guide & Playbook

## Table of Contents

1. **Overview**
2. **Why Evaluation Matters**
3. **The Three-Step Evaluation Framework**
4. **Evaluation Metrics**
5. **Implementation Guide**
6. **Experimentation Playbook**
7. **Common Pitfalls & Solutions**

---

## Overview

**Core Principle**: RAG (Retrieval-Augmented Generation) is fundamentally a "hack" - a performance optimization that uses vector similarity to filter context. Because it's experimental and empirical by nature, **scientific evaluation is the only way to move from alchemy to engineering**.

### Key Insight

> "A lot about working with LLMs is very experimental, very iterative. The way to make it satisfying is to build evals - find a way to measure performance quantitatively. Then you can experiment, iterate, and have a way to gauge whether you're getting better or worse."

---

## Why Evaluation Matters

### The Good: Why RAG is Powerful

1. **Speed to Deployment**
    
    - Build question-answering systems in minutes
    - Quick prototyping and iteration
2. **Scalability**
    
    - Can handle 100x more data easily
    - Fast query performance even with massive datasets
3. **Context Efficiency**
    
    - Saves context window space
    - Focuses only on relevant information
    - Avoids polluting context with irrelevant data
4. **Cost Effective**
    
    - Much cheaper and faster than fine-tuning
    - No expensive model retraining required

### The Bad: Why RAG is Challenging

1. **It's Fundamentally a Hack**
    
    - Bypasses transformer attention mechanisms
    - Uses vector similarity as a shortcut
    - Lots of "probablys" in the approach
2. **Highly Empirical**
    
    - No universal "right way"
    - Must experiment to find what works
    - Trial and error is unavoidable
3. **Unexpected Failures**
    
    - Can fail on seemingly simple questions
    - "Whack-a-mole" problem solving
    - Fixing one issue may create another
4. **The Tyranny of RAG**
    
    - Best ideas don't always work
    - Unintuitive performance characteristics
    - Results don't always match expectations

### Critical Challenges by Question Type

**Difficult Question Categories:**

- **Spanning**: Questions requiring information across multiple documents
- **Holistic**: Questions about the dataset as a whole
- **Relationship**: Questions about connections between entities
- **Temporal**: Questions about timing and duration
- **Comparative**: Questions comparing multiple entities
- **Numerical**: Questions requiring aggregation

---

## Three-Step Evaluation Framework {#three-step-framework}

### Step 1: Build Your Golden Dataset

**Purpose**: Create reference questions and answers to measure performance against

#### Dataset Components

```json
{
  "question": "Who won the prestigious award in 2023?",
  "keywords": ["Maxine", "Thompson", "IOTY"],
  "reference_answer": "Maxine Thompson won the prestigious inaugural Innovator of the Year award in 2023",
  "category": "direct_fact"
}
```

#### Key Elements

1. **Questions**: Prototypical queries users will ask
2. **Keywords**: Terms that should appear in retrieved context
3. **Reference Answers**: Perfect answers for comparison
4. **Categories**: Classification for analysis (optional but helpful)

#### Where to Get Test Data

**Best Source: Real Users**

- Actual user questions from production systems
- Real expert answers from your team
- Email inquiries that need automation
- Support tickets and help desk queries

**Alternative: Synthetic Generation**

- Use LLMs to generate test cases
- Review and curate LLM-generated questions
- Ensure diversity across question types

#### Dataset Best Practices

1. **Living Document**: Continuously add new test cases
2. **Diverse Coverage**: Include all question types
3. **Edge Cases**: Add questions that expose failures
4. **Representative**: Align with actual business use cases
5. **Size**: Start with 50-150 questions, grow over time

**⚠️ Warning**: Your system will optimize for your test set. If tests don't generalize well, neither will your system.

---

### Step 2: Evaluate Retrieval Performance

**Purpose**: Measure how well you surface relevant context

#### Core Retrieval Metrics

##### 1. MRR (Mean Reciprocal Rank) ⭐ PRIMARY METRIC

**Formula**:

```
MRR = Average(1/rank_of_first_relevant_chunk)
```

**Interpretation**:

- **1.0**: Perfect - first chunk always has relevant content
- **0.5**: First relevant chunk averages position 2
- **0.33**: First relevant chunk averages position 3

**Why It Matters**:

- Quick to calculate
- Easy to interpret
- Directly measures retrieval quality
- Fastest to iterate on

**Example Calculation**:

```python
if keyword in chunk_1: return 1.0      # Rank 1
if keyword in chunk_2: return 0.5      # Rank 2  
if keyword in chunk_3: return 0.33     # Rank 3
```

##### 2. Keyword Coverage (Recall-Style)

**Formula**:

```
Keyword Coverage = Keywords Found / Total Keywords
```

**Interpretation**:

- **100%**: All keywords found in retrieved chunks
- **66%**: Two out of three keywords found
- **0%**: No keywords found

**Why It Matters**:

- Ensures all necessary information is retrieved
- Easy to understand and explain
- Aligns with business goals

##### 3. NDCG (Normalized Discounted Cumulative Gain)

**Formula**:

```
NDCG = DCG / IDCG
where DCG = Σ (relevance / log₂(rank + 1))
```

**Interpretation**:

- Measures distribution of relevant chunks
- Rewards relevant chunks at top positions
- Less common than MRR but useful for ranking quality

##### 4. Precision @ K

**Formula**:

```
Precision = Relevant Chunks / Total Chunks Retrieved
```

**Interpretation**:

- **50%**: Half of retrieved chunks are relevant
- Measures "noise" in results
- Less critical for RAG (we don't mind some irrelevant chunks)

**When to Use**: When context pollution is a concern

---

### Step 3: Evaluate Answer Quality

**Purpose**: Measure the ultimate business objective - good answers

#### LLM as a Judge Technique

**Core Concept**: Use an LLM to evaluate answer quality by comparing generated answers to reference answers

##### Evaluation Dimensions

1. **Accuracy** (1-5 scale)
    
    - Is the information correct?
    - Are there factual errors?
2. **Completeness** (1-5 scale)
    
    - Does it include all necessary information?
    - Example: "Maxine" vs "Maxine Thompson"
3. **Relevance** (1-5 scale)
    
    - Does it avoid irrelevant information?
    - Is there unnecessary detail?

##### Implementation Pattern

```python
prompt = f"""You are an expert evaluator assessing answer quality.

Question: {question}
Generated Answer: {generated_answer}
Reference Answer: {reference_answer}

Evaluate on:
1. Accuracy (1-5): Correctness of information
2. Completeness (1-5): All necessary info included
3. Relevance (1-5): No unnecessary information

Only give 5/5 for perfect answers.
"""

# Use structured outputs for consistent format
evaluation = llm.complete(prompt, response_format=AnswerEval)
```

##### Model Selection for Judging

- **Recommended**: GPT-4o-mini or GPT-4o-nano
- **Alternative**: Any capable local model
- **Cost**: ~$0.02-0.15 per 150 evaluations
- **Rule**: Use stronger models for more critical evaluation

##### Pros and Cons

**Advantages:**

- Aligns with end-user experience
- Measures business objective directly
- Captures nuanced quality issues

**Disadvantages:**

- Harder to debug than retrieval metrics
- Less direct connection to system changes
- Slower to iterate on
- Requires LLM calls (cost/latency)

---

## Evaluation Metrics Deep Dive {#evaluation-metrics}

### Metric Comparison Matrix

|Metric|Speed|Interpretability|Business Alignment|Best For|
|---|---|---|---|---|
|MRR|⚡⚡⚡|⭐⭐⭐|⭐⭐|Rapid iteration|
|Keyword Coverage|⚡⚡⚡|⭐⭐⭐|⭐⭐|Completeness checks|
|NDCG|⚡⚡|⭐⭐|⭐⭐|Ranking quality|
|Precision|⚡⚡⚡|⭐⭐|⭐|Noise reduction|
|Answer Quality|⚡|⭐⭐⭐|⭐⭐⭐|Final validation|

### Metric Selection Strategy

**Fast Iteration Phase:**

1. Focus on MRR
2. Check keyword coverage
3. Spot-check answers manually

**Validation Phase:**

1. Run full answer evaluations
2. Compare across all metrics
3. Analyze by question category

**Production Monitoring:**

1. User feedback (thumbs up/down)
2. Periodic answer quality checks
3. MRR on new questions

---

## Implementation Guide {#implementation-guide}

### File Structure

```
week5/
├── evaluation/
│   ├── tests.jsonl          # Golden dataset
│   ├── test.py              # Test data loader
│   ├── eval.py              # Evaluation logic
│   └── evaluator.py         # Gradio UI
└── implementation/
    ├── ingest.py            # Vector store creation
    └── answer.py            # RAG retrieval & answering
```

### Golden Dataset Format (JSONL)

```jsonl
{"question": "Who won the award?", "keywords": ["Maxine", "Thompson"], "reference_answer": "Maxine Thompson won...", "category": "direct_fact"}
{"question": "How long was the project?", "keywords": ["6 months"], "reference_answer": "The project lasted 6 months", "category": "temporal"}
```

**Why JSONL?**

- Easy to append new tests
- Each line is valid JSON
- No need for commas or brackets
- Common format for batch operations

### Core Evaluation Functions

#### Evaluate Retrieval

```python
def evaluate_retrieval(test_question):
    """Calculate MRR, NDCG, and keyword coverage"""
    
    # Get retrieved chunks
    chunks = retriever.invoke(test_question.question)
    
    # Calculate MRR
    mrr_scores = []
    for keyword in test_question.keywords:
        for i, chunk in enumerate(chunks):
            if keyword.lower() in chunk.lower():
                mrr_scores.append(1 / (i + 1))
                break
    
    mrr = sum(mrr_scores) / len(test_question.keywords)
    
    # Calculate keyword coverage
    found_keywords = sum(
        1 for kw in test_question.keywords
        if any(kw.lower() in chunk.lower() for chunk in chunks)
    )
    coverage = found_keywords / len(test_question.keywords)
    
    # Calculate NDCG (simplified)
    ndcg = calculate_ndcg(chunks, test_question.keywords)
    
    return {
        "mrr": mrr,
        "ndcg": ndcg,
        "keyword_coverage": coverage
    }
```

#### Evaluate Answers

```python
def evaluate_answer(test_question):
    """Use LLM as judge to evaluate answer quality"""
    
    # Generate answer using RAG
    generated_answer = answer_question(test_question.question)
    
    # Create evaluation prompt
    prompt = f"""You are an expert evaluator.
    
    Question: {test_question.question}
    Generated Answer: {generated_answer}
    Reference Answer: {test_question.reference_answer}
    
    Evaluate the generated answer on:
    1. Accuracy (1-5)
    2. Completeness (1-5)  
    3. Relevance (1-5)
    
    Only give 5/5 for perfect answers.
    """
    
    # Use structured outputs
    evaluation = llm.complete(
        prompt,
        response_format=AnswerEval  # Pydantic model
    )
    
    return evaluation
```

### Structured Outputs Pattern

```python
from pydantic import BaseModel

class AnswerEval(BaseModel):
    feedback: str
    accuracy: int  # 1-5
    completeness: int  # 1-5
    relevance: int  # 1-5

# Forces LLM to return consistent JSON format
evaluation = llm.complete(
    prompt,
    response_format=AnswerEval
)

# Access fields with dot notation
print(evaluation.accuracy)
print(evaluation.completeness)
```

### Running Evaluations

```bash
# 1. Rebuild vector store with new settings
cd implementation
uv run ingest.py

# 2. Run evaluations
cd ..
uv run evaluator.py

# 3. View results in Gradio UI
# Click "Run Evaluation" for retrieval metrics
# Click "Run Evaluation" for answer quality
```

---

## Experimentation Playbook {#experimentation-playbook}

### Systematic Experimentation Process

1. **Establish Baseline**
    
    - Run full evaluation suite
    - Record all metrics
    - Document current configuration
2. **Change One Variable**
    
    - Modify only one parameter at a time
    - Keep everything else constant
3. **Re-evaluate**
    
    - Run same evaluation suite
    - Compare new metrics to baseline
4. **Document Results**
    
    - Track what changed
    - Note performance delta
    - Keep running notes
5. **Iterate**
    
    - Build on successful changes
    - Revert unsuccessful changes
    - Try new experiments

### Chunking Strategy Experiments

#### Experiment 1: Chunk Size

**Baseline Configuration:**

```python
chunk_size = 1000
chunk_overlap = 200
retrieval_k = 5
```

**Results**: MRR = 0.7298

**Experiment A: Smaller Chunks**

```python
chunk_size = 500
chunk_overlap = 100
retrieval_k = 10  # Compensate with more chunks
```

**Results**: MRR = 0.78 (IMPROVED ✅)

**Insight**: Smaller chunks provide more precise matching

**Experiment B: Larger Chunks**

```python
chunk_size = 1667
chunk_overlap = 333
retrieval_k = 3  # Keep same total context
```

**Results**: MRR = 0.7475 (IMPROVED ✅)

**Insight**: Larger chunks maintain more context per chunk

**⚠️ Key Principle**: When changing chunk size, adjust `retrieval_k` to maintain roughly the same total context size for fair comparison.

#### Chunk Size Trade-offs

**Too Small:**

- ❌ Missing context (e.g., name in one chunk, info in another)
- ❌ Fragmented information
- ✅ Precise matching
- ✅ Less noise

**Too Large:**

- ❌ Multiple topics per chunk
- ❌ Harder to match specific queries
- ✅ Complete context
- ✅ Natural boundaries preserved

**Sweet Spot**: Usually 400-800 characters, but test for your use case

#### Experiment 2: Chunking Strategy

**Baseline: RecursiveCharacterTextSplitter**

```python
from langchain.text_splitter import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=100
)
```

**Experiment: MarkdownHeaderTextSplitter**

```python
from langchain.text_splitter import MarkdownHeaderTextSplitter

text_splitter = MarkdownHeaderTextSplitter()
```

**Results**: MRR = 0.738 (WORSE ❌)

**Insight**: For this dataset, markdown-aware splitting created chunks that were too large and didn't align well with question granularity.

**Lesson**: Domain-specific splitters aren't always better. Test them!

### Embedding Model Experiments

#### Baseline Model

```python
from sentence_transformers import SentenceTransformer

embeddings = SentenceTransformer('all-MiniLM-L6-v2')
# Dimensions: 384
# Speed: Fast
# Quality: Good baseline
```

#### Experiment: OpenAI Embeddings

```python
from langchain.embeddings import OpenAIEmbeddings

embeddings = OpenAIEmbeddings(
    model="text-embedding-3-small"
)
# Dimensions: 1536
# Speed: API call latency
# Quality: Generally higher
# Cost: ~$0.02 per 1M tokens
```

**Testing Process:**

1. Update in `ingest.py`
2. Update in `answer.py`
3. Rebuild vector store
4. Run evaluations

### Retrieval Parameter Experiments

#### Number of Retrieved Chunks (k)

```python
# Test different k values
for k in [3, 5, 7, 10, 15]:
    retrieval_k = k
    run_evaluation()
    record_metrics()
```

**Trade-offs:**

- **Higher k**: More context, more noise, higher recall
- **Lower k**: Less context, less noise, more precise

#### Similarity Threshold

```python
# Only retrieve chunks above similarity threshold
retriever = vectorstore.as_retriever(
    search_type="similarity_score_threshold",
    search_kwargs={
        "score_threshold": 0.7,
        "k": 5
    }
)
```

### Advanced RAG Techniques to Test

1. **Query Expansion**
    
    - Rephrase user question multiple ways
    - Retrieve for each variant
    - Combine results
2. **Hypothetical Document Embeddings (HyDE)**
    
    - Generate hypothetical answer
    - Embed and search with that
    - Often better semantic matching
3. **Reranking**
    
    - Retrieve more chunks (e.g., 20)
    - Use cross-encoder to rerank
    - Keep top k (e.g., 5)
4. **Contextual Compression**
    
    - Retrieve chunks
    - Use LLM to extract only relevant parts
    - Pass compressed context to answering LLM

---

## Common Pitfalls & Solutions {#common-pitfalls}

### Pitfall 1: Optimizing for Test Set Only

**Problem**: System performs well on tests but fails on new questions

**Solutions:**

- Continuously expand test set
- Add failing cases immediately
- Include diverse question types
- Get real user questions regularly
- Test with unseen questions periodically

### Pitfall 2: Changing Multiple Variables

**Problem**: Can't determine which change caused improvement

**Solutions:**

- Change one thing at a time
- Keep detailed experiment log
- Compare against consistent baseline
- Use version control for configurations

### Pitfall 3: Ignoring Category Performance

**Problem**: Average metrics look good but specific types fail

**Solutions:**

- Always analyze by category
- Identify weak categories
- Create targeted improvements
- Weight categories by business importance

### Pitfall 4: Wrong Metric Focus

**Problem**: Optimizing for metric that doesn't align with business goals

**Solutions:**

- Start with answer quality (end goal)
- Use retrieval metrics for iteration speed
- Validate with user feedback
- Balance multiple metrics

### Pitfall 5: Insufficient Test Data

**Problem**: Results are noisy and unreliable

**Solutions:**

- Aim for 100+ test questions minimum
- Ensure diverse coverage
- Include edge cases
- Add more tests over time

### Pitfall 6: Not Maintaining Fair Comparisons

**Problem**: Comparing experiments with different total context

**Solutions:**

- Keep total context size constant
- Adjust k when changing chunk size
- Document all parameters
- Use controlled experiments

---

## Quick Reference Card

### Evaluation Workflow

```
1. Build Golden Dataset (tests.jsonl)
   ├─ Questions from real users
   ├─ Keywords for retrieval testing
   ├─ Reference answers for quality
   └─ Categories for analysis

2. Run Retrieval Evaluation
   ├─ MRR (primary metric)
   ├─ Keyword Coverage
   └─ NDCG (optional)
   
3. Run Answer Evaluation
   ├─ Accuracy (1-5)
   ├─ Completeness (1-5)
   └─ Relevance (1-5)

4. Experiment & Iterate
   ├─ Change one variable
   ├─ Re-run evaluations
   ├─ Compare metrics
   └─ Document results
```

### Metric Thresholds (Suggested)

|Metric|Red|Yellow|Green|
|---|---|---|---|
|MRR|< 0.70|0.70-0.89|≥ 0.90|
|Keyword Coverage|< 0.70|0.70-0.89|≥ 0.90|
|Accuracy|< 3.5|3.5-4.4|≥ 4.5|
|Completeness|< 3.5|3.5-4.4|≥ 4.5|

**Note**: Adjust thresholds based on your business requirements

### Experimentation Checklist

- [ ] Baseline metrics recorded
- [ ] Only one variable changed
- [ ] Vector store rebuilt (if needed)
- [ ] Evaluations re-run
- [ ] Results documented
- [ ] Fair comparison maintained
- [ ] Category breakdown analyzed
- [ ] Decision made (keep/revert)

### Common Experiments Priority Order

1. **Chunk size** (biggest impact, easiest)
2. **Number of chunks retrieved (k)**
3. **Embedding model**
4. **Chunking strategy**
5. **Query enhancement**
6. **Reranking**

---

## Best Practices Summary

### DO:

✅ Build comprehensive test sets from real users  
✅ Change one variable at a time  
✅ Document all experiments  
✅ Analyze performance by category  
✅ Focus on MRR for fast iteration  
✅ Validate with answer quality  
✅ Keep test set living and growing  
✅ Maintain fair comparisons

### DON'T:

❌ Trust intuition without testing  
❌ Change multiple variables at once  
❌ Ignore failing categories  
❌ Over-optimize for test set  
❌ Compare unfair configurations  
❌ Forget to rebuild vector store  
❌ Skip answer quality validation  
❌ Stop adding to test set

---

## Conclusion

**The Golden Rule of RAG Evaluation:**

> "RAG is experimental by nature. The only way to tame the alchemy is through rigorous, systematic evaluation. Build your golden dataset, establish your metrics, experiment methodically, and let the data guide your decisions."

Evaluation transforms RAG from an art form into a science. Without it, you're flying blind. With it, you have a North Star to guide every decision and a quantitative way to measure every improvement.

**Remember**: The fancy UI is nice, but the real value is in:

1. The carefully curated golden test set
2. Understanding which metrics matter for your business
3. The systematic experimentation process
4. The discipline to change one thing at a time

Master these, and you'll master RAG.