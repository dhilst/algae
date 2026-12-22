===================
The logical toolkit
===================

Open |core.alg| and scroll past the equality rules — the middle of the file is a
little library of natural deduction: one pair of rules for each connective, one to
**build** it and one (or more) to **use** it. Learn to spot that pattern and the
whole module falls into place.

We'll state each fact about *abstract* propositions ``A``, ``B``, ``C : Prop`` — so
the logic stays in focus, with no equations to distract us. When a proof needs to
*start* from some assumption, we take it as a **lemma parameter**: writing
``x := A`` in a lemma's parameter list means "``x`` is a proof of ``A``," and you
discharge a goal that matches it with ``by x``. Keep that reading in mind — half the
tour is just plugging assumptions into holes.

Conjunction: ``∧``
==================

To *build* a conjunction you need both halves. ``and_intro`` takes a proof of ``A``
and a proof of ``B`` and hands back ``A ∧ B`` — two premises, so we branch with
``cases`` and close each with the matching assumption:

.. code-block:: alg

   import core(and_intro);

   lemma both(A B : Prop, x := A, y := B)
     ⊢ A ∧ B;
   proof
     by and_intro(A, B) cases
       case x := A, y := B ⊢ A; by x; qed;
       case x := A, y := B ⊢ B; by y; qed;
     qed;
   qed;

Each ``case`` restates the hypotheses it inherits — ``x := A, y := B`` — before its
``⊢``. Algae does no implicit weakening: a branch that silently dropped an
assumption would be rejected with ``assumption `x` was discarded``. Restating them
is also what makes a branch readable on its own: everything it may cite is written
right there.

To *use* a conjunction, take it apart. ``and_left`` turns ``A ∧ B`` back into ``A``
(and ``and_right`` into ``B``). One premise — the conjunction — so we continue with
``then``, and discharge it with the ``both`` we were handed:

.. code-block:: alg

   import core(and_left);

   lemma just_left(A B : Prop, both := A ∧ B)
     ⊢ A;
   proof
     by and_left(A, B) then both := A ∧ B ⊢ A ∧ B; by both;
   qed;

Notice the rhythm: ``by and_left(A, B)`` says "I'm going to get ``A`` out of the
conjunction ``A ∧ B``," and the ``then`` goal is the whole conjunction you now owe a
proof of — which ``both`` supplies. A ``then`` carries its context the same way a
``case`` does, which is why ``both := A ∧ B`` is repeated before the ``⊢``.

.. admonition:: Your turn
   :class: tip

   Conjunction doesn't care about order. Given a proof of ``A ∧ B``, prove ``B ∧ A``.

   .. code-block:: alg

      import core(and_intro, and_left, and_right);

      lemma and_comm(A B : Prop, both := A ∧ B)
        ⊢ B ∧ A;
      proof
        by wip(?goal);
      wip;

   .. hint::

      ``and_intro(B, A)`` splits the goal into ``⊢ B`` and ``⊢ A`` — two goals, so
      ``cases``. Get the ``B`` half with ``and_right(A, B)`` and the ``A`` half with
      ``and_left(A, B)``, each ``then``-ing on ``A ∧ B`` and closing ``by both``.
      Remember to restate ``both := A ∧ B`` in every ``case`` and ``then`` context —
      that's the hypothesis each branch closes with.

Disjunction: ``∨``
==================

Building a disjunction only needs *one* side. ``or_intro_left`` proves ``A ∨ B``
from ``A`` (and ``or_intro_right`` from ``B``) — a single premise, so ``then``:

.. code-block:: alg

   import core(or_intro_left);

   lemma pick_left(A B : Prop, x := A)
     ⊢ A ∨ B;
   proof
     by or_intro_left(A, B) then x := A ⊢ A; by x;
   qed;

*Using* a disjunction is the interesting one, because you don't know which side
holds. ``or_elim`` makes you prove your goal **both ways** — once assuming ``A``,
once assuming ``B``. Three premises (the disjunction plus the two branches), so
three ``case`` s. Here's disjunction's own commutativity:

.. code-block:: alg

   import core(or_elim, or_intro_left, or_intro_right);

   lemma or_comm(A B : Prop, d := A ∨ B)
     ⊢ B ∨ A;
   proof
     by or_elim(A, B, B ∨ A) cases
       case d := A ∨ B ⊢ A ∨ B;
         by d;
       qed;
       case d := A ∨ B, hp := A ⊢ B ∨ A;
         by or_intro_right(B, A) then d := A ∨ B, hp := A ⊢ A;
         by hp;
       qed;
       case d := A ∨ B, hq := B ⊢ B ∨ A;
         by or_intro_left(B, A) then d := A ∨ B, hq := B ⊢ B;
         by hq;
       qed;
     qed;
   qed;

