==================
Reasoning backward
==================

Here's the twist that makes proofs click. You *read* an inference rule
top-to-bottom — premises, then conclusion. But you *prove* with it
**bottom-to-top**. You start from the goal you want and work backward toward
things you already have.

The mechanic
============

During a proof you're always staring at a **current goal**. To make progress:

1. **Find a rule whose conclusion matches your goal.** The rule's conclusion is
   a template; it matches if your goal has that shape.
2. **Apply it.** The goal is *replaced* by the rule's premises — because the
   rule promises that establishing the premises establishes the conclusion, and
   the conclusion is your goal.

How many goals you're left with is decided entirely by the **number of
premises**:

- **one premise** → the goal is replaced by that single new subgoal; you
  continue in the same line with ``then``.
- **more than one premise** → you get **one subgoal per premise**; you split
  into branches with ``cases``, one ``case`` each.
- **zero premises** → there's nothing left to establish, so the goal
  **closes** on the spot. A rule with no premises is an **axiom**, so *applying
  an axiom (or any premise-free fact) finishes a goal outright.*

That's the whole engine. A proof is just this step, repeated, until every branch
has closed.

Your first proof
================

Let's prove a conjunction. Suppose we're *handed* a proof of ``A`` and a proof of
``B``; we'll assemble ``A ∧ B``. In Algae you take assumptions as **lemma
parameters**: writing ``x := A`` in the parameter list means "``x`` is a proof of
``A``," and you discharge a goal that matches it by citing ``by x``.

We'll spell the ``and_intro`` rule out right in the buffer, rather than
``import``-ing it from ``core``, so the rule you're applying and the proof that
applies it sit side by side:

.. code-block:: alg

   rule and_intro(P Q : Prop)
     ⊢ P;
     ⊢ Q
     ────────────────────────
     ⊢ P ∧ Q
   end;

   lemma both(A B : Prop, x := A, y := B)
     ⊢ A ∧ B;
   proof
     by and_intro(A, B) cases
       case x := A, y := B ⊢ A; by x; qed;
       case x := A, y := B ⊢ B; by y; qed;
     qed;
   qed;

Press **Check ▶**. Now let's read it as backward reasoning:

- The goal is ``⊢ A ∧ B``. We look for a rule whose conclusion is a conjunction —
  that's ``and_intro``, whose conclusion is ``⊢ P ∧ Q``. Matching against our
  goal sets ``P = A`` and ``Q = B``, which is why we call ``by and_intro(A, B)``.
- ``and_intro`` has **two** premises (``⊢ P`` and ``⊢ Q``), so applying it leaves
  **two** subgoals: ``⊢ A`` and ``⊢ B``. Two goals means we branch — ``cases`` —
  with one ``case`` per subgoal.
- Each ``case`` restates the assumptions it inherits — ``x := A, y := B`` — before
  its ``⊢``. A branch states its context in full; Algae does no implicit
  weakening, so an assumption you leave out is one you discarded, and the checker
  rejects the branch.
- The first case's goal ``⊢ A`` is discharged ``by x`` — our assumption ``x := A``
  is exactly a proof of ``A``, a premise-free fact, so it **closes** the goal. Its
  little block ends with ``qed``. Likewise ``⊢ B`` closes ``by y``.
- With both branches closed, the outer ``cases`` is done, and the proof closes
  with ``qed``.

The vocabulary
==============

Four keywords carry every proof:

- **``by <rule>(args)``** applies a rule (or axiom, or an assumption). The
  arguments fill the rule's parameters; the *goal itself is never passed* — it's
  matched against the rule's conclusion.
- **``then <context> ⊢ <goal>;``** continues after a step that left **one**
  subgoal. You restate that subgoal — context and all — and keep going in the same
  block, no nesting. Drop the context only when there is nothing to carry.
- **``cases … case … case …``** branches after a step that left **several**
  subgoals: one ``case`` per branch, each restating its context and each its own
  little ``proof … qed``.
- **``qed``** closes a finished block; **``wip``** (work-in-progress) closes a
  block you haven't finished — the proof still checks, but as *in progress*.

.. admonition:: then vs. cases, precisely
   :class: note

   ``then`` may only follow a step that leaves **one** goal; ``cases`` a step
   that leaves **two or more**; and a premise-free step (an axiom or assumption)
   leaves **zero**, so it takes neither — it just ends with ``;``. Match the
   continuation to the number of premises and the proof writes itself.

.. admonition:: Your turn
   :class: tip

   ``and_left`` has a *single* premise (the conjunction), so it continues with
   ``then``. Given a proof ``h`` of ``A ∧ B``, pull out the left half. The buffer
   already applies ``and_left(A, B)`` — but with a trailing ``?``, which
   *inspects* the step instead of committing to it. Press **Check ▶** and the
   kernel reports the subgoal that ``and_left`` leaves; take it from there.

   .. code-block:: alg

      rule and_left(P Q : Prop)
        ⊢ P ∧ Q
        ────────────────────────
        ⊢ P
      end;

      lemma left_half(A B : Prop, h := A ∧ B)
        ⊢ A;
      proof
        by and_left(A, B)?;
      wip;

   .. hint::

      ``and_left(A, B)`` matches the goal ``⊢ A`` (the rule's conclusion is
      ``⊢ P`` with ``P = A``), and its one premise ``⊢ A ∧ B`` is what the ``?``
      report shows you. Drop the ``?``, continue ``then h := A ∧ B ⊢ A ∧ B;`` —
      carrying ``h`` forward — close it ``by h;``, and turn the block's ``wip``
      into ``qed``.
