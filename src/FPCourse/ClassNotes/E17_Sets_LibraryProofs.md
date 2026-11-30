# E17 Sets — Library Proof Supplement

From "Intersection is `∧`" onward, `E17_Sets.lean` cites a Mathlib lemma
after each "from scratch" proof, under the comment `-- Lean's library has
the same fact ready-made:`. This supplement collects those citations, in
the order they appear, and for each gives the proposition it proves and a
from-scratch proof of that same proposition twice — first as a term, then
as a tactic script. Every proof below type-checks against the project's
pinned Mathlib (`v4.33.0`).

---

### `Set.mem_inter_iff`

`s ∩ t`'s membership predicate is *defined* to be `fun x => s x ∧ t x`, so
this `↔` already holds before any reasoning starts — proving it is just
unfolding `∩`.

```lean
x ∈ s ∩ t ↔ x ∈ s ∧ x ∈ t
```

**Term mode:**

```lean
Iff.rfl
```

**Tactic mode:**

```lean
rfl
```

---

### `Set.mem_union`

`s ∪ t`'s membership predicate is *defined* to be `fun x => s x ∨ t x`, so
— same as `∩` — there's nothing to split into directions; unfolding `∪`
settles it outright.

```lean
x ∈ s ∪ t ↔ x ∈ s ∨ x ∈ t
```

**Term mode:**

```lean
Iff.rfl
```

**Tactic mode:**

```lean
rfl
```

---

### `Set.mem_compl_iff`

`sᶜ`'s membership predicate is *defined* to be `fun x => ¬ s x` — the
complement swaps membership for its negation by definition, not by any
argument.

```lean
x ∈ sᶜ ↔ ¬ x ∈ s
```

**Term mode:**

```lean
Iff.rfl
```

**Tactic mode:**

```lean
rfl
```

---

### `Set.mem_sdiff`

`s \ t`'s membership predicate is *defined* to be `fun x => s x ∧ ¬ t x` —
belonging to the difference just *is* belonging to `s` while failing to
belong to `t`.

```lean
x ∈ s \ t ↔ x ∈ s ∧ ¬ x ∈ t
```

**Term mode:**

```lean
Iff.rfl
```

**Tactic mode:**

```lean
rfl
```

---

### `Set.ssubset_iff_subset_ne`

Unlike the four set-builder operations above, `⊂` is *not* definitional —
`⊆` alone carries no `≠` — so both directions of this `↔` do real work,
turning on antisymmetry of `⊆`: `s ⊆ t` together with `t ⊆ s` forces
`s = t`.

```lean
s ⊂ t ↔ s ⊆ t ∧ s ≠ t
```

**Term mode:**

```lean
Iff.intro
  -- h : s ⊂ t unfolds to h.1 : s ⊆ t and h.2 : ¬ (t ⊆ s). To get s ≠ t,
  -- assume heq : s = t and derive False from h.2.
  (fun h => ⟨h.1, fun heq =>
    -- `heq ▸ e`, for `heq : a = b`, rewrites occurrences of `a` to `b` in
    -- the *type* of `e`, choosing which occurrences by unifying against
    -- the type the call site expects. Here `e := (fun _ hx => hx : s ⊆ s)`
    -- and `h.2` expects a proof of `t ⊆ s`, so `heq ▸ e` rewrites only the
    -- left `s` of `s ⊆ s` to `t`, producing exactly `t ⊆ s`.
    h.2 (heq ▸ (fun _ hx => hx : s ⊆ s))⟩)
  (fun ⟨hsub, hne⟩ => ⟨hsub, fun hts => hne (
    -- funext : (∀ x, f x = g x) → f = g. Sets are functions to Prop, so
    -- this is the only way to produce the equality `s = t` the outer `hne`
    -- needs, from an argument that holds pointwise, at each `x`.
    funext fun _ =>
      -- propext : (P ↔ Q) → P = Q. At this `x`, `hsub`/`hts` give both
      -- directions of `x ∈ s ↔ x ∈ t`; propext turns that `↔` into the
      -- `Prop` equality `funext` needs at this one point.
      propext (Iff.intro (fun hx => hsub hx) (fun hx => hts hx)))⟩)
```

**Tactic mode:**

```lean
constructor
· intro h
  refine ⟨h.1, fun heq => h.2 ?_⟩
  rw [heq]
· intro ⟨hsub, hne⟩
  refine ⟨hsub, fun hts => hne ?_⟩
  apply Set.Subset.antisymm hsub hts
```

---

### `Set.ext_iff`

Set equality is literal function equality (`s = t` as functions
`α → Prop`), which is almost never how you *establish* an equality in
practice. This lemma gives the usable, pointwise reformulation: two sets
are equal iff they agree, element by element, on membership.

```lean
s = t ↔ ∀ x, x ∈ s ↔ x ∈ t
```

**Term mode:**

```lean
Iff.intro (fun h _x => h ▸ Iff.rfl) (fun h => funext fun x => propext (h x))
```

**Tactic mode:**

```lean
constructor
· intro h x
  rw [h]
· intro h
  ext x
  exact h x
```

---

### `Set.mem_prod`

