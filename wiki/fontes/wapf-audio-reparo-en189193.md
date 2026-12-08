# Wise Traditions: reparo com fscript de EN189 e EN193

EN189 e EN193 foram processados novamente a partir de seus **MP3s inteiros**, em novas versões locais, com `fscript --text --raw --local --model parakeet-ultra`, sem início/fim ou limite de duração. Os defeitos concretos eram grandes lacunas de texto/anúncios em EN189 e fragmentação semântica grave em EN193. Não foi retranscrição apenas para marcar leitura. V3, logs, verificações históricas, lote20c, base435 e contagens publicadas permanecem preservados.

Os dois processos retornaram **0**: EN189 **17 blocos anunciados/concluídos**, EN193 **11**. A leitura semântica integral das duas novas saídas cobre **566 linhas e 55.454 caracteres**, incluindo anúncios/finais/repetições. A primeira tentativa de EN189 falhou por bloqueio de cache antes de gerar texto; seu erro/retorno foram preservados. A repetição ocorreu após término real, com permissão de filesystem, e a execução bem-sucedida processou os dois sequencialmente no mesmo acompanhamento, sem reinício por timeout.

EN189 agora preserva anúncios iniciais, a conclusão publicitária de colágeno/probióticos e trechos do contexto agrícola/filme antes ausentes no V3. EN193 preserva melhor a sequência de alegações de litígio, incluindo uma **negação** no relato de opinião inicial de um perito, seguida de mudança de opinião alegada; a versão anterior estava corrompida nesse ponto. Não se retroinseriu conteúdo nos V3. Persistem erros de nomes/termos e regressões; novo ASR não é transcrição humana validada, prova de integridade de áudio ou confirmação das alegações médicas/jurídicas. Nenhuma receita temática completa nova.

