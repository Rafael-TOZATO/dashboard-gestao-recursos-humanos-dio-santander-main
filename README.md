
<div align="center">

<img src="1795843666204.gif" alt="Dashboard de Gestão de Recursos Humanos — DIO e Santander" title="Dashboard de Gestão de Recursos Humanos — Power BI" width="100%">

# DASHBOARD DE GESTÃO DE RECURSOS HUMANOS

### POWER BI · BUSINESS INTELLIGENCE · ANÁLISE DE DADOS

**Projeto DIO + Santander | Modelagem de Dados | Indicadores Gerenciais**

<a href="https://www.microsoft.com/pt-br/power-platform/products/power-bi"><img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=333333" alt="Power BI"></a>
<a href="https://learn.microsoft.com/pt-br/power-query/"><img src="https://img.shields.io/badge/Power_Query-0891B2?style=flat-square&logoColor=white" alt="Power Query"></a>
<a href="https://learn.microsoft.com/pt-br/dax/"><img src="https://img.shields.io/badge/DAX-8B5CF6?style=flat-square&logoColor=white" alt="DAX"></a>
<a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-0284C7?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"></a>
<a href="https://www.apachefriends.org/"><img src="https://img.shields.io/badge/XAMPP-F97316?style=flat-square&logo=xampp&logoColor=white" alt="XAMPP"></a>
<a href="https://www.phpmyadmin.net/"><img src="https://img.shields.io/badge/phpMyAdmin-7C3AED?style=flat-square&logo=phpmyadmin&logoColor=white" alt="phpMyAdmin"></a>
<a href="https://www.microsoft.com/pt-br/microsoft-365/excel"><img src="https://img.shields.io/badge/Excel-15803D?style=flat-square&logo=microsoftexcel&logoColor=white" alt="Excel"></a>
<a href="https://git-scm.com/"><img src="https://img.shields.io/badge/Git-EA580C?style=flat-square&logo=git&logoColor=white" alt="Git"></a>
<a href="https://github.com/"><img src="https://img.shields.io/badge/GitHub-334155?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
<a href="https://www.ibm.com/"><img src="https://img.shields.io/badge/IBM_Bob-2563EB?style=flat-square&logo=ibm&logoColor=white" alt="IBM Bob"></a>
<a href="https://github.com/Rafael-TOZATO/dashboard-gestao-recursos-humanos-dio-santander"><img src="https://img.shields.io/badge/Branch_Protection-Ativo-15803D?style=flat-square&logo=githubactions&logoColor=white" alt="Branch Protection"></a>

</div>

## Sobre o Projeto

Dashboard de Gestão de Recursos Humanos desenvolvido em Power BI no contexto do desafio da **Digital Innovation One — DIO, em parceria com o Santander**.

O projeto transforma dados estruturados em indicadores e visualizações gerenciais, utilizando MySQL como fonte de dados, Power Query para tratamento e modelagem relacional para integração das informações.

## Indicadores e Resultados

| Indicador | Resultado |
|---|---:|
| Empregados | **8** |
| Departamentos | **3** |
| Projetos | **6** |
| Dependentes | **7** |
| Horas trabalhadas | **2 mil** |

### Análises desenvolvidas

- Empregados por departamento.
- Horas trabalhadas por projeto.
- Dependentes por empregado.
- Salário por departamento e sexo.

## Ecossistema Tecnológico

<div align="center">

<img src="./ecossistema-neon-dados-otimizado.gif" alt="Ecossistema Neon de Dados em Ação" title="Ecossistema Neon de Dados em Ação" width="100%">

</div>

## Arquitetura e Modelagem de Dados

A base de dados foi estruturada em MySQL, com ambiente local preparado por meio do XAMPP e gerenciamento pelo phpMyAdmin.

**Entidades utilizadas:**

`Employee` · `Department` · `Department Locations` · `Project` · `Works` · `Dependent`

**Relacionamentos principais:**

- Employee → Works
- Department → Employee
- Department → Department Locations
- Project → Works
- Employee → Dependent

## Tratamento e Preparação dos Dados

O Power Query foi utilizado para preparação das informações, incluindo:

- Verificação das estruturas das tabelas.
- Definição e conversão de tipos de dados.
- Padronização de campos.
- Verificação de identificadores.
- Preparação das tabelas.
- Validação dos relacionamentos.

