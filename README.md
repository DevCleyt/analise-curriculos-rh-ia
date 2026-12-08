<div align="center">

# 🤖 Análise de Currículos com Inteligência Artificial

### Automação de triagem e estruturação de informações para processos seletivos de RH

![n8n](https://img.shields.io/badge/Automação-n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Google Gemini](https://img.shields.io/badge/IA-Google%20Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![Gmail](https://img.shields.io/badge/Integração-Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)
![Google Drive](https://img.shields.io/badge/Armazenamento-Google%20Drive-34A853?style=for-the-badge&logo=googledrive&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Dados-Google%20Sheets-0F9D58?style=for-the-badge&logo=googlesheets&logoColor=white)

**Projeto de automação de processos de RH | Workflow n8n + IA generativa**

</div>

---

## 📌 Visão geral

Este projeto automatiza etapas operacionais do recebimento e da triagem inicial de currículos para uma vaga de **Analista de Dados**. A solução utiliza o n8n para orquestrar integrações entre Gmail, Google Drive, Google Sheets e modelos de linguagem.

A partir do recebimento de um e-mail com anexo, o workflow envia uma confirmação, obtém o arquivo, extrai o texto do PDF, utiliza IA para interpretar o conteúdo e organiza informações profissionais em uma planilha. Em seguida, outro agente de IA prepara uma mensagem de devolutiva ao candidato.

> **Objetivo:** reduzir tarefas manuais e repetitivas no fluxo de recrutamento, padronizar a captura de informações dos currículos e facilitar a consulta dos dados pela equipe de RH.

> **Importante:** a análise gerada por IA é uma ferramenta de apoio. A decisão de avançar ou não com uma candidatura deve ser revisada e validada por uma pessoa responsável pelo processo seletivo. O workflow gera uma recomendação e uma mensagem de retorno; não deve ser tratado como mecanismo autônomo de contratação.

## 🎯 Problema de negócio

Em processos seletivos com recebimento de currículos por e-mail, parte do trabalho inicial envolve acompanhar a caixa de entrada, baixar e armazenar arquivos, localizar informações em PDFs, copiar dados para planilhas e preparar comunicações. A automação conecta essas etapas em um fluxo único e reduz atividades manuais repetitivas.

## ⚙️ Arquitetura da solução

```mermaid
flowchart TD
    A[Gmail Trigger] --> B[Confirma recebimento]
    B --> C[Marca e-mail como lido]
    C --> D[Baixa anexo]
    D --> E[Google Drive: armazena PDF]
    D --> F[Extrai texto do PDF]
    F --> G[Agente IA: interpretação inicial]
    G --> H[Information Extractor]
    H --> I[Google Sheets: registra dados]
    I --> J[Agente IA: prepara devolutiva]
    J --> K[Responde ao e-mail do candidato]
    L[Google Gemini Chat Model] -.-> G
    L -.-> H
    L -.-> J
    M[Anthropic Chat Model] -.-> G
```

### Etapas do workflow

| Etapa | Componente | Responsabilidade |
|---|---|---|
| 1 | Gmail Trigger | Monitora mensagens com anexos (`has:attachment`). |
| 2 | Reply to a message | Envia confirmação de recebimento do currículo. |
| 3 | Mark a message as read | Marca a mensagem como lida. |
| 4 | Baixar anexo | Obtém a mensagem e baixa os anexos. |
| 5 | Upload file | Envia o arquivo para uma pasta configurada no Google Drive. |
| 6 | Extrair texto do PDF | Extrai o conteúdo textual do PDF recebido. |
| 7 | AI Agent | Recebe o texto do currículo e executa a instrução de interpretação/transcrição inicial. |
| 8 | Information Extractor | Organiza os dados do candidato em atributos estruturados. |
| 9 | Append or update row in sheet | Registra ou atualiza informações na planilha, usando o nome como chave de correspondência. |
| 10 | AI Agent1 | Analisa os dados para a vaga de Analista de Dados Pleno e prepara uma devolutiva em HTML. |
| 11 | Reply to a message1 | Envia a devolutiva como resposta ao e-mail original. |

O Google Gemini está conectado aos agentes e ao extrator. O modelo Anthropic está conectado como segundo modelo do primeiro agente.

## 🧠 Dados extraídos

O nó **Information Extractor** está configurado para estruturar os seguintes campos:

| Campo | Descrição |
|---|---|
| `nome` | Nome completo do candidato (obrigatório na configuração). |
| `email` | E-mail de contato. |
| `telefone` | Telefone de contato. |
| `cidade` | Cidade/estado onde reside. |
| `formacao` | Formação acadêmica principal. |
| `anos_experiencia` | Total de anos de experiência profissional, como número. |
| `habilidades_tecnicas` | Ferramentas e tecnologias, por exemplo SQL, Python e Power BI. |
| `ultima_experiencia` | Cargo e empresa mais recentes. |
| `resumo_perfil` | Resumo do perfil em relação à vaga de Analista de Dados. |

Na configuração atual da planilha, são mapeados nome, e-mail, telefone, cidade, resumo profissional, competências e experiência profissional. Os campos de formação e anos de experiência são definidos no extrator, mas não estão mapeados na operação de gravação da planilha do workflow fornecido.

## 🧰 Tecnologias e serviços

- **n8n:** orquestração do workflow e integração entre serviços.
- **Gmail:** monitoramento de candidaturas e comunicação por e-mail.
- **Google Drive:** armazenamento dos currículos recebidos.
- **PDF Extract:** extração de texto dos documentos.
- **Google Gemini:** modelo de linguagem utilizado no processamento e na extração estruturada.
- **Anthropic Claude:** modelo conectado como alternativa/fallback no primeiro agente, conforme a configuração exportada.
- **Google Sheets:** armazenamento tabular dos dados extraídos.

## 📂 Estrutura do repositório

```text
analise-curriculos-rh-ia/
├── README.md
└── workflow-n8n-sanitizado.json
```

- `workflow-n8n-sanitizado.json`: exportação do workflow com referências de credenciais, identificadores internos e referências pessoais de Drive/Sheets removidas ou substituídas por marcadores de configuração.
- `README.md`: documentação funcional, arquitetura, configuração e cuidados de uso.

## 🚀 Como importar e configurar

1. Baixe o arquivo `workflow-n8n-sanitizado.json`.
2. No n8n, abra **Workflows** e escolha a opção de importar a partir de arquivo.
3. Selecione o JSON sanitizado.
4. Configure diretamente no n8n as credenciais OAuth/API necessárias: Gmail, Google Drive, Google Sheets, Google Gemini e Anthropic (caso mantenha o modelo conectado como fallback).
5. No nó **Upload file**, selecione a pasta de destino do Google Drive.
6. No nó **Append or update row in sheet**, selecione a planilha e a aba de destino, conferindo os nomes das colunas.
7. Revise as expressões, os modelos disponíveis e as conexões dos nós após a importação.
8. Execute testes com currículos fictícios e uma caixa de e-mail de testes antes de ativar o workflow em ambiente real.

**Atenção:** o JSON sanitizado não contém credenciais funcionais. É necessário associar as credenciais e selecionar os recursos Google no ambiente de destino. A disponibilidade dos modelos e suas versões depende da conta e dos nós instalados na instância n8n.

## 🔐 Segurança, privacidade e LGPD

Currículos contêm dados pessoais e podem conter dados pessoais sensíveis. A utilização desta automação exige controles técnicos e organizacionais adequados.

- Armazene credenciais no gerenciador do n8n; nunca insira tokens, senhas ou chaves diretamente nos nós ou no repositório.
- Restrinja o acesso à caixa de e-mail, à pasta do Drive, à planilha e à instância n8n.
- Defina finalidade, base legal, transparência, retenção e descarte dos dados conforme a LGPD e as políticas da organização.
- Evite enviar currículos reais a serviços de IA sem avaliação prévia de privacidade, segurança, contrato e configurações de tratamento de dados do fornecedor.
- Utilize dados fictícios ou anonimizados em testes e demonstrações públicas.
- Não utilize atributos protegidos ou dados sensíveis para classificar candidatos.
- Mantenha revisão humana antes de qualquer comunicação que possa afetar a candidatura ou decisão de seleção.
- Defina prazos de retenção e procedimentos para atender solicitações dos titulares.

### Sanitização aplicada nesta publicação

O arquivo foi preparado para portfólio. Foram removidos os blocos de credenciais e identificadores internos do workflow/instância; os IDs específicos da pasta do Google Drive e da planilha foram substituídos por marcadores genéricos. Também foram retirados identificadores de webhook e metadados de agrupamento interno. Não foram incluídos dados reais de candidatos nem conteúdo de e-mails.

A sanitização reduz a exposição acidental, mas não substitui uma revisão de segurança no ambiente de execução. Antes de compartilhar outra exportação, confira credenciais, URLs privadas, IDs de recursos, dados de execução e conteúdo fixado nos nós.

## ⚠️ Limitações e pontos de melhoria

A documentação corresponde ao workflow recebido. Os pontos abaixo merecem atenção antes de uma utilização operacional:

1. **Filtro de anexos:** o gatilho utiliza `has:attachment`, sem restringir explicitamente o tipo MIME a PDF. O fluxo de extração está configurado para PDF; valide tipo e extensão antes de processar.
2. **Múltiplos anexos:** o upload e o extrator estão configurados para `attachment_0`. É necessário tratar explicitamente mensagens com mais de um anexo.
3. **Chave de atualização:** a planilha utiliza `Nome` como coluna de correspondência. Nomes não são identificadores únicos; prefira um identificador de candidatura para evitar sobrescritas indevidas.
4. **Ordem das operações:** o e-mail é marcado como lido antes da conclusão do processamento. Considere tratamento de falhas, tentativas e fila de reprocessamento.
5. **Revisão humana:** a mensagem gerada pelo segundo agente pode indicar avanço ou não. Inclua aprovação humana antes do envio automático de decisões ao candidato.
6. **Critérios de avaliação:** defina critérios objetivos, relacionados à vaga e auditáveis. Não permita que o modelo infira características pessoais ou use fatores discriminatórios.
7. **Tratamento de erros:** implemente alertas e rotas de erro para falhas de Gmail, Drive, extração de PDF, provedores de IA e Sheets.
8. **Dados extraídos:** avalie mapear também `formacao` e `anos_experiencia` para a planilha, caso sejam necessários à operação.
9. **Validação de saída:** valide campos obrigatórios, formatos de e-mail/telefone e conteúdo HTML antes de persistir ou enviar mensagens.

## 💼 Aplicações práticas

- Apoio à triagem inicial de candidaturas.
- Centralização de informações profissionais em uma base consultável.
- Redução de digitação e cópia manual entre ferramentas.
- Padronização do registro de currículos.
- Preparação de comunicações operacionais com apoio de IA.

## 📈 Possíveis evoluções

- Criar formulário de candidatura com identificador único.
- Adicionar validação de tipo, tamanho e integridade dos arquivos.
- Criar fila de aprovação do RH antes de qualquer devolutiva classificatória.
- Implementar logs, métricas, alertas e tratamento de exceções.
- Registrar critérios e justificativas de forma transparente e auditável.
- Integrar um painel de acompanhamento de vagas e etapas do processo seletivo.
- Aplicar política de retenção e exclusão automatizada dos documentos.

## 👨‍💻 Autor

**Cleyton Pereira dos Santos**  
Desenvolvedor | Automação de Processos | Dados e Inteligência Artificial

- GitHub: [@DevCleyt](https://github.com/DevCleyt)
- LinkedIn: [Perfil profissional](https://www.linkedin.com/in/cleyton-pereira-santos-1b869a190/)

---

<div align="center">

**Projeto de portfólio — Automação de processos de RH com n8n e IA.**

</div>
