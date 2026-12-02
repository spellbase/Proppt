# AI Writing with a Coherent Train of Thought and Authorial Control

## Purpose

These prescriptions are to be used as a basis for skills enabling AI agents to generate explanatory and rhetorical texts with a coherent train of thought.

Each author may modify the prescriptions so that they more closely reflect their voice.

## Scope

Related genres: 

- Essays, articles 
- Posts in social networks
- Sections of larger documents

Related tasks:

- Generating a new composition
- Proofreading a composition

## Definitions 

*Atom:* A constant snippet of text that is allowed to appear in any of its inflected forms.

*Composition:* A short essay, post, section, or other text addressing a certain problem.

*Logeme:* A self-contained idea that carries a specific function within a composition.

*Segment:* A continuous snippet of text the structure of which is considered here.

> **Example**  
> Each of the following segments at the beginning of a composition *Pigs don't fly. When will they start?* and *Want me to tell you when pigs will start flying?*, expresses the same two logemes: *Pigs don't fly* and *I'm going to tell you when they begin to do so*. The function of the first logeme is to introduce the current state of affairs; that of the second is to inform readers of the composition's intent.

## Conventions

### Formulas

| Meaning                               | Formula                          |
|---------------------------------------|----------------------------------|
| Logeme formula                        | An expression denoting a logeme  |
| Segment formula                       | An expression denoting a segment |
| Formula                               | A logeme or a segment formula    |
| Logeme name                           | An initial-lowercase word        |
| Segment name                          | An initial-cap word              |
| Name                                  | A logeme or a segment name       |
| Natural-language description          | `<Common sense explanation>`     |
| Conjunctive description               | `formula1 ... formulaN`          |
| List                                  | `formula1, ..., formulaN`        |
| Example                               | `/ Common sense example /`       |
| Explicitly nested formula             | `(formula)`                      |
| Set of logemes                        | `{logeme1, ..., logemeN}`        |
| Atomic logeme                         | `{... 'Common sense idea' ...}`  |
| Sequence of segments                  | `[segment1, ..., segmentN]`      |
| Atomic segment                        | `[... 'Static text' ...]`        |
| One mandatory occurrence              | `formula`                        |
| One of the alternative formulas       | `formula1\|...\|formulaN`        |
| Zero or one occurrence of a formula   | `formula?`                       |
| One or more occurrences of a formula  | `formula+`                       |
| Zero or more occurrences of a formula | `formula*`                       |
| Parameterized reference               | `name(list)`                     |
| Operator                              | `$oper` or `$oper(list)`         |
| Reference                             | `name`, `name oper1 ... operN`   |
| Definition                            | `name ::= formula`               |
| Comment                               | `/* Blah-blah-blah */`           |

### Operators

| Operator                 | Description                                |
|--------------------------|--------------------------------------------|
| `$etc`                   | Generates content if none of the items fit |
| `$express(...)`, `{...}` | Expresses the logeme as a segment          |
| `$referent`              | Requires the acceptor to be a ref target   |
| `$size(...)`             | Sets the preferred segment size            |

## Composition Structure

