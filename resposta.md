# Resposta — Wiki Inteligente de Documentos Comerciais

**Autor:** VinnyFigTerminal  
**Data:** 10/12/2026  
**Repositório:** https://github.com/VinnyFigTerminal/wiki-inteligente-aws-documentos

## Quest 1 — O Mapa dos Arquivos Perdidos

| Arquivo em `raw/` | O que foi identificado | Tratamento |
|---|---|---|
| `ata_reuniao_vendas_sa.pdf` | Cinco páginas; há texto selecionável nas cinco. Registra reunião, participantes, decisões, responsáveis e prazos. | Ler a camada de texto sem OCR e guardar referência de página. |
| `ata_resultados_vendas_novos_dados.png` | Uma página digitalizada, com tabela e anotações sobrepostas, como “conferir CRM” e “ação prioritária”. | OCR com Amazon Textract; revisão humana dos trechos manuscritos e de valores. |
| `vendas_sa_dados_ficticios_laboratorio.csv` | 240 oportunidades em 19 colunas, incluindo `oportunidade_id`, `status`, `valor_liquido_brl` e `observacao`. | Validar esquema; usar consulta tabular para métricas e registros individuais para busca textual. |

Os três arquivos estão misturados no mesmo diretório. A classificação começa por extensão, assinatura do arquivo e verificação da camada de texto, sem depender de subpastas. Nome, data, tipo, projeto/campanha, participantes, decisões, responsáveis, prazo, risco e identificador de origem são os campos prioritários. Há um ponto de qualidade a conferir: a imagem menciona resultados do “2º semestre”, embora exiba data de 15/01/2026. O sistema deve sinalizar a divergência, não corrigi-la por inferência.

## Quest 2 — O Portal de Entrada na AWS

Os arquivos originais são copiados sem modificação para um bucket Amazon S3 com versionamento, bloqueio de acesso público e criptografia AWS KMS. Cada objeto conserva nome, versão e hash; derivados são gravados em outro prefixo ou bucket. Um evento de criação do S3 passa pelo EventBridge e inicia uma máquina AWS Step Functions. O fluxo usa AWS Lambda para validar tipo e tamanho, controlar idempotência e escolher a rota:

1. **PDF digital:** o parser padrão do Amazon Bedrock Knowledge Bases lê o texto do PDF; não há chamada ao Textract para essa ata. Os trechos indexados preservam arquivo e página quando a paginação estiver disponível.
2. **PNG:** Amazon Textract `DetectDocumentText` extrai linhas, palavras e coordenadas. Uma Lambda grava o JSON bruto e o texto revisável no S3 processado. Como o reconhecimento de manuscrito pelo Textract tem limitação de idioma, as notas manuscritas em português entram numa fila de conferência humana; conteúdo incerto não vira decisão automaticamente.
3. **CSV:** AWS Glue cataloga o esquema, e Amazon Athena consulta contagens, filtros e somas com precisão. Uma Lambda cria um registro textual por `oportunidade_id` para indexação semântica, preservando a linha original como fonte. Os 19 campos permanecem disponíveis para análise estruturada.

Step Functions registra o resultado de cada etapa e aplica tentativas limitadas. Falhas persistentes vão para uma fila Amazon SQS de revisão, com alerta e métricas no CloudWatch. Reprocessamentos usam chave formada por objeto, versão e etapa para evitar duplicação.

## Quest 3 — A Relíquia dos Metadados

O texto processado usa UTF-8 e campos padronizados: `document_id`, `source_s3_uri`, `source_version`, `source_type`, `page_or_row`, `text`, `extracted_at`, `confidence` e `review_status`. A normalização corrige espaços e quebras de linha, mas preserva uma cópia fiel do texto extraído; duplicatas são detectadas por hash e não apagadas do acervo bruto.

Para atas, um modelo no Amazon Bedrock pode sugerir temas, decisões, pessoas, prazos e pendências em JSON, sempre com trecho de evidência. Valores sem evidência ficam vazios e vão à revisão. Para o CRM, identificadores, datas, status e valores vêm das colunas, sem pedir ao modelo que calcule totais.

Metadados completos e estado de revisão ficam em Amazon DynamoDB, ligados ao URI e à versão do objeto S3. Apenas campos pequenos e úteis para filtro — tipo, data, projeto/campanha, área, confidencialidade e origem — seguem junto dos trechos indexados. A classificação de acesso é validada antes da indexação e da consulta. As anotações sobrepostas do PNG exigem revisão antes de serem promovidas a fatos.

## Quest 4 — O Oráculo da Wiki Inteligente

Amazon Bedrock Knowledge Bases divide as atas em trechos que respeitam página e seção, gera embeddings com um modelo disponível na região e usa Amazon S3 Vectors para busca semântica. Cada oportunidade do CRM forma uma unidade textual curta com `oportunidade_id` como referência. Para perguntas numéricas exatas, a aplicação consulta Athena em vez de pedir estimativas ao modelo.

Uma interface interna envia a pergunta ao Amazon API Gateway. A Lambda autentica o usuário pelo Amazon Cognito, aplica filtros de confidencialidade e chama `RetrieveAndGenerate` do Bedrock. A resposta deve conter afirmações sustentadas por trechos recuperados e citações com arquivo/página ou `oportunidade_id`. O link ao original é entregue apenas se o usuário tiver permissão. Se não houver evidência suficiente, a resposta diz que a informação não foi encontrada e sugere filtros ou documentos a conferir.

IAM aplica privilégio mínimo; S3, índice e logs usam KMS. CloudTrail registra chamadas administrativas e de API; CloudWatch acompanha erros, latência e volume; AWS Budgets avisa sobre gastos. A avaliação compara perguntas de teste com fontes esperadas e verifica se as citações realmente sustentam cada resposta. Para documentos de áreas com permissões diferentes, filtros no backend ou bases separadas impedem recuperação cruzada.

## Arquitetura final e limites

`S3 bruto → EventBridge → Step Functions → rota PDF / PNG / CSV → S3 processado + DynamoDB → Bedrock Knowledge Bases + S3 Vectors → API Gateway/Lambda/Cognito → resposta citada`.

A proposta separa extração, estruturação e busca. Os riscos principais são erros de OCR, metadados inferidos incorretamente, respostas sem respaldo e custo de processamento/indexação. A primeira evolução seria ingestão automática com revisão de baixa confiança e testes periódicos de qualidade. O acervo original permanece intacto.
