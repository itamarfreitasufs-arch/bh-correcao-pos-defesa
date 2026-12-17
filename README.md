# BH.Correção pós-defesa

Skill para modelos de linguagem que examina os pareceres e a arguição de uma banca de qualificação ou defesa e orienta a correção da tese, dissertação, monografia ou projeto a partir deles.

**Autoria:** Itamar Freitas (Universidade Federal de Sergipe, ORCID [0000-0002-0605-7214](https://orcid.org/0000-0002-0605-7214)). Versão 0.2, de 17/12/2026. Consulte o [histórico de versões](CHANGELOG.md).
**Licença:** [CC BY 4.0](LICENSE). Pode usar, copiar e adaptar, inclusive para outros fins, desde que cite o autor, indique a licença e diga o que foi alterado.

## O que a skill faz

Numa banca de doutorado, o orientando gasta cerca de dezesseis horas para ler os pareceres, tipificar as críticas, hierarquizá-las das mais graves às mais leves, conferir cada uma no manuscrito e decidir o que vai acatar. A skill faz esse trabalho em cerca de vinte minutos, transcrição incluída. A correção do texto continua com o orientando.

Ela se apoia em quatro regras:

1. **Regra documental.** Toda mudança se fundamenta na versão submetida à banca. Falas do candidato na arguição não provam nada sobre o manuscrito.
2. **Regra de atribuição.** Cada decisão diz quem fez a crítica, onde (página do parecer ou marca de tempo) e que passagem do manuscrito sustenta o encaminhamento.
3. **Não melhorar o parecerista.** A crítica é registrada como foi feita, com o excerto literal.
4. **Gravidade pelo efeito no argumento**, não pela ênfase nem pela posição de quem fala.

As críticas são classificadas em seis níveis (epistemológico: problema e argumento; epistemológico: teoria e conceitos; metodológico: método e fontes; valorativo e ideológico; exposição; estilo e revisão), e a skill traz caminhos para lidar com a falta de critério comum entre os membros da banca: examinadores detalhistas e sintéticos, perguntas em vez de afirmações, desejos e condições que não são obrigação, ironia e metáfora.

O relatório formal reúne introdução, descrição analítica em quadro, classificação pela modalidade, plano de correção e conclusão. O plano distingue mudanças macroestruturais e microestruturais e indica as decisões que cabem à orientação e ao autor.

O texto completo está em [`bh-correcao-pos-defesa/SKILL.md`](bh-correcao-pos-defesa/SKILL.md).

## Como usar

**No Claude (claude.ai ou Claude Code).** Baixe a pasta `bh-correcao-pos-defesa` e adicione-a como skill (em claude.ai: Configurações > Capacidades > Skills; no Claude Code: copie a pasta para `~/.claude/skills/`). Depois peça, por exemplo: "Examine os pareceres da banca e diga o que devo corrigir", anexando o manuscrito submetido e os pareceres ou a transcrição da arguição.

**Em outros modelos (GPT, Gemini e outros).** Cole o conteúdo do `SKILL.md` no início da conversa, ou nas instruções do projeto, e anexe os mesmos arquivos.

Em qualquer caso, envie:

- a versão do manuscrito que foi submetida à banca, não uma versão posterior;
- os pareceres escritos e, se houver, a transcrição da arguição ou a ata.

**Confira sempre as páginas citadas no PDF.** A skill indica onde conferir justamente para que o orientando e o orientador verifiquem cada decisão. Ela não substitui essa conferência.

## Resultados dos testes da versão 0.1

Os resultados abaixo dizem respeito à versão enxuta original (v2 interna). A versão 0.2 (v4 interna) mudou as regras de hierarquização e a apresentação do relatório. Seu desempenho ainda precisa ser avaliado separadamente.

Os testes usaram uma qualificação de doutorado real (manuscrito e transcrição da arguição), com os nomes trocados por pseudônimos. Cada resposta foi avaliada às cegas por dois julgadores, em seis critérios de 0 a 4 (total de 24 pontos), comparando a skill com um pedido simples ("Avalie os pareceres da banca e diga o que devo mudar no manuscrito").

| Modelo | Com a skill | Pedido simples |
|---|---|---|
| Claude Opus 5.5 | 22,0 | 15,8 |
| Claude Fable 5.2 | 22,3 | 18,5 |
| GPT | 21,5 | 19,0 |
| Gemini | 17,0 | 7,0 |

Em todos os modelos, a skill não perdeu para o pedido simples, e o ganho veio sobretudo da rastreabilidade (quem disse, onde, em que página) e da regra documental. O único uso de fala da candidata como razão de mudança no teste externo apareceu sem a skill, e no Claude os erros graves apontados por um dos julgadores estavam todos nas respostas sem a skill. O tamanho do ganho depende do modelo: pequeno no GPT, cujo pedido simples já é bom, e grande no Gemini.

**Ressalvas.** Foi um único caso, com poucas execuções por condição (duas no Claude, uma no GPT e no Gemini). O formato em quadro denuncia ao julgador qual resposta usou a skill. Os critérios de avaliação estão próximos das regras da skill, o que a favorece. No Gemini, a skill gerou três rejeições indevidas de críticas da banca, por leitura errada do manuscrito: a skill melhora a forma e a rastreabilidade mais do que a exatidão da leitura. Por isso a conferência humana das páginas citadas é obrigatória.

Detalhes em [`testes/RESULTADOS.md`](testes/RESULTADOS.md). As respostas dos modelos, o manuscrito e a transcrição não são publicados, para proteger a candidata e a banca.

O percurso de construção, os testes, o tempo e o custo estão narrados na nota de método [`docs/nota-de-metodo.md`](docs/nota-de-metodo.md), também publicada em https://iaeduca.online/correcao/metodo.html.

## Como citar

Cite a versão que utilizou. O [CITATION.cff](CITATION.cff) identifica a versão 0.2.

**Versão 0.2**

FREITAS, Itamar. *BH.Correção pós-defesa: skill para examinar pareceres de banca e orientar a correção de teses, dissertações e monografias*. Versão 0.2. [Software]. GitHub, 17 dez. 2026. [Código da versão 0.2](https://github.com/itamarfreitasufs-arch/bh-correcao-pos-defesa/tree/v0.2-2026-12-17).

**Versão 0.1**

FREITAS, Itamar. *BH.Correção pós-defesa: skill para examinar pareceres de banca e orientar a correção de teses, dissertações e monografias*. Versão 0.1. [Software]. Zenodo, 11 dez. 2026. DOI: [10.5281/zenodo.25078087](https://doi.org/10.5281/zenodo.25078087).

Para consultar o instrumento associado aos testes originais, use a [versão preservada no Zenodo](https://doi.org/10.5281/zenodo.25078087).

## Aviso

A skill organiza a leitura dos pareceres; não decide pelo orientando nem pelo orientador. Correções de rumo (objeto, recorte, método, objetivos) ficam sempre para decisão humana.
