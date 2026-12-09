# Log de Proveniência — Base cinema_orcamento_recepcao

## Resumo da Coleta
- **Total de requisições registradas:** 3468
- **Período da coleta:** 2026-09-12T23:57:54.843739+00:00 até 2026-09-13T17:22:51.173634+00:00
- **Houve ampliação na fase de Storytelling?** Não. Foi utilizada a mesma base coletada e documentada na fase de aquisição (data/raw/base_tratada.csv), tratada para modelagem em data/processed/base_modelagem.csv.
- **Log bruto completo:** disponível em docs/proveniencia.jsonl.

## Requisições por Fonte
| Fonte | Requisições |
|---|---|
| TMDB | 1472 |
| Letterboxd | 1002 |
| OMDb | 993 |
| integracao | 1 |

## Métodos Utilizados
| Fonte | Método | Requisições |
|---|---|---|
| TMDB | API GET /movie/{id} | 1400 |
| Letterboxd | SCRAPE GET | 1000 |
| OMDb | API GET | 991 |
| TMDB | API GET /discover/movie | 70 |
| TMDB | EXPANSAO_INICIO | 1 |
| TMDB | EXPANSAO_FIM | 1 |
| OMDb | COLETA_INICIO | 1 |
| OMDb | COLETA_FIM | 1 |
| Letterboxd | COLETA_INICIO | 1 |
| Letterboxd | COLETA_FIM | 1 |
| integracao | JOIN_CLEAN | 1 |

## Status HTTP
| Status | Quantidade |
|---|---|
| 200 | 3465 |
| None | 3 |