A modelagem no Power BI possibilitou a integração das entidades e a construção das análises.

## Jornada de Desenvolvimento

O desenvolvimento também envolveu atividades de configuração e organização do ambiente:

- Estruturação dos diretórios e artefatos.
- Utilização do IBM Bob como apoio ao desenvolvimento.
- Identificação e resolução de restrições de permissão.
- Instalação e configuração do Git for Windows.
- Configuração de identidade e e-mail no Git.
- Commits e publicação no GitHub.

## Governança e Versionamento

O repositório contempla práticas de organização e rastreabilidade:

- **Git:** controle de versão.
- **GitHub:** hospedagem e histórico de alterações.
- **Branch Protection:** proteção da branch principal.
- **Commits:** registro das modificações.

## Arquivos do Projeto

| Arquivo | Descrição |
|---|---|
| `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pbix` | Projeto editável do Power BI |
| `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pdf` | Versão para visualização |
| `1795843666204.gif` | Banner principal |
| `ecossistema-neon-dados-otimizado.gif` | Banner tecnológico animado otimizado |
| `fluxo-reproducao-power-bi.gif` | Banner animado com as cinco etapas de reprodução |

## Como Reproduzir

<div align="center">

<img src="./fluxo-reproducao-power-bi.gif" alt="Fluxo animado de reprodução do projeto Power BI em cinco etapas" title="Como Reproduzir — Fluxo de Execução Power BI" width="100%">

</div>

**Etapas do processo:**

1. Baixe o arquivo PBIX do repositório.
2. Abra no Power BI Desktop.
3. Explore os indicadores e visualizações.
4. Para atualizar os dados, recrie a estrutura MySQL com as mesmas tabelas.
5. Reconfigure a conexão, se necessário, e utilize a opção Atualizar.

O arquivo PBIX contém o modelo e as visualizações. A atualização externa depende da disponibilidade e compatibilidade da fonte de dados.

## Próximas Evoluções

- Medidas DAX avançadas.
- Novos indicadores de Recursos Humanos.
- Ampliação das análises gerenciais.
- Documentação complementar de validação de dados e QA.

## Autor

<div align="center">

# Rafael Ornelas Tozato

**Engenharia Química | Qualidade & P&D | Dados | Power BI**

<a href="https://rafael-tozato-hub.vercel.app/"><img src="https://img.shields.io/badge/Hub_Profissional-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Hub Profissional"></a>
<a href="https://tozato-ai-core.vercel.app/"><img src="https://img.shields.io/badge/Tozato_AI_Core-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Tozato AI Core"></a>
<a href="Curr%C3%ADculo_Executivo_Rafael_Ornelas_Tozato.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo_Executivo-PDF-BBF7D0?style=flat-square&logo=adobeacrobatreader&logoColor=14532D&labelColor=F0FDF4" alt="Currículo Executivo"></a>
<a href="https://www.linkedin.com/in/rafaeltozato81"><img src="https://img.shields.io/badge/LinkedIn-Perfil-BAE6FD?style=flat-square&logo=linkedin&logoColor=0C4A6E&labelColor=F0F9FF" alt="LinkedIn"></a>

</div>


## Skill: HR Analytics & Workforce Intelligence

Este repositório também disponibiliza uma especificação de habilidade para agentes de IA, voltada à análise de dados de Recursos Humanos e à construção orientada de soluções de Business Intelligence.

O arquivo [`SKILL.md`](./SKILL.md) define um fluxo de trabalho para diagnóstico de dados, preparação no Power Query, modelagem, medidas DAX, desenho de dashboards, validação e documentação. Inclui salvaguardas para privacidade de dados de RH e limites explícitos para evitar indicadores sem suporte na fonte.

A Skill utiliza este projeto como referência técnica demonstrativa. Os números apresentados no dashboard são dados da amostra do projeto e não devem ser interpretados como benchmarks corporativos.

### Uso da Skill

1. Disponibilize o arquivo `SKILL.md` ao agente compatível com o padrão aberto de Skills.
2. Forneça os arquivos ou fontes de dados que podem ser analisados.
3. Descreva a decisão de negócio e o público do dashboard.
4. Solicite o diagnóstico, a modelagem, os indicadores e o plano de validação.

A Skill orienta a análise e a implementação; a edição efetiva de arquivos PBIX depende de um ambiente compatível com Power BI Desktop.
