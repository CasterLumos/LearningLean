# LearningLean

Repositório de estudos sobre **Lean 4** (linguagem de programação funcional e assistente de provas), começando pela formalização dos números naturais e evoluindo para tópicos de matemática pura e verificação formal.

## Roadmap de Estudos

- [ ] **Fase 1:** [The Natural Number Game (NNG4 - PT-BR)](https://adam.math.hhu.de/g/leanprover-community/nng4?lang=pt-BR) — Fundamentos e intuição de táticas no navegador.
- [ ] **Fase 2:** Configuração local no VS Code (`elan` + extensão oficial do Lean 4 + `lake`).
- [ ] **Fase 3:** [Mathematics in Lean (MIL)](https://leanprover-community.github.io/mathematics_in_lean/) — Formalização usando a `Mathlib`.
- [ ] **Fase 4:** Projetos práticos de formalização (Álgebra, Análise Real, etc.).

## Estrutura de Pastas

```text
LearningLean/
├── nng4/          # Provas salvas e anotações dos Mundos do Natural Number Game
└── README.md

```

## Progresso — Natural Number Game (NNG4)

| Mundo | Status | Principais Táticas / Conceitos |
| --- | --- | --- |
| Tutorial World | [ ] | `rfl`, `rw` |
| Addition World | [ ] | `induction`, `rw [← ...]` |
| Multiplication World | [ ] |  |
| Power World | [ ] |  |
| Implication World | [ ] | `intro`, `exact`, `apply` |
| AdvAddition World | [ ] |  |
| AdvMultiplication World | [ ] |  |
| ≤ World | [ ] |  |
| Algorithm World | [ ] |  |

## Cheat Sheet de Táticas

> Anote aqui com suas próprias palavras o que cada tática faz conforme for descobrindo no jogo.

* **`rfl`**: fecha objetivos da forma `x = x` (reflexividade da igualdade).
* **`rw [h]`**: reescreve o objetivo substituindo o lado esquerdo de `h` pelo lado direito (`rw [← h]` faz o inverso).
* **`induction n with d hd`**: inicia uma demonstração por indução em `n`, gerando o caso base e o passo indutivo.
* **`intro h`**: introduz uma hipótese ou variável de uma implicação (`P → Q`) no contexto local.
* **`exact h`**: fecha o objetivo se o tipo de `h` for exatamente igual ao objetivo atual.
* **`apply h`**: reduz o objetivo atual usando a hipótese/teorema `h`.

## Ambiente

* **Atual:** Navegador (Lean Game Server — nenhuma instalação local necessária).
* **Próximo passo:** VS Code + extensão `leanprover.lean4`.