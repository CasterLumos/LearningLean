# Tutorial

## Táticas

### `rfl`

`rfl` prova objetivos da forma `X = X`.

Em outras palavras, a tática `rfl` fecha qualquer objetivo da forma `A = B` se `A` e `B` forem idênticos.

`rfl` é abreviação de *"reflexividade (da igualdade)"*.

**Exemplo:**

Se o objetivo for assim:

```lean
x + 37 = x + 37
```

então `rfl` vai fechá-lo. Mas se for `0 + x = x`, então `rfl` não vai funcionar, pois mesmo que $0 + x$ e $x$ sejam sempre iguais como números, eles não são iguais como termos. O único termo idêntico a `0 + x` é `0 + x`.

---

### `rw`

Se `h` é uma prova de uma igualdade `X = Y`, então `rw [h]` vai trocar todos os `X` do objetivo por `Y`. É o jeito de "substituir".

**Variantes:**

- `rw [← h]` — troca `Y` por `X` (obtenha a seta para trás digitando `\left` ou `\l`).
- `rw [h1, h2]` — executa uma sequência de reescritas.
- `rw [h] at h2` — troca `X` por `Y` na hipótese `h2`.
- `rw [h] at h1 h2 ⊢` — troca `X` por `Y` em duas hipóteses e no objetivo (obtenha o símbolo `⊢` com `\|-`).
- `repeat rw [add_zero]` — continua trocando `? + 0` por `?` até não haver mais ocorrências de `? + 0`.
- `nth_rw 2 [h]` — troca por `Y` apenas o segundo `X` do objetivo.

**Exemplo 1 (reescrevendo no objetivo):**

Se você tem a hipótese `h : x = y + y` e o seu objetivo é:

```lean
succ (x + 0) = succ (y + y)
```

então:

```lean
rw [add_zero]
```

vai mudar o objetivo para `succ x = succ (y + y)`, e depois:

```lean
rw [h]
```

vai mudar o objetivo para `succ (y + y) = succ (y + y)`, que pode ser resolvido com `rfl`.

**Exemplo 2 (reescrevendo em uma hipótese):**

Você também pode usar `rw` para mudar uma hipótese. Por exemplo, se você tem duas hipóteses:

```lean
h1 : x = y + 3
h2 : 2 * y = x
```

então `rw [h1] at h2` vai transformar `h2` em `h2 : 2 * y = y + 3`.

---

## Teoremas

### `four_eq_succ_three`
`four_eq_succ_three` é uma prova de `4 = succ 3`.

### `one_eq_succ_zero`
`one_eq_succ_zero` é uma prova de `1 = succ 0`.

### `three_eq_succ_two`
`three_eq_succ_two` é uma prova de `3 = succ 2`.

### `two_eq_succ_one`
`two_eq_succ_one` é uma prova de `2 = succ 1`.

### `add_zero`
`add_zero a` é uma prova de que `a + 0 = a`.

- **Resumo:** `add_zero` é na verdade uma função que recebe um número e devolve uma prova de um teorema sobre esse número. Por exemplo, `add_zero 37` é uma prova de que `37 + 0 = 37`. A tática `rw` aceita `rw [add_zero]` e vai tentar descobrir qual número você deixou de fornecer.
- **Detalhes:** Matemáticos às vezes pensam em `add_zero` como "uma coisa só", a saber, uma prova de que $\forall n \in \mathbb{N}, n + 0 = n$. Isso é apenas outra maneira de dizer que é uma função que pode receber qualquer número `n` e devolver uma prova de que `n + 0 = n`.

### `add_succ`
`add_succ a b` é a prova de `a + succ b = succ (a + b)`.