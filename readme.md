# LearningLean

Repositório de estudos sobre **Lean 4** (linguagem de programação funcional e assistente de provas), começando pela formalização dos números naturais e evoluindo para tópicos de matemática pura e verificação formal.

## Roadmap de Estudos

- [X] **Fase 1:** [The Natural Number Game (NNG4 - PT-BR)](https://adam.math.hhu.de/g/leanprover-community/nng4?lang=pt-BR) — Fundamentos e intuição de táticas no navegador.
- [ ] **Fase 2:** Configuração local no VS Code (`elan` + extensão oficial do Lean 4 + `lake`).
- [ ] **Fase 3:** [Mathematics in Lean (MIL)](https://leanprover-community.github.io/mathematics_in_lean/) — Formalização usando a `Mathlib`.
- [ ] **Fase 4:** Projetos práticos de formalização (Álgebra, Análise Real, etc.).

## Estrutura de Pastas

```text
LearningLean/
├── nng4/
│   ├── atividades.md   # Soluções e anotações das atividades do NNG4
│   └── tutorial.md     # Guia de táticas e teoremas do Tutorial World
└── README.md

```

## Progresso — Natural Number Game (NNG4)

| Mundo | Status | Principais Táticas / Conceitos | Anotações |
| --- | --- | --- | --- |
| Tutorial World | [X] | `rfl`, `rw` | [tutorial.md](https://www.google.com/search?q=nng4/tutorial.md) · [atividades.md](https://www.google.com/search?q=nng4/atividades.md) |
| Addition World | [ ] | `induction`, `rw [← ...]` | — |
| Multiplication World | [ ] |  | — |
| Power World | [ ] |  | — |
| Implication World | [ ] | `intro`, `exact`, `apply` | — |
| AdvAddition World | [ ] |  | — |
| AdvMultiplication World | [ ] |  | — |
| ≤ World | [ ] |  | — |
| Algorithm World | [ ] |  | — |

## Ambiente

* **Atual:** Navegador (Lean Game Server — nenhuma instalação local necessária).
* **Próximo passo:** VS Code + extensão `leanprover.lean4`.