Two new things here. First, where do ``hp`` and ``hq`` come from? **A rule that lets
you assume something names the assumption after its own premise.** In |core.alg|,
``or_elim`` 's branches are written ``hp := P ⊢ R`` and ``hq := Q ⊢ R``, so inside the
left branch your new hypothesis is called ``hp`` and in the right branch it's ``hq``.
You discharge it exactly like a lemma parameter — ``by hp``. Note how each context
lists *both* the inherited ``d`` and the branch's own new hypothesis: a branch's
context is the whole context, not just what the rule added. Second, the branches
*build* the flipped disjunction with the intro rules we just met.

.. admonition:: Your turn
   :class: tip

   Build the *right*-hand disjunct this time.

   .. code-block:: alg

      import core(or_intro_right);

      lemma pick_right(A B : Prop, y := B)
        ⊢ A ∨ B;
      proof
        by wip(?goal);
      wip;

   .. hint::

      ``or_intro_right(A, B)`` proves ``A ∨ B`` from ``⊢ B`` — the *right* side. One
      premise means ``then y := B ⊢ B;`` (carry ``y`` along), and you already hold a
      proof of ``B``: ``by y``.

Implication: ``⇒``
==================

To *build* an implication ``A ⇒ B`` you assume ``A`` and prove ``B``.
``implication_intro`` introduces the antecedent as a hypothesis — named ``hp``, after
its premise ``hp := P ⊢ Q`` — and asks you to reach ``B``. The smallest example is
the identity ``A ⇒ A``, where the assumption *is* the goal:

.. code-block:: alg

   import core(implication_intro);

   lemma id(A : Prop)
     ⊢ A ⇒ A;
   proof
     by implication_intro(A, A) then hp := A ⊢ A; by hp;
   qed;

To *use* an implication, feed it its antecedent. ``implication_elim`` is plain modus
ponens: from ``A ⇒ B`` and ``A``, conclude ``B``. Two premises, ``cases``, both
discharged from assumptions we were handed:

.. code-block:: alg

   import core(implication_elim);

   lemma mp(A B : Prop, f := A ⇒ B, x := A)
     ⊢ B;
   proof
     by implication_elim(A, B) cases
       case f := A ⇒ B, x := A ⊢ A ⇒ B; by f; qed;
       case f := A ⇒ B, x := A ⊢ A; by x; qed;
     qed;
   qed;

Negation and falsehood
======================

Negation is really implication in disguise: ``¬A`` means "``A`` leads to
absurdity." So proving ``¬A`` from a proof that ``A ⇒ False`` is almost a
tautology — ``negation_intro`` assumes ``A`` (as ``hp``), and we run the implication
to reach ``False``:

.. code-block:: alg

   import core(negation_intro, implication_elim);

   lemma neg_from_imp(A : Prop, f := A ⇒ False)
     ⊢ ¬A;
   proof
     by negation_intro(A) then f := A ⇒ False, hp := A ⊢ False;
     by implication_elim(A, False) cases
       case f := A ⇒ False, hp := A ⊢ A ⇒ False; by f; qed;
       case f := A ⇒ False, hp := A ⊢ A; by hp; qed;
     qed;
   qed;

And once you *have* ``False``, you have everything — ``false_elim`` proves any
proposition at all (the principle of explosion):

.. code-block:: alg

   import core(false_elim);

   lemma explosion(A : Prop, bad := False)
     ⊢ A;
   proof
     by false_elim(A) then bad := False ⊢ False; by bad;
   qed;

The rule that *produces* ``False`` is ``negation_elim``: from ``A`` and ``¬A`` — a
contradiction — it derives ``False`` (two premises, ``cases``). Chain it into
``false_elim`` and a contradiction proves anything at all.

.. admonition:: Your turn
   :class: tip

   Put the last two together: from a proof of ``A`` and a proof of ``¬A``, derive a
   completely unrelated ``C``.

   .. code-block:: alg

      import core(false_elim, negation_elim);

      lemma clash(A C : Prop, x := A, nx := ¬A)
        ⊢ C;
      proof
        by wip(?goal);
      wip;

   .. hint::

      Start with ``by false_elim(C) then x := A, nx := ¬A ⊢ False;`` — now you only
      owe ``False``. Reach it with ``negation_elim(A)``, whose two ``cases`` are
      ``⊢ A`` (close ``by x``) and ``⊢ ¬A`` (close ``by nx``) — each ``case`` carrying
      ``x := A, nx := ¬A`` in its context.

With the connectives in hand, the only thing left in ``core`` is the quantifiers —
and they're next.
