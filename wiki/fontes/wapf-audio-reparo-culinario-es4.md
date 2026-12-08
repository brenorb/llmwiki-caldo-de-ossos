# Reparos culinários de quatro ASRs

Foram geradas e lidas integralmente novas ASRs dos episódios 176, 177, 166 e 159, em resposta a defeitos que afetavam ingredientes, identidade de preparos e tempos. São quatro versões novas dos mesmos quatro GUIDs, sem novos episódios. As versões original_v3 e seus pacotes de leitura permanecem intactos.

Processamento local do MP3 inteiro, modelo multilíngue parakeet-redux, saída crua com marcadores, blocos de 120 segundos e sobreposição de 2 segundos. Não houve corte, limite de duração, reinício automático, escuta humana ou correção por tradução de outra edição. Melhor legibilidade da ASR não certifica a fala original. Referências a estudos, análises de nutrientes, certificações e segurança são relatos do programa; documentos primários não foram examinados neste reparo.

As quatro execuções terminaram com retorno 0; leitura de 1390 linhas, 194273 caracteres e 14 unidades contínuas, incluindo anúncios e finais. Os 16 hashes dos originais foram reconferidos; metadados, RSS, duração, comandos reais, logs, faixas, hashes e provas individuais constam no inventário privado. As versões anteriores não recebem prova transferida da nova.

| Episódio | Língua observada | Comparação textual |
|---|---|---|
| 176 | espanhol predominante | Nova versão própria, mesmo GUID. Em relação à prova original congelada, o tepache antes trazia three...six years; agora L309 informa água e três a seis dias. A nova ASR também explicita cozinhar arroz ou nixtamalizar/cozinhar milho antes de inocular em câmara e nomeia glaceado de tamarindo para lombo. O chong agora contém mesma quantidade, ainda sem base métrica clara. Isso resolve ruídos textuais materiais, sem certificar fidelidade à fala ou escuta. Não altera a classificação nem a prova da original. |
| 177 | espanhol predominante | Nova versão do mesmo GUID, sem transferência de prova. O antigo show y no passa a coji em um shoyu (L41), e a carcaça antes indeterminada torna-se atum (L44). Açúcar e álcool já aparecem no V3/L59; a nova L59 melhora a sintaxe/substratos e L69 torna legível a referência ao miso. Cabeça e lombo suíno tornam-se compreensíveis (L176–177). A referência à numeração176 continua em L202 apesar da introdução177. Caldo de ossos e óleo da lista final mantêm ruídos lexicais; não resolver estes por outra versão. Esses ganhos são comparação textual, não escuta ou garantia da fala. |
| 166 | espanhol predominante | Mesma identidade e MP3, nova ASR própria. A original final trazia 15 minutes of marina, omitia razão fruta/adoçante e afirmava três anos ou mais. A nova L296–298 recupera 300g mel/1kg fruta, 15min cocção, um dedo no frasco, 15min banho-maria e DOIS anos na despensa. São divergências reais entre textos ASR, não correção silenciosa do original nem certificação por escuta. Novas frutas ainda têm ruído. A relação pressão/perda de nutrientes fica legível em L246, enquanto a formulação antiga ambígua permanece intacta. Não importar os novos parâmetros para a prova original. |
| 159 | espanhol predominante | Nova versão do mesmo GUID, lida integralmente. No bloco de sorvete, piece of salmon da original é substituído por mistura legível com pitada de sal (L245–247). A nova ASR explicita leite opcional ou creme puro (L243) e reitera miel maple como adoçante, sem apresentar mel de abelha separado; a ambiguidade original permanece em seu próprio registro. O molho mantém as três medidas explícitas. Ausência de doses do sorvete, cocção de ovos e parâmetros de congelamento não foi preenchida. Não houve escuta humana ou correção por outra edição. |

O teor dos anúncios é registrado nas provas: materiais gratuitos, membresia e desconto Salud 10/dez dólares, pedidos de seguir/compartilhar, convites finais e aviso informativo. Contatos e detalhes familiares foram retirados dos derivados. Nenhuma alegação comercial, clínica ou de conservação foi convertida em recomendação.

## Leitura, execução e revisão principal

O principal leu nota, caderno e inventário derivados completos e conferiu51arquivos congelados,16hashes originais, quatro comandos/retornos, sequências de geração e todos os14payloads/faixas de leitura. Revisou no novoASR os focais da geleia/pH, sorvete/molho, tepache/coji e shoyu/atum/vinagre. Não releu os quatro textos novos inteiros nem ouviu as gravações. [Prova por versão](../../raw/wapf-audio-reparo-culinario-es4-2026-12-08.json)

```sh
fscript <MP3-inteiro> <novo-TXT> --text --raw --local --model parakeet-redux --device auto --chunk 120 --overlap 2
```

Modelo público de comando com caminhos substituídos; flags/preset são os reais. Retornos0, sem início/fim ou corte por duração:EP17627/27,EP17730/30,EP16623/23,EP15925/25blocos. Os limites internos exatos dos blocos não foram emitidos; não se reconstruíram como prova. As quatro leituras integrais do agente incluem anúncios/finais e não certificam fidelidade acústica.

