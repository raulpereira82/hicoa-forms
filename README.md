# hicoa-forms

Instrumentos de avaliação psicológica HICOA, publicados em
[forms.hicoa.pt](https://forms.hicoa.pt). Cada instrumento é uma página HTML
única, e as respostas são enviadas para um backend único em
Apps Script, que as guarda numa folha de cálculo por instrumento, com
anti-duplicados, tokens por paciente/casal e alertas clínicos por email.

Os instrumentos dividem-se em três grupos: **estado atual** (K10, BSI,
PHQ-9 e GAD-7), **padrões profundos** (YSQ-S3) e **personalidade**
(Mini-Mult e 16PF-5).

## K10 — Escala de Kessler (`k10/`)

Triagem rápida do sofrimento psicológico geral: 10 perguntas sobre as últimas
4 semanas, sobretudo sintomas de ansiedade e depressão, sem apontar para um
diagnóstico específico. O total vai de 10 a 50:

- 10–19: provável bem-estar
- 20–24: sofrimento ligeiro
- 25–29: sofrimento moderado
- 30–50: sofrimento grave

Serve bem no primeiro contacto e para acompanhar a evolução ao longo do
tratamento, repetindo de mês a mês. Diz *quanto* a pessoa está mal, não
*porquê*.

## BSI — Inventário de Sintomas Psicopatológicos (`bsi/`)

53 itens sobre a última semana, cotados de 0 (nunca) a 4 (muitíssimas vezes).
Dá nove dimensões — somatização, obsessões-compulsões, sensibilidade
interpessoal, depressão, ansiedade, hostilidade, ansiedade fóbica, ideação
paranoide e psicoticismo — e três índices globais: Índice Geral de Sintomas
(IGS), Total de Sintomas Positivos (TSP) e Índice de Sintomas Positivos (ISP).

Na versão portuguesa (Canavarro, 1999), um ISP igual ou superior a 1,7 sugere
perturbação emocional significativa. Se o K10 diz se há sofrimento, o BSI diz
onde ele se concentra.

## YSQ-S3 — Questionário de Esquemas de Young (`ysq/`)

Mede padrões de vida inteira, não sintomas da semana: 90 afirmações, 5 por
cada um dos 18 esquemas iniciais desadaptativos, agrupados em cinco domínios
(Desconexão/Rejeição, Autonomia/Desempenho Prejudicados, Limites Prejudicados,
Orientação para o Outro e Supervigilância/Inibição). Responde-se de 1 a 6 e
lê-se a média de cada esquema.

Serve para a formulação do caso — perceber padrões repetidos nas relações,
autocrítica intensa, dificuldade em dizer não — sobretudo na terapia do
esquema. Não diagnostica nenhuma perturbação.

## Mini-Mult (`minimult/`)

Versão reduzida do MMPI (Kincannon, 1968): 71 itens de verdadeiro/falso em vez
dos 566 originais. Tem três escalas de validade (L, F e K), que mostram se a
pessoa respondeu de forma defensiva, exagerada ou inconsistente, e oito
escalas clínicas: hipocondria (Hs), depressão (D), histeria (Hy), desvio
psicopático (Pd), paranoia (Pa), psicastenia (Pt), esquizofrenia (Sc) e
hipomania (Ma).

Os nomes são os clássicos do MMPI e soam mais graves do que são: lê-se o
perfil em notas T (acima de T65 merece atenção clínica), nunca uma escala
isolada como diagnóstico. É o instrumento do conjunto mais virado para
psicopatologia e para contextos onde a validade das respostas importa.

> **Estado (dezembro de 2026): temporariamente indisponível.** Uma auditoria
> encontrou erros de transcrição nas tabelas de conversão e dúvidas na chave
> de cotação que não foi possível verificar contra as fontes originais
> (artigo de Kincannon, 1968, e tabelas normativas do MMPI, material
> licenciado). O instrumento fica suspenso até essa verificação ser feita
> com fontes legítimas; não deve ser usado clinicamente entretanto.

## 16PF-5 — Questionário de Personalidade de Cattell (`16pf5/`)

Mede personalidade normal, não patologia: 185 itens que dão 16 traços
primários (afabilidade, raciocínio, estabilidade, dominância, animação,
atenção às normas, atrevimento, sensibilidade, vigilância, abstração,
privacidade, apreensão, abertura à mudança, autossuficiência, perfecionismo
e tensão), combinados em cinco fatores globais: extroversão, ansiedade,
dureza, independência e autocontrolo. Cada traço é um contínuo cotado de 1 a
10, com 5–6 na média.

Serve para conhecer o funcionamento habitual da pessoa — como se relaciona,
como decide, como lida com pressão — em contexto clínico, de orientação ou
organizacional.

## PHQ-9 — Questionário de Saúde do Paciente (`phq9/`)

Rastreio de sintomas depressivos nas últimas 2 semanas: 9 itens cotados de
0 a 3, total de 0 a 27 (mínimo 0–4, ligeiro 5–9, moderado 10–14,
moderadamente grave 15–19, grave 20–27), mais um item funcional não cotado.
Ponto de corte de rastreio ≥ 10. O item 9 (pensamentos de autolesão/morte)
positivo gera alerta imediato ao clínico e mostra mensagem de apoio ao
paciente. Redação oficial portuguesa para Portugal, com permissão expressa
de reprodução. Ver `phq9/TESTES.md` para cotação e ressalvas (um estudo
clínico português encontrou corte ótimo de 9; corte ≥ 10 confirmado por
decisão clínica de 2026-12-23).

## GAD-7 — Escala de Ansiedade Generalizada (`gad7/`)

Rastreio de sintomas de ansiedade nas últimas 2 semanas: 7 itens cotados de
0 a 3, total de 0 a 21 (mínimo 0–4, ligeiro 5–9, moderado 10–14, grave
15–21). Ponto de corte de rastreio ≥ 8 (a literatura portuguesa, Sousa
et al., 2015, refere ≥ 8 como sintomatologia ansiosa significativa;
corte adotado por decisão clínica de 2026-12-23; as bandas de gravidade
5/10/15 mantêm-se). Redação oficial portuguesa para Portugal, com
permissão expressa de reprodução. Ver `gad7/TESTES.md` para cotação e
ressalvas.

## Qual usar

- **Primeiro contacto / estado atual:** K10 e BSI; PHQ-9 e GAD-7 para
  rastreio e monitorização de depressão e ansiedade
- **Formulação e padrões repetidos:** YSQ-S3
- **Perfil de personalidade normal:** 16PF-5
- **Suspeita de psicopatologia ou dúvidas sobre a validade das respostas:**
  Mini-Mult

## Estado e próximos instrumentos

- **Backend único (ativo desde dezembro de 2026):** todos os
  formulários ativos enviam para um único recetor em Apps Script (fora
  deste repositório), que guarda as respostas numa folha por instrumento,
  com anti-duplicados por identificador de submissão, tokens por
  paciente/casal (link com `?t=`) e alertas clínicos por email (BSI
  item 9, K10 ≥ 30, PHQ-9 item 9). A exigência de token válido ainda
  não está ativada; passa a estar quando os links com token estiverem
  em uso corrente.
- **PHQ-9 (`phq9/`) e GAD-7 (`gad7/`): ativos** e ligados na página
  inicial, com a redação oficial portuguesa para Portugal (permissão
  expressa de reprodução). Ver `TESTES.md` em cada pasta para cotação,
  cortes e ressalvas.
- **AUDIT:** redação e cotação da Norma DGS 030/2012 verificadas, mas
  a reprodução online requer permissão da OMS, ainda não obtida —
  página não criada.
- **CSI-4 (casais):** cotação confirmada (0–21, ≤13 dissatisfação
  notável), mas a redação portuguesa completa validada (Lamela et al.,
  2020) não está acessível em fonte primária — página não criada até
  ser obtida junto dos autores com autorização.
