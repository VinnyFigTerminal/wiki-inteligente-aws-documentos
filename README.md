# Wiki Inteligente de Documentos Comerciais na AWS

Proposta de arquitetura para transformar três arquivos comerciais de formatos diferentes em uma base consultável por perguntas em linguagem natural. A resposta deve indicar o documento de origem, a página ou o identificador da oportunidade quando disponível.

> Este repositório apresenta **uma proposta técnica**. Nenhum serviço AWS foi implantado.

## Acervo analisado

A pasta [raw/](raw/) foi preservada como no [laboratório de referência](https://github.com/digitalinnovationone/laboratorio-wiki-aws). Ela contém uma ata PDF digital de cinco páginas, uma ata digitalizada em PNG com anotações manuscritas e um CSV de CRM com 240 registros e 19 colunas. O detalhamento das quatro Quests está em [resposta.md](resposta.md).

## Arquitetura proposta

```mermaid
flowchart LR
  A["raw/ no S3"] --> B["EventBridge + Step Functions"]
  B --> C{"Tipo de arquivo"}
  C -->|PDF digital| D["Parser de texto do Bedrock KB"]
  C -->|PNG| E["Textract + revisão"]
  C -->|CSV| F["Glue/Athena + registros por oportunidade"]
  D --> G["S3 processado + metadados"]
  E --> G
  F --> G
  G --> H["Bedrock Knowledge Bases + S3 Vectors"]
  H --> I["Bedrock RetrieveAndGenerate"]
  I --> J["API Gateway + Lambda + Cognito"]
```

**Escolhas principais:** Amazon S3 preserva originais e derivados; EventBridge e Step Functions coordenam a ingestão e registram falhas; Textract lê a imagem; Glue/Athena atende consultas estruturadas do CRM; Bedrock Knowledge Bases indexa texto e devolve trechos com citações; S3 Vectors guarda embeddings. IAM, KMS, CloudWatch e CloudTrail apoiam acesso, proteção e auditoria.

## Aprendizados

- PDF digital não precisa da mesma etapa de OCR de uma imagem.
- A anotação à mão em português requer revisão: não deve virar decisão oficial sem conferência.
- CSV precisa de consulta tabular para números exatos e de representação textual por linha para busca semântica.
- Uma resposta confiável deve poder voltar ao arquivo, página ou `oportunidade_id` que a sustentou.

## Documentação AWS consultada

- [Parsing no Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-advanced-parsing.html)
- [Textract: idiomas suportados](https://docs.aws.amazon.com/textract/latest/dg/supported-languages.html)
- [Metadados de CSV no Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-metadata.html)
- [Recuperação e citações no Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-retrieval.html)
