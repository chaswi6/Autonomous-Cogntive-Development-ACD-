# Self-Modifying Function Graph (SMFG)
## 1. Core Idea
The system is a single hypergraph of **terms**. Every node is a term. The only operation is **application**: applying one node to another produces a result node. There is no separate memory, no predictor, no reward signal, no loss function, no backpropagation.
Learning occurs through two structural events, both local and graph-internal:
1. **Invariant formation (compression)** When the same application `F(A)` consistently produces the same result `R` across many repetitions, the system creates a new node `I` that encapsulates this stable relation. `I` is an **INVARIANT** node: a reified regularity. This is how the system learns that objects fall, that doors open, that a certain sound follows a certain action.
2. **Conflict reification (divergence)** When the same application `F(A)` produces two different irreducible results `R1` and `R2`, the system creates a new node `C` that holds both sides. `C` is a **CONFLICT** node: a reified contradiction. This is how the system creates new primitives, analogous to how mathematics creates `i` from the contradiction of `sqrt(-1)`.
Both events create new nodes. The first compresses a stable path into a single unit. The second objectifies a fork into a new primitive. No global objective. No external supervisor. No blank robot.
---

## 2. Data Structures
### Node
```
Node {
    id: unique symbol
    kind: PRIMITIVE | COMPOSITE | CONFLICT | INVARIANT | EFFECTOR | SENSORY
    code: optional built-in function        # for PRIMITIVE
    args: optional list[NodeId]             # for COMPOSITE, CONFLICT, INVARIANT
    cache: dict[NodeId, NodeId]             # application cache
    version: int                            # increments when definition changes
    excitation: float                       # short-term activation
    salience: float                         # long-term importance
    deps: set[NodeId]                       # nodes this node depends on
    effector_signal: optional               # for EFFECTOR nodes
    use_count: dict[NodeId, int]            # count of (this_node, arg) applications for invariant detection
}
```
### Edge / Application
An application is a directed relation:
```
(function_node, argument_node) -> result_node
```
This is stored inside the function node's `cache` dictionary. There are no separate labelled edges like `is-a` or `has`. An edge is always an application.
---

## 3. Seed Primitives
The system starts with a small set of primitive functions. These are implemented in code, not learned.
Minimal bootstrap set:
```
id(x)        -> x
pair(x, y)   -> new CONFLICT node with args [x, y]
left(p)      -> if p is pair, return first arg
right(p)     -> if p is pair, return second arg
not(x)       -> toggle truth value or construct negation
equal(x, y)  -> returns true/false or triggers conflict
S(x, y, z)   -> x(z)(y(z))          # SKI combinator
K(x, y)      -> x                   # SKI combinator
I(x)         -> x                   # SKI combinator
```
Optionally add:
- `before(x, y)` – temporal order primitive (if time is represented)
- `self` – returns the current node or current context
The seed is **non-blank**, but it contains no high-level concepts. All concepts are generated later by invariant formation or conflict reification.
---

## 4. Application and Evaluation
When node `F` is applied to node `A`:
1. Check `F.cache[A]`.
   - If present and not stale, return cached result.
2. Otherwise evaluate:
   - If `F` is PRIMITIVE: call `F.code(A)`.
   - If `F` is COMPOSITE:
     - Substitute `A` for the bound variable in the body expression.
     - Reduce the body to normal form under the current rewrite rules.
   - If `F` is CONFLICT:
     - If `A` is `left`, return first side.
     - If `A` is `right`, return second side.
     - Otherwise return a new application node representing `F(A)`.
   - If `F` is INVARIANT:
     - Invariants are not reducible; they are stable terms. Application to an argument may trigger a lookup in the invariant's internal structure (e.g., if it represents `F(A) -> R`, then applying the invariant to something might extract `F`, `A`, or `R` via `left`, `right`, etc.).