## Receitas e classificação

O [caderno culinário atualizado](../temas/receitas-wapf-reparo-culinario-es4.md) preserva todas as medidas, alternativas e campos ausentes. A geleia tem300g de mel/1kg de fruta,15min de cocção e15min de banho-maria na descrição da fonte, que agora alega dois anos de despensa. O V3 afirmava três anos ou mais e omitia a proporção. **Nenhum desses prazos/processos foi validado ou adotado como conserva segura.**

Stevia é outra preparação parcial, sem equivalência ao mel; a sobremesa nova descreve maple, sem mel de abelha separado, e leite opcional ou somente creme. Molho emulsionado tem medidas de gema/mostarda/mel, mas faltam volumes dos demais líquidos, rendimento e guarda. Propostas para reduzir carboidratos são qualitativas dawiki, não testadas, sem macros recalculados. Referências nutritivas/terapêuticas da entrevista não são ensaios examinados ou benefícios demonstrados do caldo.

## Contagem e versões preservadas

A base435 continua com140GUIDs/143versões com prova exata apósES18. Estas quatro versões se somam às duasEN189/193 e duasES161/160 fora da base: **oito versões adicionais,151versões documentadas incluindo-as e a mesma união de140GUIDs**. Não são quatro episódios novos. [Base e deltas](wapf-audio-leituras426.md) · [V3 deES176/177](wapf-audio-es15-leituras.md) · [V3 deES166/159](wapf-audio-es18-leituras.md)

## Inventário das novas versões

### Quatro novas versões

Chave de URL: SHA-256 dos bytes UTF-8 literais da URL da página, sem normalização. Todos os quatro MP3s inteiros produziram novas ASRs, integralmente lidas. O feed não determina o idioma observado.

| EP | GUID | Página/chave SHA-256 | Novo TXT SHA-256 | Linhas | Duração MP3 (s) | Blocos | Língua |
|---|---|---|---|---:|---:|---:|---|
| 176 | 56d1bec1-5764-40aa-bdb7-fbeddc77c239 | [fonte](https://sabiastradiciones.libsyn.com/176-lo-que-la-industria-de-restaurantes-practica-usualmente-y-por-qu-es-tan-problemtico-con-pablo-usobiaga-de-arca-tierra-y-baldo) / `862fbfdf3ff8f40d9dfdc4f341f9e4375646aebf91e7cb004d303cbfa6a887a6` | `790ea6d35873c8d7dff71cea788b11ea87faa87af96541d2e5d5e67fa7a7fce1` | 1–383 | 3116.971521 | 27 | espanhol predominante |
| 177 | 1f62dc71-a5dc-46bd-ae24-d99a529093fd | [fonte](https://sabiastradiciones.libsyn.com/177-el-potencial-de-la-industria-restaurantera-para-cambiar-el-sistema-alimentario-con-pablo-usobiaga-de-arca-tierra-y-baldo) / `a5c10650fb260d38329a5db846eb46d4a55aab94c7735d61174fe7915a65f31e` | `198550a4447583934ad40af7d82be44ae57a484d9b145a2e48e93788f2db03e8` | 1–402 | 3524.911854 | 30 | espanhol predominante |
| 166 | 1a5cb37e-fc67-4779-8c1a-eaf2777e411d | [fonte](https://sabiastradiciones.libsyn.com/166-introduccin-a-las-tcnicas-bromatolgicas-para-conservar-alimentos-con-flor-jurez-de-somosalvajes) / `43e8109d365837eae3dcc99ba3c8ad911da3b10847d6d1f430fe5ffb2013c36e` | `896e0f17201ce08bb7946454986fd7e2d4c140e682ff055c17e30ef6f5a1f17e` | 1–322 | 2656.479729 | 23 | espanhol predominante |
| 159 | 50c3fa88-c500-4a53-aadf-54cf2ce20bc1 | [fonte](https://sabiastradiciones.libsyn.com/159-ultraprocesados-2-con-galia-kleiman) / `67c2598f25ebb7d76c62960b1a0d0142f5200926f5b86766d2738e4a195b3bca` | `84711f1f134080c1d1527bfe166d427f36372ce6536a5eb28fad9d80a2ec6c26` | 1–283 | 2917.113583 | 25 | espanhol predominante |

A numeração falada pode divergir do catálogo; a identidade é conciliada por GUID, página, mídia e RSS. Hashes dos quatro arquivos originais e caminhos privados são mantidos somente no inventário técnico. Nenhum anexo, página vinculada ou estudo citado recebe prova de leitura por este lote.

A [revisão culinária independente](../../raw/wapf-audio-reparo-es4-revisao-2026-12-08.json) confrontou25seções e12comparações entre versões. O principal aplicou pHliteral, comparação correta de açúcar/álcool e o critério de creme sem outros ingredientes; o corpo culinário restante coincide com o derivado congelado.
