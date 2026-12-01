# E17 Sets — Tactic Mode

Tactic mode first appeared back in [Existential Quantification](./E05_Exists.md),
where `apply And.intro` and two calls to `exact` built a proof of `Suitable Iris`
one step at a time instead of handing Lean the finished proof term. The
[Sets: Library Proof Supplement](./E17_Sets_LibraryProofs.md) you just read put
term-mode and tactic-mode proofs side by side for every library citation in
`E17_Sets.lean`. This chapter pulls that comparison out on its own and makes
it systematic, before [Relations](./E18_Relations.md) leans on tactic mode
more heavily than term mode for the rest of the course.

A tactic script is a sequence of commands, each transforming a *goal* — a
context of hypotheses together with the proposition still to be proved —
into zero or more new goals. `by` enters tactic mode; the script that
follows is checked goal by goal, and when no goals remain, Lean assembles
the underlying proof term for you. That term is exactly the one you would
have written by hand: tactic mode does not change what counts as a proof,
only how you build it, and often which steps you have to spell out versus
which it will find for you.

This chapter has three parts. Section 1 pairs every term-mode operation you
already know for `∧`, `∨`, `¬`, `→`, `↔`, `∀`, and `∃` with its tactic-mode
counterpart. Section 2 does the same for the extensionality principles —
`funext`, `propext`, and `Set.ext` — that the library supplement leaned on
without naming them one at a time. Section 3 looks at tactics with no
comparably small term-mode counterpart: automated decision procedures that
search or compute a proof for you rather than packaging one rule at a time.

---

## 1. Tactic-Mode Replacements for Predicate Logic

Quick reference, connective by connective:

| Connective | Term-mode construct | Tactic-mode counterpart |
|---|---|---|
| `∧` intro | `And.intro p q`, `⟨p, q⟩` | `apply And.intro` (then `exact` twice) |
| `∧` elim | `h.left`, `h.right` | `obtain ⟨hl, hr⟩ := h`, or just `h.left`/`h.right` inside a tactic |
| `∨` intro | `Or.inl p`, `Or.inr q` | `left`, `right` |
| `∨` elim | `match h with \| Or.inl p => ... \| Or.inr q => ...` | `rcases h with p \| q` |
| `¬` intro | `fun h => ⋯` (deriving `False`) | `intro h` |
| `¬` elim | `np p` (apply the negation to a proof) | `exact np p` |
| `→` intro | `fun h => ⋯` | `intro h` |
| `→` elim | `f p` (application) | `exact f p`, or `apply f` |
| `↔` intro | `Iff.intro mp mpr` | `apply Iff.intro` (then `exact` twice), or `constructor` |
| `↔` elim | `h.mp`, `h.mpr` | `exact h.mp p`, `exact h.mpr q` |
| `∀` intro | `fun x => ⋯` | `intro x` |
| `∀` elim | `h x` (application) | `exact h x` |
| `∃` intro | `Exists.intro w pf`, `⟨w, pf⟩` | `exact ⟨w, pf⟩`, or `use w` |
| `∃` elim | `match h with \| ⟨w, hw⟩ => ⋯` | `obtain ⟨w, hw⟩ := h` |

Each example below proves one small fact using both an introduction and an
elimination rule for a single connective, first as a term, then rebuilding
*exactly the same proof term* one tactic call at a time.

---

### Conjunction (`∧`)

Elimination reads off `h.left`/`h.right`; introduction packages two proofs
with `And.intro`.

**Term mode:**

```lean
example (P Q : Prop) (h : P ∧ Q) : Q ∧ P := And.intro h.right h.left
```

**Tactic mode:**

```lean
example (P Q : Prop) (h : P ∧ Q) : Q ∧ P := by
  apply And.intro
  · exact h.right
  · exact h.left
```

`apply And.intro` leaves two goals — one for each argument `And.intro`
expects — and the two `exact`s close them in order, in exactly the shape
the term-mode call already had.

---

### Disjunction (`∨`)

Introduction picks a side with `Or.inl`/`Or.inr`; elimination case-splits
on *which* side a disjunction proof came from.

**Term mode:**

```lean
example (P Q : Prop) (h : P ∨ Q) : Q ∨ P :=
  match h with
  | Or.inl p => Or.inr p
  | Or.inr q => Or.inl q
```

**Tactic mode:**

```lean
example (P Q : Prop) (h : P ∨ Q) : Q ∨ P := by
  rcases h with p | q
  · exact Or.inr p
  · exact Or.inl q
```

`rcases h with p | q` is the tactic-mode counterpart of `match h with`:
it produces one goal per constructor of `Or`, naming the payload `p` in the
`Or.inl` case and `q` in the `Or.inr` case — the same two branches, in the
same order, as the `match`.