3. Store result in `F.cache[A]`.
4. Increment `F.use_count[A]`.
5. Update dependency links.
Reduction to normal form is done with a deterministic small-step strategy. If reduction does not terminate within a fixed step limit, the result is left partially reduced. A partial result is not considered irreducible and cannot participate in a conflict unless it later closes.
---

## 5. Learning: Invariant Formation
A stable regularity is detected when the same application `(F, A)` has produced the same result `R` repeatedly. **Trigger:**
```
use_count[F][A] >= THRESHOLD_INVARIANT
and F.cache[A] == R
and R is irreducible
and no INVARIANT node already exists for (F, A, R)
```
**Action:**
```
I = newNode(kind=INVARIANT, args=[F, A, R])
I.excitation = moderate
I.salience = moderate
add I to graph
connect I to F, A, R
F.cache[A] = I   # future applications return the invariant node
```
**Meaning:** The invariant is a compressed representation of the stable path `F(A) -> R`. It is a new term in the graph. It can be used as an argument, an operator, or a target for further applications. It has no semantic label; its meaning is structural.
Example:
- Repeatedly observing an object fall: `falls(object) -> downward-motion`.
- After threshold, create `object-falling = INVARIANT(args=[falls, object, downward-motion])`.
- Now `object-falling` is a single node that encapsulates the regularity.
This is not prediction error. There is no comparison to a target. It is graph compression.
---

## 6. Learning: Conflict Reification
A conflict occurs when:
```
F.cache[A] already contains R1
evaluation of F(A) yields R2
R1 != R2
R1 and R2 are both irreducible (normal forms)
```
Then:
```
N = newNode(kind=CONFLICT, args=[R1, R2])
N.excitation = high
N.salience = high
add N to graph
connect N to F, A, R1, R2
F.cache[A] = N   # future calls return the conflict node
```
The two results are not merged, averaged, or ranked. The conflict itself becomes a new object. After `N` is created, it is available for future application. This is the only way new primitives enter the system.
Example:
If the system has a node for `sqrt` and a node for `real`, and `sqrt(-1)` reduces to one normal form under real arithmetic but another under algebraic rules, a conflict is created. That conflict node is the seed of `i`.
---

## 7. Excitation Dynamics and Active Set
There is no central controller choosing the next thought. Each node has an excitation value. The **active set** contains nodes whose excitation is above a threshold.
Excitation changes through:
### External input
Sensory events activate or create nodes. Their excitation increases.
### Application results
When `F(A)` returns `R`, `R` receives excitation.
### Invariant formation
The new invariant node receives moderate excitation. Its components `F`, `A`, `R` also receive a small boost.
### Conflict creation
The new conflict node receives strong excitation. Its two sides `R1` and `R2` also receive excitation.
### Propagation
Active nodes send excitation along application edges. If `F` is often applied to `A`, then activating `F` tends to activate `A`, and vice versa.
### Decay
Excitation decays exponentially over time.
### Inhibition
Active nodes weakly inhibit other nodes. This limits the active set size and creates competition. The active set is typically small, on the order of tens to hundreds of nodes.
---

## 8. Operation Selection
At each cycle, the system selects one application to perform.
```
A = sample_operator(active_set)
B = sample_argument(A)
```
Sampling is biased by excitation:
```
P(node) ∝ exp(excitation / T)
```
where `T` is a temperature parameter controlling randomness.
Argument `B` is chosen from:
- nodes in the active set
- nodes that have appeared as cached arguments of `A`
This means the next thought is not deterministic. Several possible applications are latent; one is actualized. The others remain as residual excitation and may occur later.
---

## 9. Action and Perception
### Sensory input
External input arrives as a graph fragment. Matching nodes become active. If no matching node exists, new nodes are created and connected to the current active context. Input is not a training label. It does not carry a target value. It only perturbs the ongoing function graph. Temporal sequences of sensory input can be encoded using primitive functions like `before` and `after`. The system can then form invariants over these sequences (e.g., `before(object, fall)`).
### Motor output
Some nodes are marked `EFFECTOR`. When an effector node's excitation exceeds an action threshold, its associated signal is emitted. The system does not select the action that maximizes reward. It does not select the action that minimizes prediction error. It projects the currently dominant node. This is closer to expression than optimization.
---

