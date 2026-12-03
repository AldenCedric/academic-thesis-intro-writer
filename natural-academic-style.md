# Natural Academic Style and Avoiding AI Writing Tells

Distilled from Wikipedia's community documentation (`Wikipedia:Signs of AI writing` / `WP:AISIGNS`) and linguistic analyses of machine-generated vs. human scholarly prose. Use this guide to remove the structural, lexical, and rhythmic fingerprints that cause human reviewers and detection heuristics to flag text as AI-generated.

Note on AI detectors: Automated AI detection tools are statistically fallible and often produce false positives on formal non-native English writing. The goal is not word-scrambling tricks, but writing grounded, specific, naturally varied scholarly prose that passes both human peer review and stylistic scrutiny.

## 1. Content and Rhetorical Tells to Remove

### Undue Emphasis on Significance and Legacy (Puffery)

- **The Tell:** Inflating ordinary domain facts into sweeping claims about historical importance, broader trends, or future debates ("plays a pivotal role in", "stands as a testament to", "is part of a broader movement toward", "has sparked widespread discussions about").
- **Why It Triggers Detection:** Wikipedia's `WP:AISIGNS` identifies this as "statistical regression to the mean" - smoothing concrete facts into generic statements that could apply to almost any topic.
- **The Fix:** Cut the significance claim and state the concrete mechanism, measurable impact, or cited evidence directly.

### Superficial Participial ("-ing") Analyses

- **The Tell:** Appending vague "-ing" commentary clauses to the end of factual sentences to sound analytical ("...thereby highlighting the critical importance of...", "...underscoring the need for...", "...reflecting a broader shift in...").
- **The Fix:** End the sentence on the concrete fact, or follow it with a separate sentence that makes a verifiable, specific causal claim backed by evidence.

### Vague Attributions and Weasel Wording

- **The Tell:** Attributing ideas to unnamed authorities ("experts argue", "many researchers believe", "industry leaders widely agree") or exaggerating consensus from a single citation.
- **The Fix:** Name the specific author, study, or stakeholder interview (e.g., "Blissett (2017) documented..." or "Interviews with the Accounting Head showed..."). If no source is available, insert `[VERIFY: add source]`.

### Formulaic "Challenges and Future Prospects" Codas

- **The Tell:** Ending sections with outline-like wrap-up sentences ("Despite these challenges, the proposed system holds immense promise for transforming future operations.").
- **The Fix:** Close paragraphs and sections with the exact analytical takeaway, transition to the next section, or concrete scope boundary.

## 2. Lexical and Syntactic Tells to Rewrite

### High-Density "AI Vocabulary" Clusters

Avoid stacking words statistically overrepresented in unedited LLM output:

- **Watchlist:** *delve, tapestry, testament, intricate, intricacies, interplay, underscore, pivotal, landscape, meticulously, garner, enduring, foster, leverage, seamless, robust, holistic, multifaceted, paramount, realm, beacon, catalyst, transformative*.
- **The Fix:** Use precise domain verbs and plain scholarly nouns (e.g., replace "delve into the intricate interplay" with "examine how X affects Y"; replace "leverage a robust framework" with "use [named framework]").

### Copula Avoidance ("is" / "are" Replacement)

- **The Tell:** Avoiding simple linking verbs ("is", "are", "has") in favor of inflated substitutes like *serves as, stands as, acts as, functions as, represents a, boasts*.
- **The Fix:** Use "is", "are", "uses", or "includes" whenever a plain verb states the relationship clearly.

### Negative Parallelisms (Contrastive Boilerplate)

- **The Tell:** Relying repeatedly on "Not just X, but also Y", "It is not merely X, but Y", or "Y rather than X" as a rhetorical flourish.
- **The Fix:** State what the method or finding actually does directly; reserve contrastive phrasing for genuine theoretical disputes where you explicitly cite the opposing view.

### Compulsive Rule of Three

- **The Tell:** Grouping adjectives, benefits, or concepts into neat triads across consecutive sentences ("efficiency, accuracy, and scalability"; "authenticity, consent, and dignity").
- **The Fix:** List only the exact number of items supported by your evidence (two, four, or one concrete focal point) rather than padding or trimming to hit three.

### Forced Synonym Cycling (Elegant Variation)

- **The Tell:** Rotating different labels for the exact same technical artifact across consecutive sentences ("the proposed system" -> "this digital platform" -> "the novel architecture" -> "the web-based solution") to avoid repeating a noun.
- **The Fix:** Keep technical terminology consistent throughout the paper. Human academic writers repeat exact terms for clarity.

### Punctuation and Formatting Fingerprints

- **The Tell:** Heavy em-dash chains for dramatic asides, excessive bolded bullet lists inside narrative prose sections, and uniform formatting across every paragraph.
- **The Fix:** Write continuous, cohesive academic paragraphs for Introductions and Literature Reviews; use commas, parentheses, or full periods instead of em-dash chains.

## 3. Rhythm and Authenticity (Perplexity and Burstiness)

AI detectors heavily weight **perplexity** (how predictable word choices are) and **burstiness** (how much sentence length and structure vary):

- **Vary sentence length deliberately:** Follow a dense 28-word evidence sentence with a sharp 9-word claim. Avoid strings of uniform 18-to-22-word sentences.
- **Vary sentence openings:** Do not start consecutive sentences with the same syntactic frame ("Furthermore, ...", "Moreover, ...", "Additionally, ..."). Let the subject or concrete evidence open the sentence directly.
- **Anchor in irreplaceable specifics:** Include local context, exact workflow steps, specific system constraints, named algorithms, and primary interview/dataset observations. Generic prose triggers detectors; specific, evidence-anchored prose reads as genuinely authored.
- **Maintain authorial ownership:** Ensure the user can explain and defend every claim, citation, and word choice during peer review or thesis defense.