---

### Negation (`¬`)

Recall from [Negation and Predicates](./E04_Negation.md) that `¬P` just
*is* `P → False`. So introducing a negation is introducing a function to
`False`, and eliminating one is applying it. The example below does both at
once, proving `P → ¬¬P`.

**Term mode:**

```lean
example (P : Prop) (p : P) : ¬ ¬ P := fun np => np p
```

**Tactic mode:**

```lean
example (P : Prop) (p : P) : ¬ ¬ P := by
  intro np
  exact np p
```

`intro np` is `¬`-introduction: the goal `¬¬P` unfolds to `¬P → False`, so
introducing the hypothesis `np : ¬P` leaves the goal `False`. `exact np p`
is `¬`-elimination: applying `np` to the proof `p : P` produces that
`False` directly, with no extra step.

---

### Implication (`→`)

Introduction assumes the antecedent; elimination applies a function to an
argument. `→` is the only connective here whose rules were already familiar
from ordinary function programming before any logic was involved.

**Term mode:**

```lean
example (P Q R : Prop) (f : P → Q) (g : Q → R) : P → R := fun p => g (f p)
```

**Tactic mode:**

```lean
example (P Q R : Prop) (f : P → Q) (g : Q → R) : P → R := by
  intro p
  exact g (f p)
```

---

### Biconditional (`↔`)

`Iff` packages two implications; `.mp` and `.mpr` unpack them. The example
proves that `↔` is symmetric by swapping the two directions.

**Term mode:**

```lean
example (P Q : Prop) (h : P ↔ Q) : Q ↔ P := Iff.intro h.mpr h.mp
```

**Tactic mode:**

```lean
example (P Q : Prop) (h : P ↔ Q) : Q ↔ P := by
  apply Iff.intro
  · exact h.mpr
  · exact h.mp
```

---

### Universal quantification (`∀`)

Introduction assumes an *arbitrary* element; elimination specializes a
general proof to one particular value by applying it. This is the rule
`anyDogNotSargentIsFriendly` in [Existential Quantification](./E05_Exists.md)
relied on, now reusable for any predicate.

**Term mode:**

```lean
example (P Q : Nat → Prop) (h : ∀ n, P n → Q n) (hp : ∀ n, P n) : ∀ n, Q n :=
  fun n => h n (hp n)
```

**Tactic mode:**

```lean
example (P Q : Nat → Prop) (h : ∀ n, P n → Q n) (hp : ∀ n, P n) : ∀ n, Q n := by
  intro n
  exact h n (hp n)
```

`intro n` plays the same role here as it does for `→`: `∀ n, Q n` is
notation for the function type `(n : Nat) → Q n`, so introducing its
argument `n` is exactly `∀`-introduction.

---

### Existential quantification (`∃`)

Introduction supplies a witness and evidence about it, `⟨w, pf⟩`;
elimination takes those two pieces back apart. This is the pattern
[Existential Quantification](./E05_Exists.md) called "the idiomatic way to
eliminate an existential in term mode" — `fun ⟨w, pf⟩ => ⋯` — reconstructed
below with `match` instead, so its tactic-mode counterpart, `obtain`, is
visibly doing the same job.

**Term mode:**

```lean
example (P : Nat → Prop) (h : ∃ n, P n ∧ n > 0) : ∃ n, P n :=
  match h with
  | ⟨w, hw⟩ => ⟨w, hw.left⟩
```

**Tactic mode:**

```lean
example (P : Nat → Prop) (h : ∃ n, P n ∧ n > 0) : ∃ n, P n := by
  obtain ⟨w, hw⟩ := h
  exact ⟨w, hw.left⟩
```

> **Checkpoint — witnesses under `obtain`.** `obtain ⟨w, hw⟩ := h` destructures
> `h : ∃ n, P n ∧ n > 0` into a *specific* but arbitrary `w : Nat` and
> `hw : P w ∧ w > 0`. **Predict** what tactic closes the goal `P w` from
> `hw`, then compare it to `hw.left` above.

---

## 2. Extensionality Principles

Two things are equal exactly when every observation you can make about them
agrees. Turning that idea into a proof rule is *extensionality*, and the
course has used three instances of it without stopping to name each one in
isolation: functions are equal when they agree pointwise (`funext`),
propositions are equal when they are logically equivalent (`propext`), and
— combining the two — sets are equal when they have the same members
(`Set.ext`, behind the `ext` tactic the library supplement already used for
`Set.inter_comm`, `Set.union_comm`, and friends).

---

### Function extensionality (`funext`)

```lean
funext : (∀ x, f x = g x) → f = g
```

Two functions with the same domain and codomain are equal if they produce
equal outputs on every input — even though, as terms, `fun n => n + 0` and
`fun n => n` are built completely differently.

