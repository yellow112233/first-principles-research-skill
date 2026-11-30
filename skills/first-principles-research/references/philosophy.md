# Philosophical lenses for computing

These prompts draw on distinct branches and traditions. Use an idea as a lens: extract a concrete distinction, map it to the problem, then check what follows. The mappings are working heuristics for computing. Each tradition has a larger body of scholarship.

## What exists and what stays the same?

| Topic | Question | Consequence for design |
| --- | --- | --- |
| Ontology and categories | What entities and distinctions does the system assume exist? Which task errors does that partition create? | Change the unit of prediction, the schema, or the type hierarchy. Test cases the old categories could not express. |
| Identity through change | Under what changes do two observations refer to the same object, operation, or document? | Set an identity rule apart from observations, names, and versions. Test duplicates, renames, edits, and splits. |
| Part and whole | Which properties depend on relations among parts? Can the whole be inferred from a bag of components? | Include relational state. Build a case with the same parts and a different arrangement or global behavior. |
| Levels of explanation | Which question belongs to a component, a whole system, or a surrounding institution? | Choose a level that can express and measure the claimed effect. Keep cross-level assumptions explicit. |
| Property versus relation | Does a label belong to an entity or to a relation between that entity and its context? | Represent both sides of the relation. Change the context while preserving the entity. |

## What can be known?

| Topic | Question | Consequence for design |
| --- | --- | --- |
| Underdetermination | Can different underlying states produce the same admissible evidence? | Represent multiple candidates, acquire additional information when permitted, or abstain. Use paired indistinguishable observations. |
| Induction and generalization | Which regularity from training or a benchmark should survive a new environment? | Name the target domain and test the claimed property under a relevant shift. |
| Deduction, induction, and abduction | Is this a logical consequence, a generalization from evidence, or a proposed explanation? | Choose proof, empirical validation, or a rival-hypothesis experiment accordingly. |
| Defeasible reasoning | Which conclusions should be revised when new evidence arrives? | Keep derivations with their assumptions and update only affected conclusions. |
| Skepticism and testimony | What is the source of a claim, and when should its authority be discounted? | Carry provenance, corroborate independent evidence, and evaluate false or stale testimony. |
| Tacit knowledge | Which expert decisions are evident in examples but difficult to encode as rules? | Compare elicited rules with demonstrated decisions. Test whether rules transfer to unfamiliar cases. |
| Epistemic and aleatoric uncertainty | Is ambiguity driven by limited knowledge or by irreducible variation under the current observation process? | Compare more training with better observations or a distributional output. State whether the two can be separated from available data. |

## Causes, explanations, and meaning

| Topic | Question | Consequence for design |
| --- | --- | --- |
| Intervention and counterfactuals | What would happen if one variable changed while the appropriate context stayed fixed? | Construct controlled interventions, specify causal assumptions, and test supported contrasts. |
| Mechanistic explanation | What sequence of components or transitions would produce the outcome? | Trace intermediate quantities and test disruption at the predicted location. |
| Falsifiability and auxiliary assumptions | Which observation would count against the claim? Which supporting assumptions must hold for that test to be decisive? | Predefine a rival prediction, a positive control, and an outcome that changes the decision. |
| Parsimony | Under comparable evidence, what is the simplest mechanism that explains the distinguished cases? | Compare simpler mechanisms with the same information and budget. Measure where complexity becomes necessary. |
| Pragmatism | What practical difference follows from using one concept or representation rather than another? | Operationalize a term through the observable decisions or outcomes that change. |
| Semantics and syntax | Could two artifacts have the same structure but different meanings, or different syntax with the same semantics? | Define observational equivalence. Test meaningful behavior across surface rewrites or context changes. |
| Interpretation and context | Does an observation gain meaning from history, purpose, conventions, or the user reading it? | Represent the relevant context and test the same input under different interpretations. |

## Change, agency, and constraints

| Topic | Question | Consequence for design |
| --- | --- | --- |
| Process versus snapshot | Is an entity best understood by its current state, its history, or how it evolves? | Use events, trajectories, or transition models and test cases with identical snapshots but different histories. |
| Path dependence | Can different sequences of interventions lead to different outcomes even when the final nominal condition is the same? | Record history where relevant. Compare reordered operations or user journeys under matched conditions. |
| Potentiality and actuality | What outcomes are possible from the current state, and which are actually observed? | Model a set of reachable states or permissible plans. Test coverage and overly permissive predictions separately. |
| Ends and means | Is the method optimizing the task's real objective or a convenient proxy? | Separate success from the procedure adopted to reach it. Test a case where the proxy is maximized without task success. |
| Bounded rationality | What decision rule is reasonable under the available time, information, or attention? | Use a budget-sensitive policy and report performance across budgets. |

## Values and social systems

| Topic | Question | Consequence for design |
| --- | --- | --- |
| Normative versus descriptive claims | What do people do, and which behavior is the system intended to support? | Define explicit policy and acceptance tests independently of the observed distribution. |
| Consequences, duties, and rights | Which outcomes matter, and which procedural or rights-based conditions must be respected? | Make required limits explicit. Evaluate outcomes and constraint violations separately. |
| Distributive and procedural fairness | Who bears errors, waiting time, and costs? Who can contest a decision? | Report relevant group outcomes and test mechanisms for review or appeal. |
| Value pluralism and trade-offs | Do different stakeholders legitimately prioritize different objectives? | Expose trade-offs or constraints and test sensitivity to different preferences. |
| Contextual integrity | Who legitimately sends what information to whom under which conditions? | Specify the permitted information flow and test the same data across distinct purposes or recipients. |
| Reflexivity and incentives | Does measuring or optimizing the system alter the behavior being measured? | Introduce a simulation, replay, or staged evaluation to compare behavior before and after a rule changes. |
| Human agency and autonomy | When should a system propose, ask, defer, or act? | Make control and reversal explicit. Measure successful task completion, recoverability, and the burden placed on users. |

## Further ways to generate a question

| Reading | Transfer question | Example check |
| --- | --- | --- |
| Mohist reasoning about similarities and differences | Two cases share a feature. Which relation licenses carrying a conclusion from one case to the other? | Build a pair with the same surface feature and a different relevant relation, such as two inputs with the same size but different dependency structure. |
| Nyāya analysis of inference | What reason connects an observed sign to a conclusion, and where might that connection fail? | Require an explicit premise linking signal and conclusion. Construct a disconfirming case before turning the signal into a decision rule. |
| Dependent origination as a prompt about conditions | Which conditions matter to the behavior under study? How would changing one condition change the outcome? | Construct an explicit dependency model and test whether the outcome persists when one condition is varied. This is a design analogy with its own assumptions. |

See [source notes](sources.md) for selected readings. Add further perspectives when they predict a different design or test.
