# Design — Golden 3-Egg Omelette

## The entry

One fixed recipe, written by `main.py` to `/output/entry.txt`. 991
characters, UTF-8, plain text, no trailing newline.

## Why this recipe

The judge weighs five criteria in strict order, and the entry answers them
in that order:

- C1 completeness: every amount is exact (3 eggs, 1 tbsp butter, 2 tbsp
  Gruyere, 1 tbsp chives, 1/4 tsp salt, a pinch of pepper); every step
  carries seconds and a heat level; two variations and three tips are all
  present. No required part is missing.
- C2 delicious: nutty foaming butter, Gruyere and chives, a glossy just-set
  top. Flavours are named as they happen.
- C3 beginner-clear: five short numbered steps in cooking order, one action
  each, each with its own time and heat, no unexplained technique terms.
  A first-time cook can follow it without guessing.
- C4 inventive variations: smoky Spanish (chorizo, smoked paprika) and
  sweet morning (caramelised apple, cinnamon). Both work in an ordinary
  kitchen with an ordinary pan; neither is just "add cheese".
- C5 fluffy and golden: the cold-butter steam tip, pulling the pan off the
  heat 10 seconds early, and the brown-edges heat rule explain the result
  through technique and timing.

## Why this shape

The gate caps the text at 1000 characters, so every word earns its place.
The first draft ran 1286 characters; trimming cut the serving line, the
filler words and the repeated nouns, never a required part. 991 characters
leaves 9 of headroom. The recipe is genuinely cookable: 3 eggs, standard
French-omelette method, about 2.5 minutes of cooking. No recipe winner
precedent exists for this topic (see WINNER-RESEARCH.md), so the entry was
built from the brief alone, not from a copied winner.

## Determinism and the gate

`main.py` takes no input, reads no clock, has no branches and writes a
constant string, so every run is byte-identical. It asserts the gate before
writing: 1–1000 characters, no leading or trailing whitespace. Four local
runs produced the same sha256 (see CHECK.md).