**Term mode:**

```lean
example : (fun n : Nat => n + 0) = (fun n : Nat => n) := funext fun n => rfl
```

**Tactic mode:**

```lean
example : (fun n : Nat => n + 0) = (fun n : Nat => n) := by
  funext n
  rfl
```

`funext` is both a term-mode function and a tactic of the same name: as a
tactic, `funext n` turns a goal `f = g` into the pointwise goal `f n = g n`
for an arbitrary fresh `n` — precisely what the term-mode `funext` expects
you to hand it as an argument.

---

### Propositional extensionality (`propext`)

```lean
propext : (P ↔ Q) → P = Q
```

`Prop` is a type whose values can themselves be equal or not, and `propext`
is what licenses turning a proof of logical equivalence into a proof of
literal equality between propositions — the step `Set.ssubset_iff_subset_ne`
needed in the library supplement to turn an `↔` into the `=` that `funext`
could act on.

**Term mode:**

```lean
example (P Q : Prop) (h : P ↔ Q) : P = Q := propext h
```

**Tactic mode:**

```lean
example (P Q : Prop) (h : P ↔ Q) : P = Q := by
  exact propext h
```

There is no dedicated tactic named `propext` beyond this: `exact` is the
general-purpose tactic for "the goal is closed by this one term," and
`propext h` already *is* a complete proof term, so wrapping it in `exact`
is all tactic mode needs to add.

---

### Set extensionality (`Set.ext`, the `ext` tactic)

```lean
Set.ext_iff : s = t ↔ ∀ x, x ∈ s ↔ x ∈ t
```

A set is a predicate (`Set α` is notation for `α → Prop`), so set equality
is function equality, and `x ∈ s ↔ x ∈ t` at each `x` is exactly the
pointwise fact `funext` needs — turned into an equality of `Prop`s by
`propext`. The `ext` tactic does both moves in one step.

**Term mode:**

```lean
example (s : Set Nat) : s ∩ s = s :=
  funext fun _ => propext ⟨fun h => h.1, fun h => ⟨h, h⟩⟩
```

**Tactic mode:**

```lean
example (s : Set Nat) : s ∩ s = s := by
  ext x
  constructor
  · intro h
    exact h.1
  · intro h
    exact ⟨h, h⟩
```

`ext x` replaces the goal `s ∩ s = s` with `x ∈ s ∩ s ↔ x ∈ s` for an
arbitrary `x` — the `funext`+`propext` step done at once — and `constructor`
splits that `↔` into the two directions `Iff.intro` needed.

---

## 3. Powerful Tactics

The tactics above each stand in for one introduction or elimination rule.
The ones below are different: each is a small automated reasoning engine —
a decision procedure or a proof search — that can close a goal no single
library lemma would, without you naming the steps at all. Most have no
term-mode proof worth writing out by hand; `decide` is the exception, and
seeing what it expands to is the best way to understand the rest.

---

### `decide`

`decide` the tactic and `decide` the proof term both sit on top of one
typeclass, `Decidable`. Recall from
[Polymorphism and Decidability](../T02_InductiveTypes/W07_PolymorphismDecidability.md):

```lean
inductive Decidable (p : Prop) where
  | isFalse : ¬p → Decidable p
  | isTrue  :  p → Decidable p
```

A `Decidable p` value *is* either a proof of `p` or a proof of `¬p`. The
function `Decidable.decide` — the same name as the tactic, a different
thing — turns one into a `Bool` by cases:

```lean
def decide (p : Prop) [inst : Decidable p] : Bool :=
  match inst with
  | isFalse _ => false
  | isTrue  _ => true
```

`[inst : Decidable p]` is an *instance-implicit* argument: before `decide
(Nat.Prime 97)` means anything, Lean has to find, by typeclass search, an
actual `Decidable (Nat.Prime 97)` value to pattern-match on — here,
`Nat.decidablePrime`, built by trial division (checking every `m < p` for
a divisor). For a concrete proposition like this one, that whole instance
is computable, so the kernel can *run* it and reduce `decide p` all the way
down to the literal value `true`; `rfl` proves that reduction happened, and
`of_decide_eq_true` lifts the resulting Boolean fact back up to a proof of
`p` itself.

**Term mode:**

```lean
example : Nat.Prime 97 := of_decide_eq_true rfl
```

**Tactic mode:**

```lean
example : Nat.Prime 97 := by decide
```

`by decide` is shorthand for exactly the term above: Lean finds the
`Decidable` instance for `Nat.Prime 97`, lets the kernel grind through trial
division by computation, and checks that the result reduces to `true` by
`rfl`. No case of the primality definition is ever named — the proof is the
*computation*, not a sequence of rule applications.

