# MASTERCLASS — Construindo um Time de Analistas de IA (Sistema Multiagente do Zero)

## Prompt-1 — Preparar o ambiente (Docker + CLAUDE.md)

Quero montar um projeto de análise de dados com IA, e eu NÃO programo. Vamos preparar o ambiente do zero, de forma reproduzível.

1. Clone a base de dados deste repositório para uma pasta "dados/" do projeto:
   https://github.com/guilhermeonrails/ai-data-strategy
   Os arquivos relevantes são: marketing.csv, vendas.xlsx, navegacao.json, crm.sqlite e marketing_dezembro.csv.

2. Crie um ambiente isolado com Docker, usando a imagem oficial python:3.14. Toda a execução (instalar bibliotecas e rodar os scripts) deve acontecer DENTRO do container — nada instalado direto na minha máquina além do próprio Docker. Configure um docker-compose para eu subir o ambiente com um comando só.

3. Gere um arquivo CLAUDE.md na raiz descrevendo: o objetivo do projeto (analisar as bases da NexTech para responder perguntas de negócio), a estrutura de pastas, como rodar tudo via Docker, e as regras de ouro (ex.: nunca escrever segredos no código; toda análise precisa citar de qual base saiu).

Não analise os dados ainda. Primeiro me mostre o ambiente montado e os comandos exatos que eu rodo pra subir o container.

---

## Prompt-2 — Diagnóstico das bases (ler sem alterar)

Dentro do container, escreva um script de diagnóstico que LEIA cada uma das bases no formato original, sem alterar nada:
- vendas.xlsx (Excel)
- marketing.csv e marketing_dezembro.csv (CSV)
- navegacao.json (JSON)
- crm.sqlite (SQLite)

Para cada base, me devolva um relatório em linguagem simples (eu não programo) contendo:
1. O que essa base parece representar e quantas linhas/registros tem.
2. As colunas/campos disponíveis e o que cada um provavelmente significa.
3. Os PROBLEMAS de qualidade que você encontrar: formatos de data diferentes, valores de canal/plataforma escritos de formas divergentes (ex.: "Instagram" vs "instagram" vs "IG"), categorias duplicadas, campos vazios ou valores estranhos.
4. Quais campos podem servir de "chave" para cruzar uma base com a outra mais tarde (ex.: id de cliente, id de pedido, canal).

Apresente como um diagnóstico executivo. Ainda não limpe nem altere nada — eu quero primeiro ENTENDER a bagunça.

---

## Prompt-3 — Projetar a arquitetura multiagente (4 agentes)

Vamos evoluir de um script único para um SISTEMA MULTIAGENTE rodando dentro do container Docker. Eu não programo, então primeiro projete a arquitetura antes de codar.

O objetivo do sistema é responder à pergunta de negócio: "Onde a NexTech está perdendo dinheiro no funil e qual canal de marketing traz cliente que realmente compra?", a partir das cinco bases.

Quero quatro agentes especializados, cada um um módulo com uma única responsabilidade, conversando em sequência (a saída de um é a entrada do próximo):
1. Agente COLETOR — lê as bases nos formatos originais (xlsx, csv, json, sqlite) e as carrega num formato único e padronizado.
2. Agente LIMPEZA — recebe os dados do Coletor e resolve as inconsistências (datas, nomes de canal divergentes, duplicatas, campos vazios), produzindo uma base confiável.
3. Agente ANALISTA — recebe a base limpa, cruza as fontes e calcula métricas e padrões ligados à pergunta de negócio.
4. Agente RELATOR — recebe a análise e escreve um relatório executivo claro.

Cada agente deve usar um modelo de linguagem via API (use a Groq, como no repositório de origem, com a chave em variável de ambiente). Para cada agente, defina: qual é a responsabilidade única dele, o que entra, o que sai, e qual o "system prompt" (a instrução de comportamento) que faz ele desempenhar bem esse papel.

Me apresente esse desenho em linguagem de negócio, com um diagrama simples do fluxo. NÃO escreva o código ainda — quero aprovar a arquitetura primeiro.

---

## Prompt-4 — Construir e orquestrar o pipeline

Arquitetura aprovada. Agora construa o sistema multiagente completo dentro do container Docker, com um orquestrador que rode os quatro agentes em sequência (pipeline): Coletor → Limpeza → Analista → Relator.

Requisitos:
- Cada agente é um módulo separado, com seu próprio system prompt, recebendo a saída do agente anterior.
- COLETOR: carrega marketing.csv, marketing_dezembro.csv, vendas.xlsx, navegacao.json e crm.sqlite num formato único.
- LIMPEZA: aplica as correções que diagnosticamos (padronizar datas para um formato único; unificar nomes de canal divergentes em categorias canônicas; remover duplicatas; tratar campos vazios) e registra um log do que mudou.
- ANALISTA: cruza marketing + vendas + navegação + CRM para medir o funil e a performance por canal, e identifica onde há perda de receita e qual canal converte melhor.
- RELATOR: gera um relatório executivo a partir da análise.
- O orquestrador deve, ao final, imprimir um resumo de cada etapa (quantos registros entraram, o que a Limpeza corrigiu, quais foram os principais achados).

Use a Groq como modelo dos agentes, com a chave em variável de ambiente (.env). Crie todos os arquivos necessários, explique em uma frase o que cada arquivo faz, e me diga o comando exato para rodar o pipeline inteiro dentro do container.

---

## Prompt-5 — Entregável + Guardrails (qualidade, privacidade, custo)

Vamos transformar a saída do pipeline em um RELATÓRIO EXECUTIVO automático e blindar o sistema antes de eu confiar nele.

1. ENTREGÁVEL: o Agente RELATOR deve gerar um relatório executivo da NexTech contendo:
   - Um resumo de 5 linhas para a diretoria (o "se você só ler isto").
   - Os principais números do funil e da performance por canal, com gráficos salvos como imagem.
   - Onde está havendo perda de receita e qual canal traz o cliente que mais compra.
   - 3 recomendações acionáveis.
   - Comparação das campanhas de novembro com as de dezembro (marketing.csv vs marketing_dezembro.csv).
   Salve o resultado como um dashboard/relatório em HTML que eu possa abrir no navegador.

2. QUALIDADE (anti-alucinação): toda afirmação numérica do relatório deve vir de um cálculo real sobre os dados, e o Analista deve registrar de qual base cada número saiu. Se um dado não existir, o agente escreve "não disponível" — nunca inventa.

3. PRIVACIDADE: nenhum dado pessoal de cliente do crm.sqlite (nome, e-mail, telefone) pode aparecer no relatório nem em logs; trabalhe sempre com dados agregados. Garanta que a chave de API fique só no .env e nunca no código.

4. CUSTO: ao final, mostre uma estimativa de quantas chamadas de IA o pipeline fez e sugira onde dá pra economizar.

Registre essas quatro regras como permanentes no CLAUDE.md do projeto.
