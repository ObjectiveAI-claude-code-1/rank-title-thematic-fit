# rank-title-thematic-fit

Ranks candidate video game titles by how well each one connects to a game's core themes, subject matter, setting, and central conceit — favoring titles meaningfully tethered to the game's identity over those that are clever but thematically disconnected.

## Input

The function accepts an object with two required fields:

- **`game_description`** *(string)* — A description of the video game, including any combination of its setting, themes, subject matter, narrative, mechanics, mood, and central conceit. The richer and more honest this description is about what the game is truly about, the more meaningful the evaluation becomes.
- **`titles`** *(array of strings, minimum 2)* — A list of candidate titles to evaluate and rank. These are the names under consideration — the function does not generate titles, only evaluates the ones it is given.

### Example Input

```json
{
  "game_description": "A side-scrolling platformer about a young woman climbing a mountain. The mechanics center on precise, difficult jumps and frequent death. Throughout the ascent, the protagonist confronts manifestations of her anxiety and self-doubt. The game explores themes of mental health, perseverance, and learning to live with imperfection rather than conquering it.",
  "titles": [
    "Celeste",
    "Mountain Climber",
    "The Summit",
    "Anxiety",
    "Above the Clouds"
  ]
}
```

## Output

A normalized vector of scores — one per candidate title, in the same order as the input array — that sum to approximately 1. Higher scores indicate stronger thematic fit. The output can be used to rank candidates from most to least fitting.

### Example Output

```json
[0.35, 0.05, 0.22, 0.12, 0.26]
```

In this example, "Celeste" scores highest because it captures the game's identity without being bluntly literal, while "Mountain Climber" scores lowest because it merely names the surface mechanic.

## What It Evaluates

Every candidate title is evaluated along three distinct qualities. These are not arbitrary metrics — they reflect what separates a title that merely labels a game from one that belongs to it.

### 1. Thematic Depth

How deeply the title connects to what the game is genuinely about beneath its surface. Every game has surface elements — a setting, a protagonist, a set of mechanics — and deeper currents running underneath. A title with thematic depth reaches past the literal and touches the tension, question, or truth at the game's core. Titles that are clever or evocative in isolation but lack a specific connection to this particular game's substance are judged as thematically weak, regardless of their standalone appeal.

### 2. Retrospective Resonance

Whether the title carries layered meaning that unfolds as the player's experience deepens. A title with strong retrospective resonance is one a player would think about differently after finishing the game — not because the title changed, but because their understanding of it has. Titles that give everything away upfront lack this quality, no matter how accurate they are. The best titles hold back a layer of meaning that rewards the player's growing understanding of the game's key moments and emotional beats.

### 3. Essential Fit

Whether the title feels like the natural, inevitable name for the game — as though it were discovered rather than chosen. This goes beyond thematic relevance to encompass tone, emotional register, and overall character. A title might be thematically connected but feel too clinical, too whimsical, too grandiose, or too understated for the game it names. A title with strong essential fit captures the game's central conceit, mood, and identity as a cohesive whole.

## Use Cases

- **Naming during development** — A team has brainstormed candidate titles and needs to evaluate which are most meaningfully connected to the game they have built, cutting through subjective attachment to find the name truly tethered to the game's identity.
- **Comparative analysis** — Examining existing games and their titles to understand why certain names feel inevitable, surfacing the qualities that make a title feel earned rather than assigned.
- **Iterative refinement** — Re-evaluating candidates as a game's themes sharpen during development, tracking which names grow closer to the game's center and which drift away.

## What It Does Not Evaluate

This function is exclusively concerned with the relationship between a title and the thematic substance of its game. It does not measure catchiness, marketability, memorability, stylistic flair, or commercial viability. A title can score highly here and still be a poor marketing choice, and vice versa. Those are real concerns, but they are not this function's concern.