> **Checkpoint — how far `decide` reaches.** `Nat.decidablePrime`'s trial
> division checks every `m < p`, not just up to `√p` — its cost grows with
> `p` itself, not with how many digits `p` has. **Predict** whether `by
> decide` could still settle `Nat.Prime 99999999967` in reasonable time,
> then read on.

---

### `norm_num`

`norm_num` evaluates and verifies concrete numerical goals: arithmetic,
equalities, inequalities, divisibility — whatever reduces to a fact about
actual numerals, in `ℕ`, `ℤ`, `ℚ`, `ℝ`, or elsewhere. It isn't limited to
the goal as a whole, either: like `simp`, it rewrites any numeral subterm
it finds, so it's as at home discharging a side-condition deep inside a
larger proof as it is closing a standalone goal.

```lean
example : (2 : ℝ) ^ 10 = 1024 ∧ (7 : ℤ) ∣ 91 ∧ ¬ (6 : ℤ) ∣ 91 := by norm_num
```

Primality is one *specialized extension* among several `norm_num` ships
with (others handle `gcd`, modular arithmetic, and more) — specialized
because, unlike the arithmetic above, checking primality by evaluation
would mean trying every candidate divisor. Mathlib's own comment on
`Nat.decidablePrime` says so directly: "If you need to prove that a
particular number is prime, ... you should not use `by decide`, but rather
`by norm_num`, which is much faster." Instead of evaluating, `norm_num`'s
primality extension builds a small *certificate* — a witness (a generator
together with a chain of divisors of `p - 1`) whose size grows with the
number of *digits* of `p`, not with `p` itself.

```lean
example : Nat.Prime 99999989 := by norm_num
```

That is a claim `by decide` could, in principle, also prove — primality is
decidable either way — just not in any reasonable time, for the reason the
checkpoint above named. `norm_num`'s certificate stays small no matter how
large `p` gets, which is why it, not `decide`, is the tactic to reach for
on numeric goals at this scale.

---

### `ring`

`ring` proves equalities that hold in every commutative (semi)ring purely
by normalizing both sides — expanding products, collecting like terms, and
comparing the results — regardless of which numbers `x` and `y` happen to
be.

```lean
example (x y : Int) : (x + y) ^ 3 = x^3 + 3*x^2*y + 3*x*y^2 + y^3 := by ring
```

Written from scratch in term mode, this identity would need a chain of
`Int.add_mul`, `Int.mul_add`, `Int.mul_comm`, and `Int.mul_assoc`
rewrites long enough that nobody writes it that way in practice; `ring`
replaces the whole chain with the one line above.

---

### `omega`

`omega` is a decision procedure for linear arithmetic over `Nat` and `Int`
— the Omega test, a solver in the same family as the SAT/SMT solvers
mentioned back in [Classical vs. Constructive Logic](./E03_ClassicalVsConstructive.md).
Give it a system of linear equations and inequalities and it either finds a
solution or proves none exists.

```lean
example (x y : Int) (h1 : 2 * x + 3 * y = 12) (h2 : x - y = 1) : x = 3 ∧ y = 2 := by
  omega
```

`omega` does not just check the single claim `x = 3 ∧ y = 2`; it solves the
underlying system `h1`, `h2` impose and confirms that solution is the only
one, the same way you would with substitution — except automatically.

---

### `simp`

`simp` repeatedly rewrites the goal using a curated database of lemmas
tagged `@[simp]` (plus any you list explicitly) until nothing more applies.
Several of the set-algebra facts from `E17_Sets.lean` — `Set.inter_empty`,
`Set.union_univ`, and their relatives — are themselves tagged `@[simp]`,
so `simp` can chain them together without you naming any one of them.

```lean
example (s : Set Nat) : s ∩ ∅ = ∅ ∧ s ∪ Set.univ = Set.univ := by simp
```

---

### `tauto`

`tauto` decides propositional tautologies and their consequences: it case-splits
on the propositions in sight — using classical reasoning when it has to —
until every branch is settled, in the spirit of a propositional SAT solver
checking all assignments. It can prove facts that have no constructive
term-mode proof at all, such as this direction of De Morgan's law, revisited
from [Classical vs. Constructive Logic](./E03_ClassicalVsConstructive.md):

```lean
example (P Q : Prop) : ¬(P ∧ Q) ↔ (¬P ∨ ¬Q) := by tauto
```

The right-to-left direction is constructive — a proof of `¬P ∨ ¬Q` denies
one of `P`, `Q` outright, so `P ∧ Q` cannot hold. The left-to-right
direction is not: from `¬(P ∧ Q)` alone there is no way to decide, without
further information, *which* of `P` or `Q` actually fails — only classical
reasoning (excluded middle, as in `em` from `Classical`) licenses asserting
that at least one of them does.