O [caderno e comparação](#caderno-e-comparação) separa usos culinários, publicidade, metáforas e relatos. O [inventário](../../raw/wapf-audio-reparo-en189193-2026-12-08.json) conserva identidades/URLs, hashes dos originais e novas versões, duração de ffprobe, blocos e faixas/provas. Os logs só mostram índices/contagens: **não fornecem intervalos internos de cada bloco, que não foram inventados**. Metadados de duração e primeiro/último timestamp também não demonstram cobertura acústica. Áudio não foi ouvido. São duas versões adicionais dos mesmos dois GUIDs, **incremento global de GUIDs zero**. Comandos reais, PID/retornos, logs, originais textuais e notas críticas ficam no pacote privado; nenhuma transcrição protegida extensa ou contato integra a derivação pública.

## Execução conferida e versões

O principal verificou os comandos efetivamente executados, retornos, quatro hashes antigos e novos por fonte, faixas e logs completos. Leu a derivação/comparação inteira e passagens focais dos ASRs; não releu integralmente os dois novos textos. O agente delegado os leu inteiros, incluindo anúncios/finais. OsMP3s correspondem aos mesmos hashes de antes: EN189 **1.958,639093s**, EN193 **1.254,387551s**, segundo ffprobe. São duração de mídia, não de receita.

```sh
fscript <MP3-inteiro> <novo-TXT> --text --raw --local --model parakeet-ultra
```

Esse é um **modelo público do comando**, com caminhos privados substituídos por marcadores; os flags/modelo são os executados. Não houve flags de início/fim ou corte por duração. EN189 terminou17/17blocos eEN193 terminou11/11. Intervalos internos de cada bloco não foram emitidos. O primeiro erro de cache, o término real e a repetição posterior estão preservados, sem tratar timeout de observação como motivo para reiniciar. [Hashes, durações e prova por versão](../../raw/wapf-audio-reparo-en189193-2026-12-08.json).

A base fixa435 permanece com110versões/107GUIDs lidos após20c; estas duas versões adicionais elevam a112 as versões documentadas **incluindo-as**, sem alterar aquela base ou aumentar a união de107GUIDs. V3 e versões novas mantêm provas próprias. A transcrição não confirma as alegações de saúde/litígio nem torna o texto isento de erros.

## Caderno e comparação

Extração dos dois novos ASRs lidos integralmente, sem importar prova do V3 nem completar outros episódios. Não há preparo temático reproduzível, adaptação nossa ou cálculo de carboidratos. Ausências referem-se ao texto exato disponível; destinos remetidos não foram lidos. Claims comerciais, tradição, hipóteses e relatos não são ensaios ou laudos de caldo. Protocolos clínicos/infantis e dados particulares não são instruções públicas.

| Fonte nova / faixa | Uso temático ou adjacente | Quantidades/método/tempo/rendimento e limites |
|---|---|---|
| [EN189](https://wisetraditions.libsyn.com/189-secrets-of-the-biggest-little-farm), L23–26/02:47–03:05; L179–190/17:03–18:04 | Órgãos/tutano/intestinos/bucho em cápsulas de gelatina, anúncio agora preservado no começo e no intervalo. | Sem massas, proporções, teor de gelatina/colágeno, dose, fabricação completa, tempo/T, rendimento ou carboidratos. Não receita doméstica nem composição/efeito de caldo. |
| [EN189](https://wisetraditions.libsyn.com/189-secrets-of-the-biggest-little-farm), L181–188/17:16–17:48 | Narrativa de concurso com intestinos de búfalo e capim/ervas parcialmente fermentados/digeridos; conclusão alega tecido conjuntivo, colágeno não desnaturado, probióticos e proteínas específicas do intestino. | Sem ingredientes quantificados, sanitização, método culinário completo, tempo/T, rendimento/carboidratos/variantes. Contexto histórico/publicitário, sem validação sanitária/clínica; não instrução de ingestão crua. A conclusão existe na nova versão, continuando ausente no V3 congelado. |
| [EN189](https://wisetraditions.libsyn.com/189-secrets-of-the-biggest-little-farm), L20–22/02:13–02:34 | Balm labial de sebo, nas variantes cítrica, hortelã, baunilha e sem aroma. | Cosmético sem fórmula/quantidades; não alimento ou receita. Evidência/alegação de sebo não transposta a caldo. |
| [EN193](https://wisetraditions.libsyn.com/193-rfk-jr-speaks-out), L142–143/13:42–13:46 | Remissão institucional a artigos/vídeos de caldo de ossos e fermentados. | Sem animal/cortes/ossos quantificados, água/complementos, método, tempo/T, rendimento, carboidratos ou variantes. Conteúdo dos destinos não lido por remissão. Nenhum anúncio de cápsulas/cartilagem/gelatina nesse corpo. |

| Fonte | Conteúdo principal / negativo temático |
|---|---|
| [EN189](https://wisetraditions.libsyn.com/189-secrets-of-the-biggest-little-farm) | Agricultura regenerativa, filme, compra local/compostagem e coexistência de dietas; sem preparo temático principal. Análise de ovos ao longo de **cinco anos**, com aumento alegado de **três a cinco vezes** em nutrientes, não apresenta protocolo/dados e não mede caldo. Couro/corpo e solo/microbioma são analogias, não ingredientes. Ervas/tomates em vasos e alimentos da produção são adjacentes, medidas de receitas não extraídas. |
| [EN193](https://wisetraditions.libsyn.com/193-rfk-jr-speaks-out) | Entrevista de advocacia/litígio; sem receita temática principal. Caça/pesca na biografia não especificam preparo. Estatísticas/leis/efeitos vacinais são alegações não verificadas, sem recomendação médica desta revisão. Conferência, recursos e organização/litígio promovidos, sem transferência de leitura aos destinos. |

### Comparação focal de versões

| Fonte / faixa V3 | Faixa da nova versão | Diferença observada e alcance |
|---|---|---|
| EN189, L15/01:52→L16/03:56 | L18–38/01:52–03:56 | Novo texto conserva desafios da introdução, anúncios iniciais, acolhimento e início da história do cão, antes ausentes entre marcas no V3. Não amplia por inferência o conteúdo do V3. |
| EN189, L154/17:39→L155/18:08 | L186–191/17:39–18:08 | Novo conserva final da narrativa e conclusão do anúncio de colágeno/probióticos. Publicidade, sem fórmula/medição. |
| EN189, L157/18:24→L158/19:40 | L194–207/18:23–19:40 | Novo conserva contexto da experiência e propósito do filme; nenhuma receita nova. |
| EN189, L195/24:35→L196/25:06 | L252–256/24:36–25:06 | Novo conserva conclusão sobre solo e futuras gerações; sem método culinário. |
| EN193, L145–158/14:19–15:44 | L148–161/14:20–15:49 | Novo conserva sequência mais compreensível de monopólio/eficácia e amostras/anticorpos na fraude alegada pelo entrevistado. Não verifica fatos jurídicos ou científicos. Persistem termos corrompidos. |
| EN193, L169–177/17:14–18:12 | L174–181/17:08–18:10 | Novo conserva negação na opinião inicial atribuída ao perito e posterior mudança de posição alegada; diferença semântica material. Melhor transcrição não comprova nenhuma relação causal ou versão dos fatos. |
| EN193, L178–179/18:16–18:19 | L182–186/18:16–18:23 | Novo conserva encerramento por tempo e agradecimento, onde V3 estava desconexo. |

A nova versão de EN189 mantém repetições/regressões e nomes incertos. A de EN193 ainda contém sigla, nomes e termos biomédicos deformados, além de troca de palavra em referência ao perito. Não houve correção silenciosa por hipótese ou fusão de variantes. A leitura inclui todos os finais e avisos, mas metadados/blocos concluídos não provam ausência de omissão acústica. O inventário diferencia provas de cada versão dos mesmos GUIDs.

[Lote20c anterior ao reparo](wapf-audio-en20c-leituras.md) · [Conciliação de áudio](wapf-audio-leituras426.md)