## 10. Memory and Caching
All nodes and application cache entries persist. Memory is the entire graph.
### Salience
Salience is long-term importance.
It increases when a node:
- participates in a conflict
- participates in an invariant formation
- is frequently applied
- is newly created
It decays slowly.
### Dependency tracking and invalidation
Each cached result is tagged with the version numbers of the nodes it depends on. When a node changes, dependent cache entries are marked stale. They are not recomputed immediately. They are recomputed only when that cached result is next requested. At that moment, the new evaluation may produce a conflict, which is reified locally. This avoids global recomputation. A root-level change does not trigger a full traversal. It only invalidates the small set of nodes that depend on it. When a stale dependency is later used, a local conflict may emerge. This is why conceptual change can be slow and uneven.
---

## 11. Update Cycle Pseudocode
```
while running:
    # 1. Perception
    if sensory_input_available:
        activate_matching_nodes(sensory_input)
        insert_new_nodes_if_needed(sensory_input)
    # 2. Action
    for node in active_set:
        if node.kind == EFFECTOR and node.excitation > action_threshold:
            emit(node.effector_signal)
            node.excitation *= 0.5
    # 3. Select one application
    A = sample_operator(active_set)
    B = sample_argument(A)
    # 4. Evaluate
    C = apply(A, B)
    A.use_count[B] += 1
    # 5. Learning checks
    #    a. Invariant formation
    if A.use_count[B] >= THRESHOLD_INVARIANT and C is irreducible and not exists_invariant(A, B, C):
        I = create_invariant_node(A, B, C)
        activate(I)
        A.cache[B] = I
        increase_salience(A, B, C, I)
    #    b. Conflict detection
    if A.cache contains B with old_result and old_result != C and normal(old_result) and normal(C):
        if not exists_conflict(old_result, C) and can_create_node():
            N = create_conflict_node(old_result, C)
            activate(N)
            A.cache[B] = N
            increase_salience(A, B, old_result, C, N)
    # 6. Propagation and competition
    propagate_excitation()
    decay_excitation()
    inhibit_overload()
```
No gradient. No loss. No reward. No global update.
---

## 12. Bootstrap and Initial Activity
The system cannot be blank. It starts with the seed primitives and one initial self-referential expression that does not close.
For example:
```
F = apply(self, self)
```
or a primitive that when applied to itself returns both itself and its negation. This creates the first conflict immediately. The first reified conflict is the first generated concept. From then on, the graph grows by detecting new critical pairs among its own nodes. Additionally, if sensory input is available from the start, the system will begin to form invariants from repeated sensorimotor patterns. No external input is required for continued cognition. The system can run offline indefinitely.
---

## 13. Complexity
- Active set size: small, controlled by inhibition.
- Application: O(1) if cached, O(reduction cost) if not.
- Invariant detection: O(1) via use_count lookup.
- Conflict detection: O(1) per application.
- Node creation: O(1) plus local edge updates.
- Invalidation: local to dependents only, no global traversal.
- Graph growth: unbounded, but most nodes remain dormant.
This is computationally feasible for an individual agent.
---

## 14. Why This Is Not Current AI
| Current AI                 | SMFG                                     |
| --- | --- |
| Fits a function to data    | Builds a self-modifying graph of terms   |
| Minimizes loss or reward   | Detects and reifies critical pairs       |
| Needs labels or targets    | No external objective                    |
| Backpropagation updates all| Local invalidation on dependency use     |
| Separate modules           | Single graph, single operation           |
| Prediction error           | Internal conflict                        |
| Fixed architecture         | New primitives created from conflicts and invariants |
The leap from experience to axiom is not a search over existing primitives. It is the creation of a new primitive when the old ones fail to close, or when a stable pattern becomes a single unit. That is what SMFG attempts to implement.
---

