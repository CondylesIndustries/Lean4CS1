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

Both sides are already the same proposition by the definition of `∩`, so
there is nothing to split into directions — `rfl`/`Iff.rfl` close it outright.

---

### `Set.mem_union`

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

Same situation as `∩`: `∪`'s membership predicate is *defined* to be
`fun x => s x ∨ t x`, so the `↔` is definitional.

---

### `Set.mem_compl_iff`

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

```lean
s ⊂ t ↔ s ⊆ t ∧ s ≠ t
```

Unlike the four above, this one is *not* definitional — `⊆` alone carries
no `≠` — so both directions do real work, turning on antisymmetry of `⊆`.

**Term mode:**

```lean
Iff.intro
  (fun h => ⟨h.1, fun heq => h.2 (heq ▸ (fun _ hx => hx : s ⊆ s))⟩)
  (fun ⟨hsub, hne⟩ => ⟨hsub, fun hts => hne (funext fun _ =>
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
