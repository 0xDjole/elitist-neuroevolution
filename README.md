# Deep Elitist Neuroevolution

A pure genetic algorithm that evolves deep neural networks to play Snake, using elitist selection and gradient mutation rates.

## What is this?

This is an **Elitist (50+50) Evolution Strategy** for training neural networks to play a 5x5 Snake game. Built from scratch on my first day learning AI!

## How it works

### Population: 100 Agents
- **Top 50 (Alphas)**: Pure reproducers - exact clones, NO mutation
- **Bottom 50 (Researchers)**: Explorers with gradient mutations
  - Clone of winner #1 → 0.1% mutation
  - Clone of winner #25 → ~12% mutation
  - Clone of winner #50 → 50% mutation (WILD exploration!)

### Neural Network (Deep!)
- **8 inputs**: food direction, danger sensors, wall distances
- **25 hidden neurons** (first layer, tanh activation)
- **20 hidden neurons** (second layer, tanh activation)
- **3 outputs**: turn left, go straight, turn right

Architecture: 8 → 25 → 20 → 3

### Evolution Process
1. All 100 agents play 10 identical games (same food spawns)
2. Fitness = average food eaten across 10 rounds
3. Top 50 survive unchanged (elitism)
4. Bottom 50 replaced by mutated clones of winners
5. Repeat for generations

### Key Features
- **Pure genetic evolution** - no backpropagation, no gradient descent
- **Gradient mutations** - worse performers get wilder mutations (quadratic growth 0.1% → 50%)
- **Elitist selection** - best genes preserved perfectly
- **Fair testing** - all agents face identical challenges each round
- **Speed optimization** - round ends when 50 agents die (only need top 50)

## The Biology

Think of it like nature:
- **ONE GOAL**: Eat food to survive and reproduce
- **Top 50**: Successful genes that proved they work
- **Bottom 50**: Research department testing mutations
  - Small mutations for almost-winners (fine-tuning)
  - HUGE mutations for worst losers (Hail Mary attempts)

## Run it

Just open `snake_clean.html` in a browser!

**Controls:**
- **START** - Begin evolution
- **PAUSE** - Pause/resume
- **STOP** - Stop evolution
- **SPEED ++** - Speed up (down to 5ms per frame)
- **SPEED --** - Slow down (up to 200ms per frame)

Watch 100 snakes evolve from random chaos into skilled food-hunters!

## Algorithm Classification

This is:
- **Neuroevolution** (evolving neural networks)
- **Evolution Strategies** specifically (50+50)-ES
- **Elitist** (top performers preserved)
- **Asexual reproduction** (cloning, no crossover)

Similar to:
- Classic ES (Rechenberg, Schwefel 1970s)
- OpenAI ES (2017)
- NEAT (but we only evolve weights, not topology)

**What's novel:** The gradient mutation rate based on rank (0.1% → 50% quadratically) isn't standard in ES literature. Most use uniform mutation or adaptive schemes like CMA-ES.

## Stats

- **Population**: 100 agents
- **Rounds per generation**: 10
- **Max moves per round**: 50 (first 100 gens), then 100
- **Grid size**: 5x5
- **Neural network params**: (8×25 + 25) + (25×20 + 20) + (20×3 + 3) = 225 + 520 + 63 = **808 weights** per brain

## Why no backpropagation?

Initially tried backprop on food rewards, but realized it could reinforce LUCK (eating due to random spawn proximity) rather than SKILL. Pure genetic selection over 10 rounds gives a better measure of true ability.

## License

MIT - Do whatever you want with it!

---

Built in one day by someone learning AI for the first time. Nature is a hell of a teacher! 🧬🐍
