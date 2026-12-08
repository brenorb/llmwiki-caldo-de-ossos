# Reparo semântico de duas ASRs

EP155 e EP136 foram selecionados por perda concreta de relações semânticas, números sem referente e blocos ininteligíveis após leitura integral da original_v3. A decisão não decorre somente do idioma do feed. Foram processados os MP3s inteiros em parakeet-redux local, saída crua com tempos, blocos de 120 s e sobreposição de 2 s, sem cortes, limite de duração ou reinício automático. São duas novas versões dos mesmos dois GUIDs, sem novos episódios ou escuta.

As execuções terminaram com retorno 0; os novos textos foram lidos integralmente: 681 linhas, 101589 caracteres, 8 unidades contínuas. Os oito hashes originais e os arquivos do 15c congelado foram reconferidos. Melhor legibilidade não certifica fidelidade da fala, teor nutricional ou segurança de práticas. Nenhum estudo, tradução ou anexo citado recebe prova por este lote.

| EP | Língua observada | Comparação com original preservada |
|---|---|---|
| 155 | Spanish/Portuguese mixed, predominantly Spanish | Em relação à original_v3 integralmente lida e congelada, a nova recupera pergunta/resposta sobre interrupção de abastecimento e hortas da vitória (L26–54), antes frases inglesas quase sem nexo. A comparação mineral antes sem referente ganha números e alimentos (L103–108), mas são alegações não verificadas: tomate 1900 partes por milhão de ferro versus 10; depois planta ASR espinafro com mais de 700 partes versus uma ou duas, unidade não repetida claramente. O antigo fragmento bone→fertilidade agora se torna abono/orgânico em L188–200, esclarecendo que é compostagem e não osso ou caldo. Final L250–313 torna legíveis integração de gerações, aprendizado e iniciar pequeno. Há ganhos semânticos materiais, não somente troca de rótulo linguístico; não certificam a fala, os dados ou segurança. |
| 136 | Spanish/Portuguese mixed | Original_v3 congelada tinha grandes blocos em inglês sem relações claras. A nova L35–70 recupera trabalho de sementes, projeto desde1996 e instituto desde2000; L108–144 esclarece bioconstrução, formação prática de oito meses e cinco eixos de atuação. Em L215 reaparece mais de10mil alunos em28países, consistente com introduçãoL7; a original desse bloco dizia10million/28years. Isso resolve divergência textual específica, sem confirmar a contagem institucional. A nova L306–321 recupera conselho de centramento, natureza e autenticidade; não apenas rótulo linguístico. Óleo usado em veículo fica legível como energia (L166–175), sem virar comida. Nova versão dos mesmos GUID/MP3, não escuta, fidelidade certificada ou prova transferida à original. |

A versão anterior mantém sua classificação e sua prova exata; não há transferência de leitura. Anúncios, finais, repetições e ruído das novas saídas foram incluídos. Canais privados, dados familiares e caminhos locais ficam fora dos derivados. As alegações do programa são distinguidas de evidência primária examinada.

A regra de notação numérica exige preservar literalmente valores ambíguos como 3,4 e explicitar dúvida decimal/faixa/enumeração. Um adendo separado corrige normalização interpretativa anterior do EP166, sem alterar seu TXT ou pacote congelado e sem nova escuta.


## Inventário das novas versões

# Inventário das duas novas versões

Chave de URL: SHA-256 literal UTF-8, sem normalização. Mesmos GUIDs dos originais, sem escuta.

| EP | GUID | Página/chaveSHA | NovoTXT SHA-256 | Faixa | DuraçãoMP3(s) | Blocos | Língua |
|---|---|---|---|---|---:|---:|---|
| 155 | 025c0bdb-6206-45ae-a50e-efbdb3b3b3d0 | [fonte](https://sabiastradiciones.libsyn.com/155-los-mtiples-beneficios-que-nos-brinda-un-huerto-adems-de-alimentos-sanos-con-tati) / `ba3aae1407273beed9fa4f35e4232e077c4daae711b105c2ec8559b33d6c1cb9` | `a223c25efcf9694e6405b29805226c19ad318586d1d7058cc52e19b0652aace9` |1–334|3293.9095|28|Spanish/Portuguese mixed, predominantly Spanish|
| 136 | 280019c5-c73e-4fec-882a-3c1fcb9fe805 | [fonte](https://sabiastradiciones.libsyn.com/136-permacultura-y-vida-natural-desde-la-pampa-en-brasil-con-tatiana-cavaana-y-joo-rockett) / `620dcc4d8b6880e287e087fb1204946f8bbafe97e974e9790ddbbed18c957e10` | `8348ed2436ba6c4141a26409f3de1594ec94cf42715aed8cc779278ed85a051d` |1–347|3510.766009|30|Spanish/Portuguese mixed|


## Execuções e alcance

O [registro sanitizado](../../raw/wapf-audio-reparo-es155136-2026-12-08.json) preserva as flags reais, duração da mídia, retorno, blocos e hashes dos registros; os argumentos de caminho absoluto foram substituídos por função/nome/hash. O principal conferiu os comandos efetivos, logs por hash, duração ffprobe e sequências completas: **28/28 blocos** em155 e **30/30** em136, retorno0. Os MP3s tinham3293,9095 e3510,766009 segundos. Chunk120/overlap2 divide o processamento; não corta a gravação.

São duas versões adicionais dos mesmos GUIDs, com681 linhas/101.589 caracteres integralmente lidos pelo agente, sem escuta. O principal leu os derivados e comparações, sem nova íntegra dos dois ASRs. [QA independente e revisão](../../raw/wapf-audio-es15c-revisao-2026-12-08.json) · [Caderno e diferenças](../temas/receitas-wapf-reparo-es155136.md).

Com o lote15c, a base435 tem152 GUIDs/158 versões provadas; os dez reparos externos levam a168 versões ao incluí-los. Os V3 antigos permanecem com suas provas próprias e não foram corrigidos retroativamente.

## Notação numérica

# Adendo de notação numérica

A nova ASR Redux do EP166, L259, conserva literalmente `3,4`. Sem escuta ou prova adicional, isso pode ser decimal, intervalo ou enumeração: não se resolve como 3 ou 4. A síntese privada congelada anterior verbalizou esse ponto como 3 ou 4; foi uma normalização indevida. O TXT original e o pacote congelado permanecem intactos; este adendo corrige apenas a interpretação para uso posterior. O limiar 4,5 também é registro da fonte, não protocolo validado.

Fonte: versão repair_culinary_redux_raw_120s_2s_2026-12-08, TXT SHA 896e0f17201ce08bb7946454986fd7e2d4c140e682ff055c17e30ef6f5a1f17e, manifesto do pacote SHA cdbd20999932f70eaeb73f209a8913bbe4171b793f852d534b3b1fe397dd78f3. Nenhuma nova prova de escuta foi criada.

O adendo corrige uma interpretação privada anterior. A síntese pública do [reparo culinário4](../temas/receitas-wapf-reparo-culinario-es4.md) já conserva o literal3,4 e sua ambiguidade; não houve nova escuta ou novo reparo166 neste lote.