## 15. Challenges and Open Problems
This architecture is a proposal, not a proof of concept. Several deep challenges remain before it can be realized as a working cognitive system.
### 15.1 Grounding in continuous sensorimotor flow
The graph operates on discrete terms. Real perception is continuous, noisy, high-dimensional. How does a stream of pixels, joint angles, or audio become discrete terms like `object`, `falling`, or `before` without a pre-given segmenter or feature extractor? This is the classic symbol grounding problem. Current proposals either assume a preprocessor or leave it unspecified. A true SMFG agent must **grow its own perceptual primitives** from raw interaction. That interface is not yet defined.
### 15.2 Filtering meaningful conflicts
Not every pair of distinct normal forms deserves to become a new primitive. If every fork is reified, the graph explodes with trivial contradictions.
The system needs a structural criterion for **conflict salience**, not based on reward or loss. Possible heuristics:
- conflicts involving high-salience nodes  
- conflicts that block further application  
- conflicts that recur across contexts  
- conflicts that connect to motor or sensory invariants  
But these are open research questions.
### 15.3 Temporal depth and consolidation
The current design uses a static cache and local updates. Real cognition replays, reconsolidates, abstracts across episodes, and forgets. Without offline processes analogous to sleep or dreaming, the graph may accumulate surface regularities but fail to form deep causal structure. We need **global consolidation mechanisms** that operate outside the immediate active set while preserving the single-graph principle.
### 15.4 Scaling and efficiency
Complexity estimates are optimistic. As the graph grows, cache invalidation, excitation propagation, and inhibition become non-trivial. The system must remain responsive in real time.
Possible directions:
- hierarchical consolidation  
- selective forgetting  
- lazy evaluation  
- parallel application over independent subgraphs  
But these require careful engineering.
### 15.5 Evaluation and falsifiability
How do we know if it works? There is no loss curve, no benchmark, no desired output. We need new criteria:
- Does it form stable invariants that correspond to environmental regularities?  
- Does it create conflicts that lead to genuinely new primitives?  
- Does it exhibit spontaneous exploration or play?  
- Does it develop categories without external labels?  
- Does it reason offline in the absence of input?  
This demands a new experimental methodology, not just another ML benchmark.
### 15.6 The bootstrap problem
The seed primitives are chosen by hand. We do not know if they are sufficient to generate rich cognition. The system may get stuck in trivial self-reference or degenerate conflicts. Empirical testing is required to determine the minimal viable seed.
### 15.7 Social and cultural emergence
Human cognition develops in a social world. Language, theory of mind, and culture emerge through interaction. A single isolated SMFG agent may never spontaneously develop these. AGI likely requires a community of such systems, with mechanisms for imitation, teaching, and shared invariants. That is an additional layer beyond the core architecture.
---

