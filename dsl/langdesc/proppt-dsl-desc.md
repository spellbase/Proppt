# Proppt. Language Specification

## Overview

Proppt is a declarative domain-specific language (DSL) for specifying the logical, semantic, and rhetorical structure of compositions. The language is named after Vladimir Propp.

The language distinguishes between the structure of a text and the structure of the meaning expressed in the text. The language combines formal notation with natural-language prescriptions and is intended primarily for developing authoring skills for AI agents.

This specification covers the following aspects of Proppt:

- Terminology
- Lexical conventions
- Definitions
- Formula constructs
- References
- Operators
- Semantic constraints
- Examples
- Comments
- Interpretation

## Terminology

The following glossary introduces Proppt concepts in their logical order.

*Composition:* a short essay, post, section, or other text addressing a certain problem.

*Atom:* a constant snippet of text that is allowed to appear in any of its inflected forms.

*Logeme:* a self-contained idea that carries a specific function within a composition.

> **Note**
>
> A logeme does not necessarily correspond to a continuous snippet of text. A single sentence may express multiple logemes.

*Segment:* a continuous snippet of text whose structure is specified.

*Logeme formula:* an expression denoting a logeme.

*Segment formula:* an expression denoting a segment.

*Formula:* a logeme formula or a segment formula.

*Logeme name:* an identifier denoting a logeme.

*Segment name:* an identifier denoting a segment.

*Name:* a logeme name or a segment name.

*Definition:* a prescription that associates a name with a formula.

*Reference:* a formula that denotes a logeme or segment through its name.

*Operator:* a language construct that specifies an additional operation to be performed when interpreting a formula.

*Semantic constraint:* a natural-language prescription that supplements a formula with requirements concerning its meaning or function.

*Example:* a snippet of text illustrating a possible realization of a formula.

## Lexical Conventions

### Overview

Proppt uses the following lexical constructs:

- Names
- Delimiters
- Reserved symbols

### Names

The initial character of a name determines whether the name denotes a logeme or a segment. The conventions for names are given in the table below.

| Name Type    | Convention             | Examples                        |
|--------------|------------------------|---------------------------------|
| Logeme name  | Initial-lowercase word | `anchor`, `commonGround`        |
| Segment name | Initial-cap word       | `Composition`, `IssueStatement` |

### Delimiters

Delimiters enclose language constructs. The delimiters recognized by Proppt are listed below.

| Delimiters | Enclosed Construct                                  |
|------------|-----------------------------------------------------|
| `<...>`    | Natural-language description or semantic constraint |
| `'...'`    | Atom                                                |
| `/.../`    | Example                                             |
| `(...)`    | Explicitly grouped formula or argument list         |
| `{...}`    | Set of logemes                                      |
| `[...]`    | Sequence of segments                                |
| `/*...*/`  | Comment                                             |

### Reserved Symbols

Reserved symbols specify relationships between formulas, cardinalities, and other syntactic properties. The reserved symbols recognized by Proppt are listed below.

| Symbol | Meaning                  |
|--------|--------------------------|
| `::=`  | Definition               |
| `,`    | List item separator      |
| `\|`   | Alternative              |
| `?`    | Zero or one occurrence   |
| `+`    | One or more occurrences  |
| `*`    | Zero or more occurrences |
| `$`    | Operator name prefix     |

## Definitions

A definition associates a name with a formula according to the following syntax:

```
name ::= formula
```

The category of the name determines the category of the formula.

The following example defines a segment:

```proppt
Advancement ::= [Departure, Development?, Arrival]
```

The following example defines a logeme:

```proppt
issue ::= question | contradiction
```

A definition may additionally contain semantic constraints and examples.

## Formula Constructs

### Overview

Proppt provides formula constructs for specifying the constituents of a composition and relationships between the constituents.

The formula constructs are described in the table below.

| Construct                    | Syntax                             | Meaning                                      |
|------------------------------|------------------------------------|----------------------------------------------|
| Natural-language description | `<description>`                    | Prescription expressed in natural language   |
| Conjunctive description      | `formula1 ... formulaN`            | Joint applicability of formulas              |
| Alternative                  | `formula1\|...\|formulaN`          | Selection of one formula                     |
| Explicitly nested formula    | `(formula)`                        | Grouping of a formula                        |
| Set of logemes               | `{logeme1, ..., logemeN}`          | Unordered expression of logemes              |
| Atomic logeme                | `{... 'Common sense idea' ...}`    | Expression of a constant idea                |
| Sequence of segments         | `[segment1, ..., segmentN]`        | Occurrence of segments in a prescribed order |
| Atomic segment               | `[... 'Static text' ...]`          | Occurrence of constant text                  |
| Cardinality                  | `formula?`, `formula+`, `formula*` | Formula occurrence constraint                |

### Natural-Language Descriptions

A natural-language description specifies the properties or function of a logeme or segment.

The following example specifies the function of an increment:

```proppt
increment ::= <A new logeme logically connected to the basis>
```

### Conjunctive Descriptions

A conjunctive description requires the satisfaction of each constituent formula.

The syntax of a conjunctive description is as follows:

```
formula1 ... formulaN
```

A conjunctive description does not prescribe the textual order of the constituents.

### Alternatives

An alternative requires the selection of one constituent formula.

The following example specifies alternative formulas for an issue:

```proppt
issue ::= question | contradiction
```

### Explicitly Nested Formulas

An explicitly nested formula groups an expression so that a cardinality modifier or another applicable construct may operate on the expression as a whole.

The following example allows a concept or an advancement to occur zero or more times:

```proppt
(Concept | Advancement)*
```

### Sets of Logemes

A set of logemes specifies the logemes that must be expressed without prescribing their textual order or individual textual boundaries.

The following example requires a transition to express one or more bases and one or more increments:

```proppt
Transition ::= {basis+, increment+}
```

A set of logemes may occur as a constituent of a sequence of segments. In this case, the set denotes a segment expressing the constituent logemes.

The following example specifies a segment consisting of an exciter followed by a segment expressing a relaxer and a promise:

```proppt
Appetizer ::= [Exciter, {relaxer, promise}]
```

### Atomic Logemes

An atomic logeme specifies a constant idea.

The syntax of an atomic logeme is as follows:

```
{... 'Common sense idea' ...}
```

### Sequences of Segments

A sequence of segments specifies the order in which constituent segments must occur in the composition.

The following example specifies an advancement consisting of a departure, an optional development, and an arrival:

```proppt
Advancement ::= [Departure, Development?, Arrival]
```

### Atomic Segments

An atomic segment specifies constant text.

The syntax of an atomic segment is as follows:

```
[... 'Static text' ...]
```

### Cardinality

Cardinality specifies the permitted number of occurrences of a formula. The cardinalities supported by Proppt are listed below.

| Syntax | Permitted Number of Occurrences |
|---|---|
| `formula` | Exactly one |
| `formula?` | Zero or one |
| `formula+` | One or more |
| `formula*` | Zero or more |

A cardinality modifier may apply to an explicitly nested formula.

The following example specifies grounding that begins with a segment expressing common ground and may continue with segments expressing context, concepts, or advancements:

```proppt
Grounding ::= [{commonGround}, ({context} | Concept | Advancement)*]
```

## References

### Overview

Proppt supports the following forms of references:

- Simple references
- Parameterized references
- Modified references

### Simple References

A simple reference denotes a logeme or segment through its name.

The following example defines an opening advancement through a reference to an advancement:

```proppt
OpeningAdvancement ::= Advancement
```

### Parameterized References

A parameterized reference supplies arguments to the referenced formula.

The syntax of a parameterized reference is as follows:

```
name(formula1, ..., formulaN)
```

### Modified References

A modified reference associates one or more operators with a reference.

The syntax of a modified reference is as follows:

```
name oper1 ... operN
```

## Operators

### Overview

An operator name begins with a dollar sign. An operator may accept arguments.

The syntax of an operator is as follows:

```
$oper
$oper(arg1, ..., argN)
```

The predefined operators are listed in the table below.

| Operator        | Function                                       |
|-----------------|------------------------------------------------|
| `$etc`          | Generates content if none of the items fit     |
| `$express(...)` | Expresses the logeme as a segment              |
| `$referent`     | Requires the acceptor to be a reference target |
| `$size(...)`    | Sets the preferred segment size                |

### The `$etc` Operator

The `$etc` operator permits the generation of content that does not satisfy any of the explicitly specified alternative formulas.

The following example permits an exciter other than the explicitly specified types of logemes:

```proppt
Exciter ::= absurd | appeal | attack | buzzword | curveball | sentiment | $etc
```

### The `$express` Operator

The `$express` operator expresses a logeme as a segment.

A set of logemes also serves as a segment formula where a segment formula is expected.

### The `$referent` Operator

The `$referent` operator requires the acceptor to be a reference target.

### The `$size` Operator

The `$size` operator specifies the preferred size of a segment.

The following example specifies the preferred relative sizes of the constituent segments of a composition:

```proppt
Composition ::= [
    Appetizer $size(10%),
    Soup $size(25%),
    Entrée $size(50%),
    Dessert $size(15%)
]
```

The specified sizes are preferences rather than mandatory constraints.

## Semantic Constraints

A semantic constraint supplements a formula with requirements that the formula does not express formally.

A semantic constraint is enclosed in angle brackets and follows the formula to which it applies.

The following example specifies a semantic constraint applicable to the final arrival of a problematization:

```proppt
Problematization ::= [(Concept | Advancement)*, Advancement]
    <The final Arrival must expose a difficulty, inconsistency,
     paradox, misconception, or gap in understanding that
     makes further reasoning necessary.>
```

Semantic constraints may govern the properties of logemes and segments, relationships between logemes, and functions performed by segments within a composition.

Conformance to a formula does not establish conformance to its semantic constraints.

## Examples

An example illustrates a possible realization of a formula. An example is enclosed in forward slashes and follows the formula or its semantic constraints.

The following definition contains examples illustrating an absurd logeme:

```proppt
absurd ::= <An absurd or bizarre claim>
    /Plumbers rule the world./
    /Cats are aliens./
```

A definition may contain multiple examples. An example may extend across multiple lines and paragraphs.

An example does not prescribe mandatory wording or introduce an alternative formula.

Examples constitute part of a Proppt specification and must be preserved when the specification is converted into another representation.

## Comments

A comment provides supplementary information without affecting the interpretation of a formula.

The following example illustrates the syntax of a comment:

```proppt
/* Advancement */
```

## Interpretation

A Proppt specification describes a class of compositions through formulas, operators, and semantic constraints.

The interpretation of a Proppt specification involves the recursive instantiation of formulas. The interpretation requires the selection of alternatives, determination of cardinalities, resolution of references, and application of operators.

Segment formulas determine the structure of a composition. Logeme formulas determine the meaning to be expressed within that structure. Semantic constraints prescribe additional properties of the composition.

Structural conformance may be checked programmatically. Semantic conformance requires an interpreter capable of evaluating meanings, logical relationships, and rhetorical functions.