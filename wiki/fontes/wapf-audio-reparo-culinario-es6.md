# Nota de reparo — seis versões culinárias ES20e

Os defeitos de relações/ingredientes dos EP113,107,103,98,96,95 foram fixados por GUID, versão original_v3, quatro hashes, faixas e payloads antes de gerar. Não se retranscreveu por contagem, rótulo do feed ou simples falta de medidas. Cada MP3 inteiro foi processado localmente com parakeet-redux, texto/raw, chunk120 e overlap2, uma execução pesada por vez, sem cortes ou teto de duração. Os comandos/retornos reais, durações ffprobe e logs estão no raw; nenhum argv histórico do original foi inventado.

As seis novas saídas foram lidas integralmente por agente. **São seis versões adicionais dos mesmos seis GUIDs, fora da base435: zero incremento de GUID.** Original_v3 e pacote ES20e permanecem congelados. A etapa delegada não envolveu escuta nem alterou Git/wiki; a integração posterior é registrada abaixo.

O ganho central do EP113 é distinguir carne em gordura de queijo de cabeça gelificado, recuperar redução/molde/refrigeração e separar doce colombiano de pata da gelatina espanhola de leite/canela/açúcar. O EP107 recupera formas fonéticas de fruta/prato e tiesto do casabe, sem certificar botânica ou receita completa. O EP103 esclarece que fígado picado era história familiar sem receita; o novo ASR perde uma palavra do critério de aquecer manteiga que o original continha. O EP98 recupera uma alegação de detoxificação da mandioca por fermentação, sem validá-la. O EP96 recupera cocção lenta em baixa temperatura, sem número. O EP95 recupera cascas, coração/inflorescência e pseudocaule de banana, esclarecendo que leite é exsudato amargo da planta, não ingrediente animal; a nova ASR mistura português/espanhol. Nenhuma dessas melhorias certifica botânica, parâmetros ou segurança.

O [caderno](../temas/receitas-wapf-reparo-culinario-es6.md) preserva os parâmetros recuperados, variantes, açúcar/amido e lacunas, mantendo remédios/gestação/infância, abate, carne crua, conservação sem controles, cosmética, agricultura/ração em contexto crítico não operacional. Nenhum estudo primário, laudo de nutrientes/segurança ou receita externa foi examinado; relatos/publicidade/opiniões/mecanismos não se tornam teor ou eficácia demonstrados. Contatos e identidades privadas de casos/familiares/menores foram omitidos.

Consulte o [inventário](../fontes/wapf-audio-reparo-culinario-es6-inventario.md) e o [raw sanitizado](../../raw/wapf-audio-reparo-culinario-es6-2026-12-08.json) para identidade literal e prova específica. Caminhos absolutos do argv foram ocultados; flags/ordem são reais, e o hash do registro privado fixa o argv exato. Não se transferem prova ou palavra ausente de uma versão à outra.

## Execuções, comparação e limites

As seis execuções usaram `fscript <MP3> <TXT> --text --raw --local --model parakeet-redux --device auto --chunk 120 --overlap 2`: os marcadores representam caminhos ocultados; as flags mantêm a ordem executada. O raw identifica cada registro e seus hashes. Cada MP3 inteiro foi processado;120segundos é tamanho de bloco, sem teto de duração total. As seis execuções úteis tiveram retorno0 e fechamento agregado de157blocos. As mensagens individuais “transcribing chunk i/N” indicam progresso; a conclusão é sustentada por “done transcribing N chunks” e pelo retorno, sem intervalos internos inventados ou certificação da fala.

A tentativa inicial doEP113 falhou no cache antes de produzir transcrição e terminou antes da repetição bem-sucedida. Os registros preservam nomes históricos de logs; o mapa da revisão liga esses nomes aos arquivos renomeados porhash. Não houve reinício por simples timeout. Durações e cobertura por versão estão no inventário/raw.

V3 eRedux têm provas distintas: a palavra “humear” da receita de miolos está noV3 e falta noRedux; não foi transferida. O queijo de cabeça não herdou a alegação de meses sem refrigeração da carne em gordura. O leite da flor de bananeira é exsudato vegetal, não ingrediente lácteo. As duas gelatinas de pata têm ingredientes separados. Nenhuma melhora de legibilidade demonstra benefício clínico, composição, identidade botânica ou segurança.

São seis versões novas dos mesmos seisGUIDs, fora da base435. Com os vinteV3 deste lote e os dez reparos externos anteriores, o estado documentado tem192GUIDs/198versões na base e16extras,214versões ao incluí-las. As leituras integrais são deA; B/principal fizeram as revisões focais com escopos descritos na nota do lote.

[Caderno completo](../temas/receitas-wapf-reparo-culinario-es6.md) · [Nota V3 e revisão](wapf-audio-es20e-leituras.md) · [QA e mapa de logs](../../raw/wapf-audio-es20e-reparo6-revisao-2026-12-08.json)

Na revisão principal, a possível fervura do doce colombiano foi qualificada como interpretação incerta de *ir viendo* em Redux113L217. O *hirviendo* explícito deL224 pertence à gelatina espanhola; não sustenta o método da colombiana. A projeção pública registra essa precisão separadamente dos congelados e conserva a identidade doTXT.

A projeção do raw de reparo qualifica quatro folhas de método/narrativa doEP113; ingredientes e quantidades permanecem iguais. Por isso, o raw público tem hash próprio e não é byte a byte igual ao congelado. O QA identifica cada antes/depois e conserva o hash original, sem alterar a transcrição ou sua prova de leitura.
