# Agente Escritor - Automação de Artigos para Blog (n8n)

Workflow n8n que automatiza a criação completa de artigos de blog otimizados para SEO, desde o planejamento até a publicação no WordPress.

## Visão Geral

Este agente utiliza IA (OpenAI GPT-4o-mini) para gerar artigos completos de forma automatizada, seguindo um pipeline de produção de conteúdo com múltiplas etapas de refinamento.

## Fluxo do Pipeline

1. **Schedule Trigger** — Executa automaticamente todos os dias às 8h (com verificação de horário entre 7h e 21h).
2. **Lista de Conteúdos** — Busca o próximo artigo pendente (coluna "Criado" = "NÃO") em uma planilha do Google Sheets.
3. **Estrutura do Artigo** — Agente de IA que analisa título, palavras-chave, tom e público-alvo para criar um índice otimizado para SEO.
4. **Organizador** — Separa o índice em seções individuais (JSON).
5. **Pesquisador** — Agente de IA que escreve o conteúdo de cada seção (mínimo 300 palavras, 5+ parágrafos).
6. **Refinador** — Editor de IA que aplica E-E-A-T (Experiência, Especialização, Autoridade, Confiabilidade), adiciona estudos de caso, dados de mercado e formata em HTML.
7. **Seleção de Backlinks** — Insere 5 backlinks internos relevantes a partir de uma planilha de sitemap.
8. **Gerador de Resumo** — Cria um resumo persuasivo de 3 parágrafos para o excerpt do WordPress.
9. **Gerador de Imagem** — Gera imagem destacada via DALL-E (1024x1024, estilo natural).
10. **Formatação de Imagem** — Redimensiona para 1000x1000 em formato WebP.
11. **Publicação no WordPress** — Upload da imagem, criação do post, definição de imagem destacada, slug, meta description e Rank Math SEO.
12. **Atualizar para Concluído** — Marca o artigo como "SIM" na planilha.
13. **Desativa Fluxo** — Desativa o workflow após a execução (ou em caso de erro).

## Integrações Necessárias

| Serviço | Uso |
|---|---|
| **OpenAI API** | Geração de conteúdo (GPT-4o-mini) e imagens (DALL-E) |
| **Google Sheets** | Planilha de conteúdos pendentes e sitemap de backlinks |
| **WordPress REST API** | Publicação de posts, upload de mídia, Rank Math SEO |
| **n8n API** | Auto-desativação do workflow após execução |

## Configuração

### 1. Credenciais
Configure as seguintes credenciais no n8n:
- **OpenAI API** — Chave de API da OpenAI
- **Google Sheets OAuth2** — Conta Google com acesso à planilha
- **WordPress API** — Credenciais do WordPress (Application Password)

### 2. Planilha Google Sheets
Crie uma planilha com a aba "TÍTULOS" contendo as colunas:

| Coluna | Descrição |
|---|---|
| Título do Artigo | Título completo do artigo |
| Palavra-chave Principal | Keyword principal para SEO |
| Palavras-chave Secundárias | Keywords secundárias separadas por vírgula |
| Tom do artigo | Ex: Profissional, Informativo |
| Público-alvo | Ex: Proprietários de clínicas |
| Produto | Nome do produto a ser promovido |
| Backlink | URL de backlink adicional |
| Categoria | ID da categoria no WordPress |
| Autor | ID do autor no WordPress |
| Criado | "SIM" ou "NÃO" |

Crie também uma aba "SITEMAP" com URLs e textos âncora para backlinks internos.

### 3. Substituição de Placeholders
No arquivo `agente.json`, substitua os seguintes placeholders pelos seus valores reais:

- `[OPENAI_CREDENTIAL_ID]` / `[OPENAI_CREDENTIAL_NAME]`
- `[WORDPRESS_CREDENTIAL_ID]` / `[WORDPRESS_CREDENTIAL_NAME]`
- `[GOOGLE_SHEETS_CREDENTIAL_ID]`
- `[GOOGLE_SHEETS_DOCUMENT_ID]`
- `[YOUR_DOMAIN]` — Domínio do seu WordPress
- `[YOUR_N8N_DOMAIN]` — Domínio da sua instância n8n
- `[YOUR_N8N_API_KEY]` — API Key do n8n
- `[WORKFLOW_ID]` — ID do workflow após importação
- `[NOME_DA_EMPRESA]` — Nome da sua empresa (usado nos prompts)

### 4. Importação
Importe o arquivo `agente.json` no n8n via menu **Workflows > Import from File**.

## Requisitos

- n8n (self-hosted ou cloud)
- Conta OpenAI com acesso a GPT-4o-mini e DALL-E
- WordPress com REST API habilitada e plugin Rank Math SEO
- Google Sheets com OAuth2 configurado

## Idioma

O conteúdo é gerado em **inglês**, conforme configurado nos prompts dos agentes. Para alterar o idioma, modifique a instrução `"O conteúdo gerado deve ser em Inglês"` nos prompts de cada nó.
