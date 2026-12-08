# Sabias Tradiciones: reparo integral de ES161 e ES160 com fscript

Os dois ASRs `original_v3` tinham inglês fragmentário predominante, grandes intervalos entre marcadores e frases incompletas apesar do catálogo ES. O reparo gerou **duas versões novas dos mesmos dois GUIDs**, lidas integralmente pelo agente: **663 linhas/94.298 caracteres, oito blocos de leitura**. Originais e pacoteES18 permanecem preservados; o texto novo não preenche retroativamente as lacunas dosV3. [Inventário sanitizado](../../raw/wapf-audio-reparo-es161160-2026-12-08.json)

| Fonte | GUID | Duração ffprobe | Novo texto | Execução |
|---|---|---|---|---|
| [EP161](https://sabiastradiciones.libsyn.com/160-cuidados-y-mantenimiento-de-nuestro-huerto-con-tatiana) | `c37b609a-0290-4c18-b192-f4790bcb038f` |3.143,126313s|355linhas/48.110caracteres|Retorno0,27/27blocos.|
| [EP160](https://sabiastradiciones.libsyn.com/160-qu-considerar-al-iniciar-un-huerto-con-tatiana-cavaana-y-joo-rockett-de-escuela-rama-e-instituto-de-permacultura-de-la-pampa) | `69522950-0ddb-4b84-85ff-0171e3a5d57d` |3.106,084167s|308linhas/46.188caracteres|Retorno0,27/27blocos.|

O nome da página/mídia de161 contém160. GUID, título, RSS e hash deMP3 definem a identidade conciliada; o slug não criou outro episódio. RSS52:24/51:47 e verified histórico52:23/51:46 foram preservados separadamente da duração física.

## Comando e cobertura

```sh
fscript <MP3-inteiro> <novo-TXT> --text --raw --local --model parakeet-redux --device auto --chunk 120 --overlap 2
```

Este é um **modelo público do comando**, com caminhos privados substituídos. Ferramenta, preset e flags são os efetivamente executados, conferidos pelo principal no registro literal. Foram solicitados osMP3s inteiros, sem início/fim, últimos minutos ou limite de duração. As duas execuções retornaram0; os logs contêm a sequência1–27 e a conclusão27/27 em cada uma. O primeiro erro de cache de161 ocorreu antes de qualquer bloco; a repetição autorizada só começou após confirmar o término. Nenhum processo vivo foi reiniciado por timeout de observação.

O preset multilíngue explícito foi usado localmente com variáveis de modo offline registradas. O modelo/comando histórico dosV3 **não foi reconstruído** a partir do default atual. O primeiro parser bruto contou a palavra transcribing também na conclusão; oQA e o principal verificaram linhas ancoradas para não dobrar a contagem. Não foram emitidos os intervalos internos exatos dos blocos.

Os textos novos são espanhol/português mistos, com mais continuidade; persistem erros, nomes incertos e repetições. Intervalos menores entre marcadores não provam ausência de omissões. O último timestamp inicia um segmento e não é endpoint da mídia. **Não houve escuta ou transcrição humana validada.**

## Resultado culinário e limites

Nenhuma receita quantitativa de caldo ou gelatina alimentar foi encontrada nestas duas versões. ES161 recupera armazenamento de colheitas, cebola em trança e abóbora com talo, com prazos alegados sem temperatura/umidade ou validação sanitária. O material seco das caixas de batata-doce continua lexicalmente incerto. Essas descrições não são instruções de conservação adotadas pela wiki.

O preparado de **uma parte de leite para dez de água** é descrito para plantas. Caldas, esterco/minerais, compostagem e consórcios de cultivo pertencem à agricultura; não viraram sopa, bebida, fórmula infantil, higiene alimentar ou mistura cosmética. ES160 menciona tomates/pepinos para conserva, sem composição ou processo. Anúncios/finais foram lidos integralmente; o desconto recuperado na versão nova não foi importado aoV3 antigo.

## Revisão e contagem

O principal leu nota, caderno e inventário derivados inteiros, os quatro logs novos e metadados; conferiu os45 arquivos do manifesto, oito hashes originais e todos os oito blocos/faixas de leitura dos textos novos. Não fez segunda leitura integral dos doisASRs. Os72 arquivos do pacoteES18 permanecem íntegros.

A base fixa435 continua com **140GUIDs/143versões com prova** apósES18. São agora **quatro versões adicionais fora435**, duasEN189/193 e estas duasES161/160; incluindo-as,147versões documentadas e a mesma união de140GUIDs. Não são quatro episódios novos. [Base e deltas](wapf-audio-leituras426.md) · [LoteES18](wapf-audio-es18-leituras.md) · [ReparoEN189/193](wapf-audio-reparo-en189193.md)