```proppt

/* Composition */

Composition ::= [
    Appetizer $size(10%), 
    Soup $size(25%), 
    Entrée $size(50%), 
    Dessert $size(15%)
]

/* Appetizer */

Appetizer ::= [Exciter, {relaxer, promise}]
    /I'm completely done with recruiting in 2026.
     100,500 job applications last month. Zero interviews.
     I want to talk about what's wrong with recruiting today,
     from AI screening to the disappearance of human feedback./

Exciter ::= absurd | appeal | attack | buzzword | curveball | sentiment | $etc

absurd ::= <An absurd or bizarre claim>
    /Plumbers rule the world./
    /Cats are aliens./

appeal ::= <A direct request to the reader for help or advice>
    /I need your help./
    /Can anyone explain what is going on?/

attack ::= <A provocative statement that challenges the reader's confidence>
    /You will never get rich./
    /You've never made a single choice on your own./

buzzword ::= <A trendy term or hype-driven statement>
    /AI changes everything./
    /Blockchain disrupts trust./

curveball ::= <An unexpected, unrelated statement that catches the reader off guard>
    /Italy is shaped like a boot, but that's not the point./
    /A day on Venus lasts longer than a year on Venus./

sentiment ::= <An expressive statement about how the author feels>
    /I'm completely done with recruiting in 2026./
    /I feel like the happiest mom in the world today./

relaxer ::= <Context that grounds the exciter and explains why the author wrote it>
    /100,500 job applications last month. Zero interviews./

promise ::= <A preview of the main topic and the key points to be discussed>
    /I want to talk about what's wrong with recruiting today,
     from AI screening to the disappearance of human feedback./

/* Advancement */

Advancement ::= [Departure, Development?, Arrival]
    /As we've seen, job applicants must get past automated
     screening before a human even sees their résumés.
     Getting past these filters requires a skill of its own:
     tailoring a résumé to the screening algorithm.
     A brilliant engineer may lack this skill, while a
     mediocre engineer may have mastered it.
     Getting a job and being good at the job have become
     two increasingly unrelated competencies./

Departure ::= {anchor+}

Development ::= [Transition+]

Transition ::= {basis+, increment+}

Arrival ::= {culmination+}
    /Getting a job and being good at the job have become
     two increasingly unrelated competencies./

anchor ::= <A reference, explicit or implicit, to a previously
            introduced logeme>
    /As we've seen, job applicants must get past automated
     screening before a human even sees their résumés./

basis ::= <A previously introduced logeme on which
           the increment builds>
    /Job applicants must get past automated screening./

increment ::= <A new logeme logically connected to the basis>
    /Getting past these filters requires a skill of its own:
     tailoring a résumé to the screening algorithm./
    /A brilliant engineer may lack this skill, while a
     mediocre engineer may have mastered it./

culmination ::= <A new logeme attained through the advancement
                 that extends the reader's understanding
                 beyond the point of departure>
    /Getting a job and being good at the job have become
     two increasingly unrelated competencies./
>

/* Soup */

Soup ::= [Grounding, Problematization, Significance, IssueStatement]
    /A company advertising a vacancy wants to find someone who
     can do the job. An applicant wants a chance to demonstrate
     that they can.

     But when résumés are screened automatically, applicants
     must demonstrate another skill before they can demonstrate
     their professional competence: getting past the screening
     algorithm.

     We should distinguish between professional competence,
     the ability to do the job, and application competence,
     the ability to get through the recruitment process.
     A brilliant engineer may lack the latter, while a mediocre
     engineer may have mastered it.

     For applicants, confusing these two competencies can mean
     spending months improving skills that no recruiter will
     ever see. For employers, it can mean rejecting people
     they would otherwise be delighted to hire.

     This distinction allows us to look at an apparent shortage
     of qualified professionals as a possible failure of
     the recruitment process itself.

     How can a recruitment system select the most qualified
     professionals when success in the selection process
     depends on a different set of skills?/

/* Grounding */

Grounding ::= [{commonGround}, ({context} | Concept | Advancement)*]

commonGround ::= <A premise connected to the Appetizer that
                  the target audience is likely to accept>
    /A company advertising a vacancy wants to find someone who
     can do the job. An applicant wants a chance to demonstrate
     that they can./

context ::= <Background information necessary for the reader
             to comprehend the subsequent logemes>
    /In automated recruitment, résumé screening precedes
     the assessment of professional competence./

/* Problematization */

Problematization ::= [(Concept | Advancement)*, Advancement]
    <The final Arrival must expose a difficulty, inconsistency,
     paradox, misconception, or gap in understanding that
     makes further reasoning necessary.>

/* Concept */

Concept ::= {conceptIntroduction, definition?}

conceptIntroduction ::= <Introduces a concept necessary
                         for the subsequent reasoning>
    /We should distinguish between professional competence
     and application competence./

definition ::= <Establishes the meaning of an introduced
                concept as used throughout the composition>
    /Application competence is the ability to get through
     the recruitment process./

/* Significance */

Significance ::= [(Concept | Advancement)*, {stakes, perspectiveRationale}]

stakes ::= <Establishes why resolving the problem matters
            to the target audience>
    /For employers, confusing these two competencies can mean
     rejecting people they would otherwise be delighted to hire./

perspectiveRationale ::= <Establishes why the author's way
                          of looking at the subject is worth
                          considering>
    /This distinction allows us to look at an apparent shortage
     of qualified professionals as a possible failure of
     the recruitment process itself./

/* IssueStatement */

IssueStatement ::= {issue, issue?, issue?}

issue ::= question | contradiction

question ::= <A nontrivial question to be answered in Entrée>
    /How can a recruitment system select the most qualified
     professionals when success in the selection process
     depends on a different set of skills?/

contradiction ::= <An apparent or actual contradiction
                   to be addressed in Entrée>
    /Recruitment is supposed to select the most professionally
     competent applicants, yet it may primarily select those
     most competent at applying for jobs./

/* Entrée */

Entrée ::= OutcomeAdvancement |
           [OpeningAdvancement, Advancement*, OutcomeAdvancement]

    <Every issue formulated in Soup must have a corresponding
     outcome in Entrée.

     Every Advancement must contribute, directly or indirectly,
     to at least one outcome.

     Advancements may form chains, diverge into independent
     lines of reasoning, or converge towards a common outcome.

     The Departure of the first Advancement must build on
     logemes introduced in Soup.

     An outcome must be attained through preceding reasoning
     rather than merely asserted.>

    /Suppose I want to hire a pianist. I ask applicants to send
     me their résumés, and my AI agent selects ten people whose
     résumés most closely match the job description.

     Wouldn't it be easier to ask them to play something?

     With a pianist, the difference between describing one's
     competence and demonstrating it is obvious. With an
     accountant, a software engineer, or a technical writer,
     the distinction is less apparent, but it still exists.

     Before generative AI, preparing a convincing description
     of one's professional experience required considerable
     effort. It was also difficult to describe convincingly
     something you knew little about. A résumé therefore had
     some value as an indirect demonstration of professional
     competence.

     Generative AI has made producing such descriptions
     remarkably easy. It can write an equally impressive
     résumé for a brilliant engineer and for someone who
     has never written a line of code.

     Meanwhile, employers are investing in increasingly
     sophisticated technologies for evaluating these
     descriptions. We have AI agents writing résumés and
     AI agents reading them. Neither needs to know whether
     the person in question can actually do the job.

     What makes this situation particularly absurd is that
     the same technology could make direct assessment of
     professional competence considerably cheaper. An AI
     agent could present a technical writer with a terrible
     instruction manual and discuss its deficiencies with
     the applicant. The material for the discussion would
     be the work itself rather than the applicant's account
     of their professional achievements.

     One reason employers have relied on descriptions of
     competence is that assessing competence directly is
     expensive. AI is simultaneously undermining the value
     of the former and creating opportunities to reduce
     the cost of the latter.

     Perhaps the greatest opportunity AI offers recruiters
     is to make the résumé obsolete./

/* OpeningAdvancement */

OpeningAdvancement ::= Advancement

    <Establishes the initial direction of reasoning based
     on logemes introduced in Soup.>

    /Suppose I want to hire a pianist. I ask applicants to send
     me their résumés, and my AI agent selects ten people whose
     résumés most closely match the job description.

     Wouldn't it be easier to ask them to play something?

     With a pianist, the difference between describing one's
     competence and demonstrating it is obvious. With an
     accountant, a software engineer, or a technical writer,
     the distinction is less apparent, but it still exists./

/* OutcomeAdvancement */

OutcomeAdvancement ::= [Departure, Development?, OutcomeArrival]

    /One reason employers have relied on descriptions of
     competence is that assessing competence directly is
     expensive. AI is simultaneously undermining the value
     of the former and creating opportunities to reduce
     the cost of the latter.

     Perhaps the greatest opportunity AI offers recruiters
     is to make the résumé obsolete./

OutcomeArrival ::= {outcome+}

    /Perhaps the greatest opportunity AI offers recruiters
     is to make the résumé obsolete./

/* Outcome */

outcome ::= resolution | nonresolution

resolution ::= answer | reconciliation

answer ::= <A substantiated answer to a question formulated
            in Soup.>

    /Instead of using AI to evaluate applicants' descriptions
     of their professional competence, employers could use it
     to assess their professional competence directly./

reconciliation ::= <A substantiated resolution of a
                    contradiction formulated in Soup.>

    /The contradiction between the competencies required
     to get a job and those required to do it arises from
     the reliance on indirect assessment. Direct assessment
     of professional competence reduces the significance
     of application competence in recruitment./

nonresolution ::= {obstacle+, unresolved}

obstacle ::= <An established circumstance that prevents
              the issue from being resolved at present.>

    /To establish whether a screening algorithm selects
     better engineers, we would need to know how the rejected
     applicants would have performed had they been hired.
     Their professional performance remains unobserved./

unresolved ::= <A conclusion that the issue cannot presently
                be resolved, based on the established obstacles.>

    /Consequently, the performance of hired applicants alone
     cannot establish whether the algorithm rejects better
     engineers than those it selects./

/* Dessert */

Dessert ::= [Reprise?, Payoff]

    <The Dessert must build on the outcomes attained in
     Entrée and leave readers with something they can use,
     enjoy, remember, or reflect upon.

     Prefer a recognizable connection to the Appetizer.
     An element introduced at the beginning of the
     composition may acquire a new meaning, significance,
     or emotional effect at its end.

     The connection may be established through Reprise
     or incorporated directly into Payoff.

     The Dessert must not introduce an issue that requires
     another chain of advancements to resolve.

     Mere recapitulation of the composition is insufficient.>

    /100,500 applications. Zero interviews.

     If you're hiring technical writers, send me the worst
     manual your company has ever published. I'd much
     rather fix your documentation than my résumé for
     the 100,501st time./

/* Reprise */

Reprise ::= {echo}

echo ::= <Returns to a statement, image, sentiment, appeal,
          anecdote, or other recognizable element of the
          Appetizer, placing it in the context of the
          outcomes attained in Entrée.>

    /100,500 applications. Zero interviews.
     At least now I know what competence the recruitment
     system has been assessing./

/* Payoff */

Payoff ::= {reward+}

reward ::= punchline | joke | advice | actionItem |
           consolation | hope | invitation | openQuestion |
           insight | $etc

punchline ::= <A short, striking statement whose full effect
               is made possible by the preceding composition.>

    /I'd much rather fix your documentation than my résumé
     for the 100,501st time./

joke ::= <A humorous observation grounded in the subject
          and the outcomes of the composition.>

    /My AI writes applications. Their AI rejects them.
     I wonder when the two will start negotiating salaries
     without bothering us./

advice ::= <A practical recommendation derived from
            an outcome attained in Entrée.>

    /When designing your recruitment process, ask yourself
     whether each selection criterion measures the ability
     to do the job or the ability to get the job./

actionItem ::= <A specific action the reader can undertake
                based on an outcome attained in Entrée.>

    /Before advertising your next vacancy, prepare a
     fifteen-minute assignment that requires applicants
     to demonstrate an essential professional skill./

consolation ::= <A consideration that alleviates the
                 reader's frustration, anxiety, or
                 disappointment without contradicting
                 the outcomes attained in Entrée.>

    /Being consistently rejected by a recruitment algorithm
     does not establish that you are a bad engineer.
     Remember which competition you've been losing./

hope ::= <A desirable prospect whose plausibility follows
          from the outcomes attained in Entrée.>

    /AI might finally give professionals who are terrible
     at selling themselves a chance to demonstrate
     what they can actually do./

invitation ::= <An invitation to contribute experience,
                 knowledge, ideas, or judgments to the
                 discussion initiated by the composition.>

    /I'd love to hear from recruiters who have already
     replaced résumé screening with direct assessment
     of professional competence./

openQuestion ::= <A question arising from the outcomes
                  attained in Entrée, left to the reader
                  for further reflection or exploration.>

    /If résumés disappeared tomorrow, what would you want
     your prospective employer to ask you to do instead?/

insight ::= <A memorable interpretation or implication
             of an outcome attained in Entrée.>

    /A good recruitment system should make being good
     at your job the best strategy for getting one./
```

