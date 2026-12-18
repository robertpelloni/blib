# blib Builder Prompt

> **Provenance — read first.** Robert (Dec 18, 2026) directed that the builder
> prompts for this program be based on **bob prompt #1**. That canonical text
> was searched for on Dec 18, 2026 — workspace files, saved memory and past
> conversations, and GitHub code search across robertpelloni's repositories —
> and **was not located**. It is NOT reproduced, paraphrased, or substituted
> here. The slot below stays reserved for it; when Robert supplies the text or
> points to where it lives, it goes in verbatim as the base of this prompt.

## BASE PROMPT SLOT — BOB PROMPT #1

[NOT LOCATED as of 2026-12-18 — awaiting Robert's canonical text. Do not
improvise a substitute and call it bob prompt #1.]

## Project build instructions (Robert, Dec 18, 2026)

You are building **blib** (b[lib]) — the companion to
[btk](https://github.com/robertpelloni/btk).

1. **Improve, mix, and rename the other major UI libraries** the same way
   Robert did with his own (bcs from CopperSpice/Qt, bgtk from GTK, bqt from
   Qt Base): take each library under `libs/` as reference, extract what is
   best in it, unify overlapping ideas into one implementation, and bring the
   result into the family under the family naming.
2. **Add the same libs.** The family lines (bcs, bqt, bgtk) are here too,
   under `family/`, at the same pins as btk — blib and btk are two views of
   one merge, not two competing toolkits.
3. **Port to the major languages, simultaneously.** Every absorbed component
   is ported in the same pass to: **C, C++, Rust, Go, C#, Java, TypeScript,
   and Python** — one language-neutral core contract, per-language shells,
   and a parity matrix kept current in the same commits as the code.
4. **Licences are load-bearing.** Each upstream library keeps its licence
   terms; absorption means reimplementation and interoperation where a
   licence requires it, never licence-stripping. Record provenance per
   component: source library, pin, licence, and what was taken (idea,
   behaviour, or code where permitted).
5. **Generic first; honesty of state; clean room** — the same rules as the
   btk builder prompt: standalone and reusable, verified facts distinct from
   claims, tests that assert real behaviour, and no private-corpus material
   in any repo.
6. **The merge.** When both stagings are reported and Robert's word is given,
   the btk and blib lines merge as **bobui/bui/btk** — one super toolkit,
   one parity matrix, one builder prompt (this file's successor).
