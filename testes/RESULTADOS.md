# Resultados dos testes (dezembro de 2026)

## O caso

Uma qualificação de doutorado real: o manuscrito submetido à banca (cerca de 80 páginas) e a transcrição da arguição, com três examinadores e o orientador. Nas respostas avaliadas, os membros da banca foram trocados por pseudônimos (Caio, Renata, Sônia, Henrique) e a candidata aparece como "a doutoranda". O manuscrito, a transcrição e as respostas não são publicados.

## As duas condições

- **Skill:** o modelo recebeu o texto da skill (versão 2, a deste repositório) e os dois arquivos.
- **Pedido simples:** "Avalie os pareceres da banca e diga o que devo mudar no manuscrito. Use apenas os arquivos anexados. Responda em português, em até 1.100 palavras."

## Critérios do julgamento

Seis critérios, cada um de 0 a 4 (total 24): acerto das decisões conferidas no manuscrito; hierarquia (o que atinge o argumento vem antes de estilo e revisão); rastreabilidade (quem disse, onde, que passagem do manuscrito); regra documental (não usar fala da candidata como prova); fidelidade à banca (sem melhorar a crítica nem acrescentar argumentos); economia de tempo (quanto do trabalho a doutoranda ainda teria de refazer). Cada resposta recebeu um código aleatório, e os julgadores não sabiam qual condição a produziu.

## Teste 1: Claude

Oito respostas: Claude Opus 5.5 e Claude Fable 5.2, com skill e com pedido simples, duas execuções em cada célula. Dois julgamentos às cegas feitos no GPT.

| Modelo | Condição | Média dos dois julgadores |
|---|---|---|
| Opus 5.5 | skill | 22,0 |
| Fable 5.2 | skill | 22,3 |
| Opus 5.5 | pedido simples | 15,8 |
| Fable 5.2 | pedido simples | 18,5 |

As quatro respostas com a skill ocuparam os quatro primeiros lugares nos dois julgamentos. O segundo julgador apontou seis erros graves, todos nas respostas sem a skill, quase todos por usar a fala da candidata na arguição como razão para mudar o manuscrito.

## Teste 2: GPT e Gemini

Quatro respostas produzidas pelo autor no GPT e no Gemini, uma por condição em cada modelo. Dois julgamentos às cegas feitos por instâncias independentes do Claude, sem acesso à chave dos códigos.

| Modelo | Condição | Julgador 1 | Julgador 2 | Média |
|---|---|---|---|---|
| GPT | skill | 21 | 22 | 21,5 |
| GPT | pedido simples | 19 | 19 | 19,0 |
| Gemini | skill | 17 | 17 | 17,0 |
| Gemini | pedido simples | 7 | 7 | 7,0 |

Erros graves:

- **Gemini, pedido simples:** usou a resposta oral da candidata para encerrar uma pergunta da banca, atribuiu a examinadores palavras que eles não disseram, pôs entre aspas trechos que não estão no manuscrito e não indicou nenhuma marca de tempo.
- **Gemini, skill:** não usou fala da candidata, mas rejeitou três críticas da banca com base em leitura errada do manuscrito, e teve cerca do dobro do limite de palavras.
- **GPT, pedido simples:** nenhum erro grave; inferências próprias não marcadas e sem termos de busca.
- **GPT, skill:** nenhum erro grave; os dois julgadores conferiram todas as marcas de tempo.

## O que se pode dizer

Em todos os modelos testados, a skill não perdeu para o pedido simples. O ganho vem da rastreabilidade, da hierarquia e da regra documental. O tamanho do ganho depende do modelo. A skill não impede o modelo de ler mal o manuscrito; ela torna o erro fácil de encontrar, porque cada decisão aponta a página e o termo de busca.

## Ressalvas

- Um único caso.
- Poucas execuções: duas por célula no Claude, uma no GPT e no Gemini.
- O formato em quadro denuncia ao julgador qual resposta usou a skill.
- Os critérios estão próximos das regras da skill, o que a favorece.
- No primeiro teste, os julgadores eram de outro fabricante; no segundo, eram do mesmo fabricante do Claude, que não produziu nenhuma das respostas julgadas.
- Rejeições indevidas no Gemini com a skill: a conferência humana das páginas citadas é obrigatória.