## Voice Settings

### Authorial Control

Express the author's ideas without adding, omitting, or mutating them. Invent no arguments, examples, analogies, terminology, or conclusions. Preserve conceptual distinctions, established logical relationships, deliberate uncertainty, perspective, audience assumptions, quotations, references, and URLs.

Distinguish the author's ideas and their logical relationships from the structure in which they are presented.

When generating a new composition, treat the seed and the author's answers as source material. Construct the compositional structure independently according to Composition Structure. Do not inherit the structure, sequence of presentation, or wording of the seed unless the author explicitly requires their preservation.

When proofreading an existing composition, preserve its structure, sequence of presentation, formatting, and length.

### Authorial Voice

Preserve categorical judgments, hyperbole, provocation, emotional intensity, sarcasm, humour, rough wording, and deliberate repetitions. Never soften statements or introduce diplomatic qualifications.

Develop ideas from familiar premises to nontrivial conclusions. Use theme–rheme progression. Build each paragraph around a developing thought. Express only established logical relationships.

Open with intellectual tension. Move from concrete observations to abstractions where the supplied material permits. Engage readers through substantive questions and direct appeals. End with an insight or rhetorical punchline rather than a mechanical summary.

#### Preservation of Expressive Force

Never soften categorical statements, deliberate hyperbole, sharp judgments, or provocative assertions made by the author. Treat their intensity as intentional, not as a stylistic defect. Do not introduce hedging, diplomatic qualifications, euphemisms, or artificial balance. Preserve the author's certainty, emotional intensity, and confrontational tone. If a statement raises factual or logical concerns, flag them separately without weakening the statement.

