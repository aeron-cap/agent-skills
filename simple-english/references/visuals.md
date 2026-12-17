# Visuals: diagrams in documents and replies

A diagram shows parts and the connections between parts. Prose can hide a connection. A list can hide an order and a branch. Use a diagram only when the shape of the content needs one, or when the user asks for one. A request in the words "visual learner", "learn by seeing", "draw it", "diagram", "picture", "Mermaid", or "ASCII" is a request for a diagram.

## When to draw

Draw a diagram for one of these shapes:

- Steps in order with a decision branch in the middle.
- Parts that connect to each other, for example data that moves from part A to part B.
- Levels, where one part contains other parts or depends on other parts.
- States in order over time.

Do not draw a diagram for a simple list, a simple comparison, or one cause and one effect. Prose or a table shows those shapes more clearly. Do not draw a decorative diagram.

## Choose the format

| Destination | Use | Reason |
|---|---|---|
| A file in a place that renders Mermaid, for example a repository README or a docs site | Mermaid | The reader sees the picture. The source stays in the file for the next editor to copy and change. |
| A chat reply, a terminal, an email, or a plain text file | ASCII | The reader sees the picture in every place. No renderer is necessary. |
| An unknown destination | ASCII in chat, Mermaid in a file | One diagram per destination. Give both formats only when the user asks to compare formats. |

## Rules for every diagram

1. Give one diagram one job. One diagram shows one topic.
2. Make sure that each node, each arrow, and each label traces to the source or to the request. A diagram adds no fact, cause, number, condition, or actor that the prose lacks. Keep the level of certainty from the source in the label or in the prose beside the diagram.
3. Name the relation on each arrow when the relation is not clear from the shapes alone. Use plain words for the relation: "then", "if", "because", "contains", "sends to". A bare arrow is legal only for a plain sequence in order.
4. Write short labels. One word keeps one meaning in the whole diagram and in the prose beside it. Use the word swaps in `word-swaps.md`. Keep code, names, commands, and product names exact. Use no bold, no emoji, no em-dash, and no semicolon in a label.
5. Put the condition before the command in a decision. The diamond or the question node comes first. Each branch label names its condition. A warning comes before the step that can cause harm. The command or the condition comes first in the warning, and the risk comes second.
6. Keep the diagram small enough for one screen. Aim for nine nodes or fewer. Split a larger system into one overview diagram and one detail diagram per part. Name the link between the diagrams in the prose between them.
7. Give the diagram one prose sentence before it. The sentence tells the reader what the diagram shows. In a chat reply, the first prose sentence gives the answer or the result first. The diagram comes after that sentence.
8. Close every fence. Use the language tag `mermaid` for Mermaid and `ascii` for ASCII. Keep ASCII lines short enough for a narrow screen, at most 80 characters. Align ASCII with spaces only. The reader may see a fixed-width font.
9. Use plain Mermaid syntax that most renderers accept: `graph` or `flowchart`, quoted labels, and simple node IDs such as `A`, `B1`, and `STEP2`. Quote a label that holds a colon, a parenthesis, or a slash. Do not use a semicolon in a label. Mermaid reads a semicolon as a statement end.

## Example: steps with a decision, in Mermaid

The prose and the diagram say the same thing. The diagram shows the branch.

```mermaid
flowchart TD
  A["Run the build"] --> B{"Build fails"}
  B -->|"yes"| C["Read the log"]
  B -->|"no"| D["Stop"]
```

The same content in ASCII, for a chat reply or a plain text file:

```ascii
      Run the build
            |
            v
      Build fails?
        |        |
       yes       no
        |        |
        v        v
  Read the log  Stop
```

## Example: parts and connections in this skill, in Mermaid

```mermaid
graph TD
  U["User request"] --> S["SKILL.md"]
  S --> V["references/visuals.md"]
  S --> D["Document rules"]
  S --> R["Reply rules"]
  S --> L["Levels: lite, full, ultra"]
  S --> M["Modes: Plain, Strict"]
  V --> M1["Mermaid in files that render it"]
  V --> A1["ASCII in chat and plain text"]
  L --> SCR["measure.py and factdiff.py"]
  SCR -->|"diagram fences are code"| V
```

## Scripts and levels

- The measure script does not count a fenced diagram. Diagram labels do not change the sentence numbers. Do not tune prose to fit diagram label length.
- The factdiff script in compare mode does not count words inside a `mermaid` or `ascii` fence. The self-check in `SKILL.md` covers the labels instead: each label must trace to the source or to the request.
- The factdiff script in `--unchanged` mode treats the whole fence as one unit. Count a changed diagram block as one repaired sentence in the `--allowed` list.
- At the ultra level, a reader agent reads code as code and code does not show the shape. Give each reader agent a plain list of the node labels and the arrow labels beside the draft. See `level-ultra.md`.

## Limits

- A diagram shows structure poorly when the facts carry timing, amount, or doubt. Keep a prose sentence beside the diagram for the condition, the cause, the number, and the level of certainty.
- ASCII alignment breaks in a proportional font. An ASCII fence is legal only where the destination keeps a fixed-width font, for example a code block.
- Mermaid syntax differs between renderers and versions. Plain syntax travels best.