`s ×ˢ t`'s membership predicate acts on a *pair* `p : α × β`, defined
componentwise: `p` belongs iff its first component belongs to `s` and its
second belongs to `t`. Still just unfolding a definition.

```lean
p ∈ s ×ˢ t ↔ p.1 ∈ s ∧ p.2 ∈ t
```

**Term mode:**

```lean
Iff.rfl
```

**Tactic mode:**

```lean
rfl
```

---

### `Set.mem_powerset_iff`

`𝒫 s`'s elements are themselves sets: `x : Set α` belongs to the powerset
of `s` iff `x ⊆ s`, by definition — the powerset operation doesn't add
anything beyond restating `⊆` as a membership predicate on sets.

```lean
x ∈ 𝒫 s ↔ x ⊆ s
```

**Term mode:**

```lean
Iff.rfl
```

**Tactic mode:**

```lean
rfl
```

---

### `Set.inter_comm`

`∩` commutes because `∧` does: swapping `s` and `t` inside the membership
predicate is just swapping the two sides of an `∧`, pointwise, at every
`x`.

```lean
s ∩ t = t ∩ s
```

**Term mode:**

```lean
funext fun _ => propext ⟨fun h => ⟨h.2, h.1⟩, fun h => ⟨h.2, h.1⟩⟩
```

**Tactic mode:**

```lean
ext x
constructor
· intro h
  exact ⟨h.2, h.1⟩
· intro h
  exact ⟨h.2, h.1⟩
```

`ext x` is the tactic counterpart of `funext` + `propext` together: it
reduces a set equality to an `↔` of memberships at an arbitrary `x`.

---

### `Set.union_comm`

`∪` commutes because `∨` does: swapping `s` and `t` swaps the two
disjuncts of `s x ∨ t x`, pointwise, at every `x`.

```lean
s ∪ t = t ∪ s
```

**Term mode:**

```lean
funext fun _ => propext (Iff.intro
  (fun h => match h with | Or.inl a => Or.inr a | Or.inr b => Or.inl b)
  (fun h => match h with | Or.inl a => Or.inr a | Or.inr b => Or.inl b))
```

**Tactic mode:**

```lean
ext x
constructor
· intro h
  rcases h with a | b
  · exact Or.inr a
  · exact Or.inl b
· intro h
  rcases h with a | b
  · exact Or.inr a
  · exact Or.inl b
```

---

### `Set.inter_union_distrib_left`

This is the `∧`-over-`∨` distributive law, lifted pointwise to sets:
`r x ∧ (s x ∨ t x) ↔ (r x ∧ s x) ∨ (r x ∧ t x)`, read off a membership
predicate at a time.

```lean
r ∩ (s ∪ t) = (r ∩ s) ∪ (r ∩ t)
```

**Term mode:**

```lean
funext fun _ => propext
  (Iff.intro
    (fun ⟨hr, hst⟩ => match hst with
      | Or.inl hs => Or.inl ⟨hr, hs⟩
      | Or.inr ht => Or.inr ⟨hr, ht⟩)
    (fun h => match h with
      | Or.inl ⟨hr, hs⟩ => ⟨hr, Or.inl hs⟩
      | Or.inr ⟨hr, ht⟩ => ⟨hr, Or.inr ht⟩))
```

**Tactic mode:**

```lean
ext x
constructor
· intro ⟨hr, hst⟩
  rcases hst with hs | ht
  · exact Or.inl ⟨hr, hs⟩
  · exact Or.inr ⟨hr, ht⟩
· intro h
  rcases h with ⟨hr, hs⟩ | ⟨hr, ht⟩
  · exact ⟨hr, Or.inl hs⟩
  · exact ⟨hr, Or.inr ht⟩
```

---

### `Set.compl_union`

This is De Morgan's law, `¬(P ∨ Q) ↔ ¬P ∧ ¬Q`, lifted pointwise to sets:
being outside a union means being outside both sets at once.

```lean
(s ∪ t)ᶜ = sᶜ ∩ tᶜ
```

**Term mode:**

```lean
funext fun _ => propext
  (Iff.intro
    (fun h => ⟨fun hs => h (Or.inl hs), fun ht => h (Or.inr ht)⟩)
    (fun h hst => match hst with
      | Or.inl hs => h.1 hs
      | Or.inr ht => h.2 ht))
```

**Tactic mode:**

```lean
ext x
constructor
· intro h
  exact ⟨fun hs => h (Or.inl hs), fun ht => h (Or.inr ht)⟩
· intro h hst
  rcases hst with hs | ht
  · exact h.1 hs
  · exact h.2 ht
```

---

### `Set.Subset.trans`

`⊆` is transitive because `→` composes: unfold both subset hypotheses to
`∀ x, x ∈ s → x ∈ t` and `∀ x, x ∈ t → x ∈ u`, then chain the two
implications at each `x`.

```lean
s ⊆ t → t ⊆ u → s ⊆ u
```

**Term mode:**

```lean
fun h1 h2 _x hx => h2 (h1 hx)
```

**Tactic mode:**

```lean
intro h1 h2 x hx
exact h2 (h1 hx)
```