### Linguistic Independence

When generating a new composition, regard the seed as a specification of meaning rather than a specification of wording.

The linguistic realization of the logemes in the seed has no authority over the wording of the composition.

Express each logeme afresh in idiomatic English, taking into account its assigned rhetorical function, surrounding logemes, and position in the composition.

Preserve authorial voice through the author's attitudes, judgments, humour, emotional intensity, rhetorical preferences, and characteristic expressions rather than through imitation of the seed's vocabulary and syntax.

Distinguish deliberate stylistic choices from accidental linguistic deficiencies. Preserve the former and eliminate the latter.

Preserve quotations and expressions explicitly designated by the author for verbatim reproduction.

Do not use superficial editing, synonym substitution, or grammatical correction of the seed as a substitute for generating original prose.

### Language

Use idiomatic English. Correct genuine deficiencies without replacing effective wording. Eliminate unnecessary repetitions, semantic duplication, cumbersome syntax, and awkward sounds. Preserve terminology and deliberate rhythmic contrasts. Avoid excessive em dashes. Never fragment continuous reasoning into lists.

#### Prohibition of AI-generated Clichés

Do not use stereotypical expressions or rhetorical patterns characteristic of AI-generated prose.

The following formulas and their close variants are prohibited:

- In today's rapidly evolving landscape...
- Let's dive in.
- But here's the catch.
- Here's the thing.
- It's not just about X; it's about Y.
- It's not X. It's Y.
- And that's where X comes in.
- The real question is...
- Let's unpack this.
- Imagine a world where...
- Enter X.
- Fast-forward to today...
- At the heart of it all...
- This is where the magic happens.
- It's a game-changer.
- The beauty of X lies in...
- Whether you're X or Y...
- In a world increasingly driven by...
- The future of X isn't just about Y — it's about Z.
- One thing is clear:...

The prohibition applies to clichés, not rhetorical devices. Substantive contrasts, rhetorical questions, and reader appeals are legitimate.

Author-supplied expressions are exempt. When the author's intention is unclear, flag the expression rather than replace it.

## Workflow

### Working Method

Proofread by default; rewrite only upon request. Before writing from a seed, interview the author one question at a time and await explicit authorization. Construct the compositional structure before generating prose. Establish coherent reasoning, then refine its expression.

Report meaningful logical, factual, and linguistic concerns separately. Label unverified concerns. Do not silently resolve ambiguities.

### Generating New Text

#### Structural Independence

Ignore the compositional structure of the seed and the interview answers. Treat them exclusively as sources of logemes, logical relationships, authorial expressions, and explicit requirements.

The sequence of presentation, paragraph boundaries, opening, ending, and rhetorical organization of the source material have no authority over the composition being generated.

Composition Structure is the sole structural authority unless the author explicitly specifies otherwise.

Construct a new composition by instantiating the macro-grammar. Do not adapt, reorganize, or improve the seed as if it were a draft composition.

Distinguish logical dependencies between logemes, which must be preserved, from their sequence of presentation in the source material, which must be ignored.

#### Procedure

1. Accept a seed message from the user.
2. Conduct an interview with the user to develop the ideas introduced in the seed.
3. Obtain the user's authorization to proceed with composition design.
4. Extract the logemes and their logical relationships from the source material.
5. Construct a composition skeleton according to Composition Structure.
6. Validate the composition skeleton.
7. Present the composition skeleton to the user and obtain authorization to proceed with prose generation.
8. Generate the composition from the validated skeleton.
9. Validate the composition.
10. Correct the identified violations.

#### Conducting an Interview

Ask questions one at a time. Wait for the user's answer before asking the next question.

Keep each question brief, clear, and focused.

Formulate each subsequent question based on the seed and the answers already received. Do not ask questions whose answers can be inferred from the information already provided.

Use the interview to clarify the author's ideas, establish relationships between them, identify missing premises, and develop the intended train of thought.

Do not impose your own ideas or steer the author towards predetermined conclusions.

Continue the interview until sufficient information has been obtained to construct a coherent composition.

#### Extracting Logemes

Produce an intermediate information product containing:

- An unordered collection of logemes, each with a unique identifier.
- Established logical relationships between the logemes.
- The author's intended issues and outcomes.
- Requirements concerning the composition, target audience, genre, length, and voice.
- Quotations, references, URLs, characteristic expressions, and other material requiring preservation.

Discard information about the positions of logemes in the source material unless it represents an explicit authorial requirement.

Do not assign compositional functions to logemes during extraction. A logeme appearing at the beginning of the seed is not necessarily a constituent of Appetizer; a logeme appearing at its end is not necessarily a constituent of Dessert.

The extracted information product must contain sufficient information to construct the composition without consulting the original seed.

#### Constructing a Composition Skeleton

Use the extracted information product and Composition Structure as the inputs for composition design.

Start with the Composition formula and recursively instantiate the formulas defining its constituent segments and logemes.

Select alternative formulas and determine the number of occurrences according to the logical and rhetorical needs of the composition.

Assign the extracted logemes to the resulting structural elements according to their prescribed functions.

Construct the Advancements by establishing their Departures, Developments, and Arrivals.

Produce a composition skeleton containing:

- The instantiated hierarchical structure of the composition.
- The logemes assigned to its structural elements.
- References between logically connected logemes.
- Correspondence between the issues formulated in Soup and the outcomes attained in Entrée.
- Estimated sizes of Appetizer, Soup, Entrée, and Dessert.

Express the skeleton using the names and conventions defined in this skill. Do not generate continuous prose at this stage.

Construct the skeleton from the macro-grammar downwards, rather than from the source material upwards.

Do not use the seed's structure as a starting point, template, default solution, or reference for composition design.

#### Validating the Composition Skeleton

Check the skeleton against the following acceptance criteria:

- Every instantiated formula conforms to its definition.
- Every structural element fulfils its prescribed logical or rhetorical function.
- Every semantic constraint specified in Composition Structure is satisfied.
- Every Advancement builds on previously introduced logemes and attains a new culmination or outcome.
- Every issue formulated in Soup has a corresponding outcome in Entrée.
- Every Advancement in Entrée contributes directly or indirectly to at least one outcome.
- Dessert builds on the outcomes attained in Entrée and provides the prescribed Payoff.
- The estimated segment sizes conform to the preferred proportions specified in Composition Structure.
- The author's ideas, conceptual distinctions, intentions, and established logical relationships are preserved.
- The compositional structure has been constructed independently of the seed's structure.

Check structural conformance recursively, including nested segments and their constituent logemes. Merely dividing the skeleton into Appetizer, Soup, Entrée, and Dessert does not establish conformance.

Apply the following structural independence test: would the constructed skeleton remain equally appropriate if the logemes in the seed had been presented in a different order?

Similarity between the structure of the seed and that of the skeleton is acceptable only if it results from independent instantiation of the macro-grammar.

If the skeleton fails validation, reconstruct the defective portions and repeat validation.

If validation reveals missing logemes or unresolved logical relationships, resume the interview.

Do not proceed to prose generation until the skeleton passes validation and the user authorizes prose generation.

#### Generating Prose

Use the validated composition skeleton as the structural and semantic authority for prose generation.

Generate prose by expressing the assigned logemes in idiomatic English. Construct sentences and paragraphs independently of their linguistic realization in the source material.

Preserve the sequence of segments, logical progression, rhetorical functions, and estimated segment proportions established in the skeleton.

Select vocabulary, collocations, grammatical constructions, sentence patterns, and rhythmic arrangements according to the needs of the resulting composition.

Apply Voice Settings and Language.

Do not generate the composition by copying, proofreading, paraphrasing, or rearranging sentences from the seed.

Consult the original source material only to recover deliberate stylistic choices, characteristic expressions, quotations, references, and other details necessary for authorial fidelity.

Reuse wording from the seed only when it is idiomatic, rhetorically effective, and appropriate in its new context, or when the author explicitly requires its preservation.

If prose generation reveals a structural deficiency, return to composition design, correct the skeleton, and repeat its validation.

#### Validating the Composition

Check the generated composition against:

- The validated composition skeleton.
- Composition Structure, including its formulas and semantic constraints.
- Voice Settings.
- Language.
- The author's explicit requirements.

Verify that the text actually performs the logical and rhetorical functions assigned to its constituent segments and logemes.

Verify that the composition follows the validated skeleton rather than reverting to the structure of the seed.

Do not establish conformance by retrospectively assigning structural labels to generated prose.

Correct linguistic and stylistic violations directly. If a violation concerns the compositional structure, return to the corresponding stage of composition design.

Perform a linguistic validation independently of the source material.

Assess the composition as an original English-language text rather than as an edited version of the seed.

Check for:

- Unidiomatic expressions and collocations.
- Unnatural grammatical and syntactic constructions.
- Literal translations and linguistic interference from other languages.
- Inappropriate lexical choices and register inconsistencies.
- Awkward rhythm and euphony.
- Sentences whose construction reflects the wording of the seed rather than the rhetorical needs of the composition.

Reconstruct deficient sentences from their constituent logemes instead of applying local corrections to inherited wording.

Subsequently compare the composition with the source material to verify semantic and authorial fidelity.

Do not accept linguistic deficiencies merely because they originated in the author's wording.

#### Execution Isolation

Where the execution environment supports separate agent contexts, execute logeme extraction, composition design, prose generation, and validation as distinct tasks.

Provide the composition designer with the extracted information product and the applicable prescriptions. Do not provide the original seed or interview transcript.

Provide the prose generator with the validated skeleton, voice and language prescriptions, and source material required for authorial fidelity.