## 16. Novelty of the Approach
The SMFG is not an incremental improvement over existing AI. It represents a paradigm shift in several ways.
### 16.1 Nodes are both functions and operands
In almost all current AI, the units are either:
- symbolic terms manipulated by fixed rules (logic, term rewriting)  
- numeric activations adjusted by gradients (neural networks)
Here, every node is simultaneously:
- a function that can be applied  
- an argument to other functions  
- a result that can become part of new structures  
- a memory that persists and changes salience  
This collapses the distinction between data and code, between representation and process.
### 16.2 Learning is structural, not parametric
Current AI learns by adjusting parameters (weights) to minimize an objective. SMFG learns by creating new nodes:
- **invariants** when a stable pattern repeats  
- **conflicts** when a stable pattern breaks  
No gradient, no loss, no reward, no backpropagation. The system does not "fit" a function; it **grows** its own space of possible operations.
### 16.3 No global objective or supervisor
The system has no desired output, no target, no reward signal. Its dynamics are driven by:
- local excitation and inhibition  
- structural salience  
- the intrinsic tendency of a function graph to detect its own forks  
This is closer to autopoiesis than to optimization.
### 16.4 Conflict as a source of new primitives
Most AI treats conflict as error to be minimized. SMFG treats conflict as the **source of novelty**. A critical pair is not a failure; it is the moment when the old space of concepts proves insufficient. Reifying the conflict creates a new primitive, expanding what the system can think. This formalizes the leap from experience to axiom that Einstein described.
### 16.5 Unified architecture without modules
There are no separate modules for perception, memory, action, language, or reasoning. All are patterns of application, excitation, and node creation in one graph. This avoids the binding problems and hidden assumptions that plague modular systems.
### 16.6 Explicit grounding in distinction and self-reference
The architecture is deeply rooted in:
- Spencer-Brown's *Laws of Form* (distinction and re-entry)  
- Piaget's reflective abstraction (coordination of actions into schemes, conflict leading to new operations)  
- Peirce's abduction (surprise leads to new hypothesis)  
- Varela's autopoiesis (self-production)  
Unlike most AI, which borrows only metaphors from these thinkers, SMFG attempts to **implement** their mechanisms computationally.
### 16.7 Process-based, not state-based
Current AI assumes a fixed input-output mapping. SMFG is a continuous process that runs even without external input. It can think offline because the graph's own dynamics generate critical pairs. This is closer to the generative nature of human thought, which continues in the absence of sensory stimulation.
### 16.8 Parsimony
Despite its conceptual ambition, the system is remarkably simple:
- one data structure (graph of terms)  
- one operation (application)  
- two learning events (invariant formation, conflict reification)  
- local dynamics (excitation, inhibition)  
That is the entire core. The complexity arises from growth, not from design.
---

## 17. Comparison to Related Work
### 17.1 Term rewriting and Knuth-Bendix completion
SMFG uses critical pairs and normal forms, similar to Knuth-Bendix completion. However, Knuth-Bendix seeks to make a rewrite system confluent by adding rules that resolve critical pairs. SMFG does not resolve the pair; it **reifies** the pair as a new term. It also adds invariant formation from repetition, which is absent in standard rewriting.
### 17.2 Graph rewriting and hypergraph models
Graph rewriting transforms graphs according to rules. SMFG is a graph where the nodes themselves are functions and the edges are applications. Learning is not a set of rules but the spontaneous creation of nodes from internal dynamics. It is closer to a self-modifying graph than to a graph grammar.
### 17.3 NARS (Non-Axiomatic Reasoning System)
NARS also uses a term logic with experience-grounded truth values and an intrinsic drive (to adapt). It lacks the single-graph, application-only operation and the clear distinction between invariant and conflict. NARS is more about non-monotonic reasoning, while SMFG is about concept formation.
### 17.4 OpenCog and Hypergraph-based AGI
OpenCog uses a hypergraph with multiple cognitive processes and a reward signal (via pleasure/pain). It is modular and goal-driven. SMFG is monolithic and has no explicit reward. The core operation (application) and learning events are simpler.
### 17.5 Neural networks with external memory
Differentiable neural computers (DNCs) or memory-augmented networks use external memory and attention, but they still rely on gradients and losses. Their memory is not self-modifying in the same way; they do not create new primitives from conflicts.
### 17.6 Hypergraph neural networks
Recent work on hypergraph neural networks uses hypergraphs for representation learning but still trains with backpropagation. The nodes are not functions; they are feature vectors. SMFG is fundamentally different.
---

## 18. Why This Matters
If SMFG can be implemented and shown to grow even simple conceptual structures, it would demonstrate that:
- intelligence can arise from structural self-modification without explicit objectives  
- the leap from experience to axiom can be mechanized as conflict reification  
- the distinction between data and process is not fundamental  
This would not only be a new AI architecture but a new computational theory of cognition. It would shift the field from fitting functions to growing minds.
