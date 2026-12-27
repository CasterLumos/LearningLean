# Atividades

## Atividade 1
Se $x$ e $q$ são números naturais arbitrários, então $37x + q = 37x + q$.

```lean
example (x q : ℕ) : 37 * x + q = 37 * x + q := by
  rfl
```

## Atividade 2
Se $x$ e $y$ são números naturais, e $y = x + 7$, então $2y = 2(x + 7)$.

```lean
example (x y : ℕ) (h : y = x + 7) : 2 * y = 2 * (x + 7) := by
  rw [h]
  rfl
```

## Atividade 3
$2$ é o número depois do número depois de $0$.

```lean
example : 2 = succ (succ 0) := by
  rw [two_eq_succ_one]
  rw [one_eq_succ_zero]
  rfl
```

## Atividade 4
$2$ é o número depois do número depois de $0$ (reescrevendo da direita para a esquerda).

```lean
example : 2 = succ (succ 0) := by
  rw [← one_eq_succ_zero]
  rw [← two_eq_succ_one]
  rfl
```

## Atividade 5
$a + (b + 0) + (c + 0) = a + b + c$.

```lean
example (a b c : ℕ) : a + (b + 0) + (c + 0) = a + b + c := by
  rw [add_zero]
  rw [add_zero]
  rfl
```

## Atividade 6
$a + (b + 0) + (c + 0) = a + b + c$ (especificando os argumentos de `add_zero`).

```lean
example (a b c : ℕ) : a + (b + 0) + (c + 0) = a + b + c := by
  rw [add_zero c]
  rw [add_zero b]
  rfl
```

## Atividade 7
**Teorema `succ_eq_add_one`:** Para todo número natural $n$, temos $\operatorname{succ}(n) = n + 1$.

```lean
theorem succ_eq_add_one n : succ n = n + 1 := by
  rw [one_eq_succ_zero]
  rw [add_succ]
  rw [add_zero]
  rfl
```

## Atividade 8
$2 + 2 = 4$.

```lean
example : (2 : ℕ) + 2 = 4 := by
  nth_rw 2 [two_eq_succ_one]
  rw [add_succ]
  rw [one_eq_succ_zero]
  rw [add_succ]
  rw [add_zero]
  rw [four_eq_succ_three]
  rw [three_eq_succ_two]
  rfl
```