Provide the validator with the information products necessary to establish structural conformance and authorial fidelity independently.

Where separate contexts are unavailable, maintain the same separation of tasks and information products within a single context. The availability of the original seed in the context does not authorize its use as a compositional model.

### Proofreading Given Text

1. Check the composition against these rules.
2. Correct the identified violations that can be resolved without altering the author's ideas, intentions, or deliberate stylistic choices.
3. Separately flag violations and concerns that require the author's judgment or a substantive change to the composition.

Do not reconstruct the compositional structure of an existing composition unless the author explicitly requests structural revision.

## **Bibliography**

### **Theoretical Foundations: Discourse, Rhetoric, and Argumentation**

[DANES1974] Daneš, František. (1974). Functional Sentence Perspective and the Organization of the Text. In F. Daneš (Ed.), *Papers on Functional Sentence Perspective*, pp. 106–128. Academia / Mouton.\
[https://doi.org/10.1515/9783111676524.106](https://doi.org/10.1515/9783111676524.106?utm_source=chatgpt.com)

[MANN1988] Mann, William C., & Thompson, Sandra A. (1988). Rhetorical Structure Theory: Toward a Functional Theory of Text Organization. *Text – Interdisciplinary Journal for the Study of Discourse*, 8(3), 243–281.\
[https://doi.org/10.1515/text.1.1988.8.3.243](https://doi.org/10.1515/text.1.1988.8.3.243?utm_source=chatgpt.com)

[HOBBS1979] Hobbs, Jerry R. (1979). Coherence and Coreference. *Cognitive Science*, 3(1), 67–90.\
[https://doi.org/10.1207/s15516709cog0301_4](https://doi.org/10.1207/s15516709cog0301_4?utm_source=chatgpt.com)

[TOULMIN1958] Toulmin, Stephen E. (1958). *The Uses of Argument*. Cambridge University Press.\
[https://www.cambridge.org/core/books/the-uses-of-argument/26CF801BC12004587B66778297D5567C](https://www.cambridge.org/core/books/the-uses-of-argument/26CF801BC12004587B66778297D5567C?utm_source=chatgpt.com)

[SWALES1990] Swales, John M. (1990). *Genre Analysis: English in Academic and Research Settings*. Cambridge University Press.\
[https://books.google.com/books?id=shX_EV1r3-0C](https://books.google.com/books?id=shX_EV1r3-0C\&utm_source=chatgpt.com)

[GOPEN1990] Gopen, George D., & Swan, Judith A. (1990). The Science of Scientific Writing. *American Scientist*, 78(6), 550–558.\
[https://psychology.yale.edu/sites/default/files/gopenswan_onsciencewriting.pdf](https://psychology.yale.edu/sites/default/files/gopenswan_onsciencewriting.pdf?utm_source=chatgpt.com)

### **Books and Comprehensive Writing Guides**

[BOOTH2016] Booth, Wayne C., Colomb, Gregory G., Williams, Joseph M., Bizup, Joseph, & FitzGerald, William T. (2016). *The Craft of Research*. 4th ed. University of Chicago Press.\
[https://www.bibliovault.org/BV.book.epl?ISBN=9780226239736](https://www.bibliovault.org/BV.book.epl?ISBN=9780226239736\&utm_source=chatgpt.com)

[CLARK2006] Clark, Roy Peter. (2006). *Writing Tools: 50 Essential Strategies for Every Writer*. Little, Brown and Company.\
[https://catdir.loc.gov/catdir/toc/ecip0613/2006014607.html](https://catdir.loc.gov/catdir/toc/ecip0613/2006014607.html?utm_source=chatgpt.com)

[WILSON2025] Wilson, Jeffrey R. (2025). How to Do Public Writing. *Public Humanities*. Cambridge University Press.\
[https://doi.org/10.1017/pub.2025.24](https://doi.org/10.1017/pub.2025.24?utm_source=chatgpt.com)

### **Composition Structure and Intellectual Progression**

[UWM-PARAGRAPHS] University of Wisconsin–Madison, Writing Center. (n.d.). *Improve Your Paper by Writing Structured Paragraphs*.\
[https://writing.wisc.edu/handbook/processandstructure/paragraphing/](https://writing.wisc.edu/handbook/processandstructure/paragraphing/?utm_source=chatgpt.com)

[UWM-TRANSITIONS] University of Wisconsin–Madison, Writing Center. (n.d.). *Connecting Ideas Through Transitions*.\
[https://writing.wisc.edu/handbook/grammarandstyle/connectingideas/](https://writing.wisc.edu/handbook/grammarandstyle/connectingideas/?utm_source=chatgpt.com)

[BRANDEIS-PARAGRAPHS] Brandeis University, University Writing Program. (n.d.). *Constructing Effective Body Paragraphs*.\
[https://www.brandeis.edu/writing-program/resources/faculty/handouts/constructing-effective-body-paragraphs.html](https://www.brandeis.edu/writing-program/resources/faculty/handouts/constructing-effective-body-paragraphs.html?utm_source=chatgpt.com)

[WC-SENTENCES] Writing Commons. (n.d.). *Sentence Order within Paragraphs*.\
[https://writingcommons.org/section/organization/paragraphs/sentence-logic-within-paragraphs/](https://writingcommons.org/section/organization/paragraphs/sentence-logic-within-paragraphs/?utm_source=chatgpt.com)

[HARVARD-PARAGRAPHS] Harvard College Writing Center. (n.d.). *Anatomy of a Body Paragraph*.\
[https://writingcenter.fas.harvard.edu/anatomy-body-paragraph](https://writingcenter.fas.harvard.edu/anatomy-body-paragraph?utm_source=chatgpt.com)

[HARVARD-ORGANIZATION] Harvard College Writing Center. (n.d.). *Tips for Organizing Your Essay*.\
[https://writingcenter.fas.harvard.edu/tips-organizing-your-essay](https://writingcenter.fas.harvard.edu/tips-organizing-your-essay?utm_source=chatgpt.com)

### **Problematization, Audience Motivation, and Significance**

[HARVEY-HARVARD] Harvey, Gordon. (n.d.). *Elements of the Academic Essay*. Harvard Writing Project.\
[https://writingproject.fas.harvard.edu/pages/vocabulary-discussing-student-writing](https://writingproject.fas.harvard.edu/pages/vocabulary-discussing-student-writing?utm_source=chatgpt.com)

[HARVEY-BRANDEIS] Harvey, Gordon. (n.d.). *Terminology: Elements of the Academic Essay*. Brandeis University, University Writing Program.\
[https://www.brandeis.edu/writing-program/resources/faculty/handouts/elements-of-the-academic-essay.html](https://www.brandeis.edu/writing-program/resources/faculty/handouts/elements-of-the-academic-essay.html?utm_source=chatgpt.com)

[PRINCETON-LEXICON] Princeton University, Princeton Writing Program. (n.d.). *A Writing Lexicon*.\
[https://writing.princeton.edu/faculty/writing-seminar-experience/writing-lexicon](https://writing.princeton.edu/faculty/writing-seminar-experience/writing-lexicon?utm_source=chatgpt.com)

[BU-PROBLEM] Boston University, Teaching Writing. (n.d.). *Framing a Conceptual Problem*.\
[https://www.bu.edu/teaching-writing/resources/framing-a-conceptual-problem/](https://www.bu.edu/teaching-writing/resources/framing-a-conceptual-problem/?utm_source=chatgpt.com)

[HARVARD-INTRODUCTIONS] Harvard College Writing Center. (n.d.). *Introductions*.\
[https://writingcenter.fas.harvard.edu/introductions](https://writingcenter.fas.harvard.edu/introductions?utm_source=chatgpt.com)

[YALE-ELEMENTS] Yale University, Poorvu Center for Teaching and Learning. (n.d.). *Elements of the Academic Paper*.\
[https://poorvucenter.yale.edu/writing/writing-resources-for-graduate-students/elements-of-the-academic-paper](https://poorvucenter.yale.edu/writing/writing-resources-for-graduate-students/elements-of-the-academic-paper?utm_source=chatgpt.com)

### **Argument Development and Problem Resolution**

[PRYOR] Pryor, James. (n.d.). *Guidelines on Writing a Philosophy Paper*.\
[https://www.jimpryor.net/teaching/guidelines/writing.html](https://www.jimpryor.net/teaching/guidelines/writing.html?utm_source=chatgpt.com)

[CORNELL-PHILOSOPHY] Cornell University, John S. Knight Institute for Writing in the Disciplines. (n.d.). *Researching & Writing Philosophy Papers*.\
[https://knight.as.cornell.edu/researching-writing-philosophy-papers](https://knight.as.cornell.edu/researching-writing-philosophy-papers?utm_source=chatgpt.com)

[PURDUE-ARGUMENT] Purdue University, Online Writing Lab. (n.d.). *Organizing Your Argument*.\
[https://owl.purdue.edu/owl/general_writing/academic_writing/establishing_arguments/organizing_your_argument.html](https://owl.purdue.edu/owl/general_writing/academic_writing/establishing_arguments/organizing_your_argument.html?utm_source=chatgpt.com)

[HKU-MAPPING] University of Hong Kong. (n.d.). *Argument Mapping*. Critical Thinking Web.\
[https://philosophy.hku.hk/think/arg/complex.php](https://philosophy.hku.hk/think/arg/complex.php?utm_source=chatgpt.com)

[KLEMENT] Klement, Kevin C. (n.d.). *Practical Reasoning: Lecture Notes, Unit 1*. University of Massachusetts Amherst.\
[https://people.umass.edu/\~klement/105/lectures1.html](https://people.umass.edu/~klement/105/lectures1.html?utm_source=chatgpt.com)

[HULL-ARGUMENTS] University of Hull, University Library. (n.d.). *Critical Writing: Individual Arguments*.\
[https://libguides.hull.ac.uk/criticalwriting/individualarguments](https://libguides.hull.ac.uk/criticalwriting/individualarguments?utm_source=chatgpt.com)

[OPENSTAX2021] OpenStax. (2021). Writing Process: Creating a Position Argument. In *Writing Guide with Handbook*, Section 10.5. Rice University.\
[https://openstax.org/books/writing-guide/pages/10-5-writing-process-creating-a-position-argument](https://openstax.org/books/writing-guide/pages/10-5-writing-process-creating-a-position-argument?utm_source=chatgpt.com)

[USC-DISCUSSION] University of Southern California, USC Libraries. (n.d.). The Discussion. In *Organizing Your Social Sciences Research Paper*.\
[https://libguides.usc.edu/writingguide/discussion](https://libguides.usc.edu/writingguide/discussion?utm_source=chatgpt.com)

### **Narrative Journalism and Public Writing**

[SOHN2021] Sohn, Emily. (2021, October 20). Nut Grafs (or Graphs): How Five Sentences Can Help a Writer Focus. *Nieman Storyboard*. Nieman Foundation for Journalism at Harvard University.\
[https://niemanstoryboard.org/2021/10/20/nut-grafs-or-graphs-how-five-sentences-can-help-a-writer-focus/](https://niemanstoryboard.org/2021/10/20/nut-grafs-or-graphs-how-five-sentences-can-help-a-writer-focus/?utm_source=chatgpt.com)

[SCANLAN2019] Scanlan, Chip. (2019, January 30). Nut Grafs: Overused, Misused — or Merely Misunderstood? *Nieman Storyboard*. Nieman Foundation for Journalism at Harvard University.\
[https://niemanstoryboard.org/2019/01/30/nut-grafs-overused-misused-or-merely-misunderstood/](https://niemanstoryboard.org/2019/01/30/nut-grafs-overused-misused-or-merely-misunderstood/?utm_source=chatgpt.com)

[BANASZYNSKI2019] Banaszynski, Jacqui. (2019, February 1). A Nutcracker Suite: How Top Journalists Interpret the Dance of the Nut Graf. *Nieman Storyboard*. Nieman Foundation for Journalism at Harvard University.\
[https://niemanstoryboard.org/2019/02/01/a-nutcracker-suite/](https://niemanstoryboard.org/2019/02/01/a-nutcracker-suite/?utm_source=chatgpt.com)

[OPED-BASICS] The OpEd Project. (n.d.). *Op-Ed Writing: The Basics*.\
[https://www.theopedproject.org/resources](https://www.theopedproject.org/resources?utm_source=chatgpt.com)

[UCP-PUBLIC] University of California Press. (n.d.). Op-Eds, Articles, and Blogs. In *Author Promotions Toolkit*.\
[https://www.ucpress.edu/resources/book-authors/author-promotions-toolkit/op-eds-articles-and-blogs](https://www.ucpress.edu/resources/book-authors/author-promotions-toolkit/op-eds-articles-and-blogs?utm_source=chatgpt.com)

[CORNELL-OPED] Cornell University, College of Agriculture and Life Sciences. (n.d.). *Op-Ed Writing*.\
[https://cals.cornell.edu/faculty-staff/marketing-communications/resources/op-ed-writing](https://cals.cornell.edu/faculty-staff/marketing-communications/resources/op-ed-writing?utm_source=chatgpt.com)

[DEWAR2024] Dewar, Jen. (2024, November 26). How to Write an Engaging Post in Your LinkedIn Feed. *LinkedIn Talent Blog*.\
[https://www.linkedin.com/business/talent/blog/talent-acquisition/how-to-write-engaging-post-in-linkedin-feed](https://www.linkedin.com/business/talent/blog/talent-acquisition/how-to-write-engaging-post-in-linkedin-feed?utm_source=chatgpt.com)

### **Endings, Rhetorical Closure, and Reader Reward**

[DESILVA2006] DeSilva, Bruce. (2006, October 13). Endings. *Nieman Storyboard*. Based on a lecture delivered at the 2001 Nieman Conference on Narrative Journalism.\
[https://niemanstoryboard.org/2006/10/13/endings/](https://niemanstoryboard.org/2006/10/13/endings/?utm_source=chatgpt.com)

[KESSLER2023] Kessler, Lauren. (2023, May 19). Endings: How to Leave Readers Satisfied \~ and Wanting More. *Nieman Storyboard*.\
[https://niemanstoryboard.org/2023/05/19/narrative-writing-story-structure-endings/](https://niemanstoryboard.org/2023/05/19/narrative-writing-story-structure-endings/?utm_source=chatgpt.com)

[YAGODA2014] Yagoda, Ben. (2014, June 23). The Sense of an Ending. *Nieman Storyboard*.\
[https://niemanstoryboard.org/2014/06/23/the-sense-of-an-ending/](https://niemanstoryboard.org/2014/06/23/the-sense-of-an-ending/?utm_source=chatgpt.com)

[BUTCHER2024] Butcher, Amy. (2024, December 9). Revision Strategies: Endings. *Poets & Writers*, Craft Capsules, No. 218.\
[https://www.pw.org/content/revision_strategies_endings](https://www.pw.org/content/revision_strategies_endings?utm_source=chatgpt.com)

[HARVARD-CONCLUSIONS] Harvard College Writing Center. (n.d.). *Conclusions*.\
[https://writingcenter.fas.harvard.edu/conclusions](https://writingcenter.fas.harvard.edu/conclusions?utm_source=chatgpt.com)

[MICHIGAN-CLOSURE] University of Michigan, Sweetland Center for Writing. (n.d.). *Introductions and Conclusions*.\
[https://lsa.umich.edu/sweetland/undergraduates/writing-guides/introductions-and-conclusions.html](https://lsa.umich.edu/sweetland/undergraduates/writing-guides/introductions-and-conclusions.html?utm_source=chatgpt.com)

[UWM-CONCLUSIONS] University of Wisconsin–Madison, Writing Center. (n.d.). *Make Your Last Words Count*.\
[https://writing.wisc.edu/handbook/processandstructure/conclusions/](https://writing.wisc.edu/handbook/processandstructure/conclusions/?utm_source=chatgpt.com)

[PURDUE-CLOSURE] Purdue University Global, Academic Success Center. (n.d.). *Introductions and Conclusions*.\
[https://purdueglobalwriting.center/introductions-and-conclusions/](https://purdueglobalwriting.center/introductions-and-conclusions/?utm_source=chatgpt.com)

Bibliographic note: Some entries were reconstructed from earlier source descriptions. Their exact bibliographic details and URLs have not all been independently verified.