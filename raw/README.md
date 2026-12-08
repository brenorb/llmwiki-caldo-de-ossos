# Fontes brutas

Esta camada reúne registros de acesso e links para as fontes externas. Os registros são metadados de localização, incluindo o nível de acesso quando relevante. A interpretação editorial fica nas [notas de fonte](../index.md).

As cópias de trabalho e seu manifesto SHA-256 ficam no acervo local. Alguns registros trazem os hashes das versões consultadas. Ao incorporar outra versão, crie um novo registro e deixe a anterior rastreável.

Para um relato sensível cujo slug identifica menor, o registro público pode usar localizador WordPress e `requested_url_sha256`, conservando a URL exata somente no acervo privado. Nessa situação, concilie pela chave SHA256, não conte o localizador alternativo como nova URL e não reconstrua nomes a partir de outros campos. O registro indica a omissão explicitamente.

A [união849](wapf-health-negativos-provas849-2026-12-08.json) acrescenta o [B173](wapf-health-sem-hits-b173-2026-12-08.json) à união676 preservada. Use `requested_url_sha256` como chave: dois casos sensíveis têm slug omitido e localizador WPID alternativo, sem outra identidade contada. Os originais/ledger privados não devem ser copiados para este repositório.

A [união1022](wapf-health-negativos-provas1022-2026-12-08.json) fecha a seleção negativa fixa por igualdade exata com os URLs de `term_count==0` do catálogo1415. Acrescenta [A173](wapf-health-sem-hits-a173-2026-12-08.json) à849 preservada. Quatro URLs sensíveis têm slug omitido; use `requested_url_sha256`, sem reconstruir nomes/aliases ou somar localizadores alternativos. Escopos de main/índice/acesso permanecem explícitos.
