# PHQ-9 — testes de fronteira da cotação

Cotação: soma dos itens 1–9, cada um 0–3; total 0–27. O item 10
(funcional) não é cotado. Corte de rastreio: total ≥ 10. Item 9 > 0
exige avaliação de risco independentemente do total e mostra mensagem
de apoio ao respondente; o backend envia alerta ao clínico.

| Total | Banda esperada | Corte ≥10 |
|---|---|---|
| 0 | mínimo | não |
| 4 | mínimo | não |
| 5 | ligeiro | não |
| 9 | ligeiro | não |
| 10 | moderado | sim |
| 14 | moderado | sim |
| 15 | moderadamente grave | sim |
| 19 | moderadamente grave | sim |
| 20 | grave | sim |
| 27 | grave | sim |

Casos extremos: todos os itens a 0 → total 0 (mínimo); todos a 3 →
total 27 (grave). Item 9 = 1 com restantes a 0 → total 1 (mínimo),
mas alerta de risco ativo.

Nota: estudo clínico português (Ferreira et al., 2019) encontrou corte
ótimo de 9; usa-se o corte internacional ≥10, decisão a rever pelo
clínico. Redação: versão oficial "Portuguese for Portugal"
(phqscreeners.com), com permissão expressa de reprodução.
Estado: página criada mas **não ativa** (sem endpoint, sem link na
página inicial) até o backend único ser publicado.
