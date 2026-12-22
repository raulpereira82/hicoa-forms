# hicoa-forms

Instrumentos de avaliação psicológica HICOA, publicados em
[forms.hicoa.pt](https://forms.hicoa.pt). Cada instrumento é uma página HTML
única, e as respostas são enviadas para Google Sheets/Docs através de
Apps Script.

Os cinco instrumentos dividem-se em três grupos: **estado atual** (K10 e BSI),
**padrões profundos** (YSQ-S3) e **personalidade** (Mini-Mult e 16PF-5).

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

## Qual usar

- **Primeiro contacto / estado atual:** K10 e BSI
- **Formulação e padrões repetidos:** YSQ-S3
- **Perfil de personalidade normal:** 16PF-5
- **Suspeita de psicopatologia ou dúvidas sobre a validade das respostas:**
  Mini-Mult

## Estado e próximos instrumentos

- **Backend único:** está preparado um recetor único de respostas
  (Apps Script, fora deste repositório) com anti-duplicados, tokens por
  paciente/casal e alertas clínicos por email (BSI item 9, K10 ≥ 30,
  PHQ-9 item 9). Os formulários atuais continuam a enviar para os
  endereços anteriores até o backend ser publicado pelo consultório e
  os formulários serem religados e testados.
- **PHQ-9 (`phq9/`) e GAD-7 (`gad7/`):** páginas criadas com a redação
  oficial portuguesa para Portugal (permissão expressa de reprodução),
  mas **não ativas**: sem endpoint de envio e sem link na página
  inicial até o backend único estar publicado e testado. Ver
  `TESTES.md` em cada pasta para cotação e cortes.
- **AUDIT:** redação e cotação da Norma DGS 030/2012 verificadas, mas
  a reprodução online requer permissão da OMS, ainda não obtida —
  página não criada.
- **CSI-4 (casais):** cotação confirmada (0–21, ≤13 dissatisfação
  notável), mas a redação portuguesa completa validada (Lamela et al.,
  2020) não está acessível em fonte primária — página não criada até
  ser obtida junto dos autores com autorização.
