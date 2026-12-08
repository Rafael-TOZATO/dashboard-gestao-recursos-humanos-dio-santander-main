 <div align="center">

<img src="1795843666204.gif" alt="Dashboard de Gestão de Recursos Humanos — Projeto DIO e Santander" title="Dashboard de Gestão de Recursos Humanos — Power BI" width="100%">

# DASHBOARD DE GESTÃO DE RECURSOS HUMANOS

### BUSINESS INTELLIGENCE · POWER BI · ANÁLISE DE DADOS

**Projeto DIO + Santander | Inteligência de Negócios | Modelagem de Dados**

Desenvolvimento de um dashboard interativo de Recursos Humanos utilizando Power BI, com integração a banco de dados MySQL, tratamento de dados, modelagem relacional, indicadores e visualizações para apoio à tomada de decisão.

<br>

<a href="https://www.microsoft.com/pt-br/power-platform/products/power-bi"><img src="https://img.shields.io/badge/POWER_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=333333" alt="Power BI Desktop"></a>
<a href="https://learn.microsoft.com/pt-br/power-query/"><img src="https://img.shields.io/badge/POWER_QUERY-ETL-0891B2?style=for-the-badge&logoColor=white" alt="Power Query"></a>
<a href="https://learn.microsoft.com/pt-br/dax/"><img src="https://img.shields.io/badge/DAX-Modelagem-F0ABFC?style=for-the-badge" alt="DAX"></a>

<a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-Database-0284C7?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"></a>
<a href="https://www.apachefriends.org/"><img src="https://img.shields.io/badge/XAMPP-Ambiente-EC7C23?style=for-the-badge&logo=xampp&logoColor=white" alt="XAMPP"></a>
<a href="https://www.phpmyadmin.net/"><img src="https://img.shields.io/badge/phpMyAdmin-Database_Admin-7C3AED?style=for-the-badge&logo=phpmyadmin&logoColor=white" alt="phpMyAdmin"></a>

<a href="https://www.microsoft.com/pt-br/microsoft-365/excel"><img src="https://img.shields.io/badge/EXCEL-Planilhas-15803D?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel"></a>
<a href="https://git-scm.com/"><img src="https://img.shields.io/badge/GIT-Versionamento-EA580C?style=for-the-badge&logo=git&logoColor=white" alt="Git"></a>
<a href="https://github.com/"><img src="https://img.shields.io/badge/GITHUB-Repositório-334155?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
<a href="https://www.ibm.com/"><img src="https://img.shields.io/badge/IBM_BOB-Apoio_ao_Desenvolvimento-2563EB?style=for-the-badge&logo=ibm&logoColor=white" alt="IBM Bob"></a>

<img src="https://img.shields.io/badge/BRANCH_PROTECTION-ATIVO-15803D?style=flat-square&logo=githubactions&logoColor=white" alt="Branch Protection Ativo">

</div>

## 📌 01. Visão Geral do Projeto

Projeto desenvolvido no contexto do desafio da **Digital Innovation One — DIO, em parceria com o Santander**, com foco na construção de uma solução de Business Intelligence aplicada à Gestão de Recursos Humanos.

O objetivo é transformar dados estruturados em informações gerenciais por meio de indicadores, relacionamentos e visualizações interativas.

A solução utiliza Power BI Desktop conectado a uma base de dados MySQL, com tratamento realizado no Power Query e modelagem para construção das análises.

O repositório também documenta a jornada técnica de desenvolvimento, incluindo organização dos arquivos, configuração do ambiente, utilização do IBM Bob e publicação no GitHub.

## 🎯 02. Objetivos

- Desenvolver um dashboard de Gestão de Recursos Humanos.
- Aplicar conceitos de Business Intelligence.
- Estruturar e relacionar dados provenientes de banco de dados relacional.
- Executar processos de ETL utilizando Power Query.
- Aplicar conceitos de modelagem e medidas DAX.
- Construir indicadores para análise gerencial.
- Desenvolver visualizações para interpretação dos dados.
- Documentar o processo de desenvolvimento e versionamento.

## 📊 03. Indicadores do Dashboard

<div align="center">

| Indicador | Resultado |
|:---|---:|
| Total de empregados | **8** |
| Total de departamentos | **3** |
| Total de projetos | **6** |
| Total de dependentes | **7** |
| Total de horas trabalhadas | **2 mil** |

</div>

### Análises desenvolvidas

**Empregados por Departamento**

Apresenta a distribuição dos empregados entre os departamentos da organização.

**Horas Trabalhadas por Projeto**

Apresenta a quantidade de horas registradas para cada projeto.

**Dependentes por Empregado**

Apresenta a distribuição dos dependentes associados aos empregados.

**Salário por Departamento e Sexo**

Permite comparar a distribuição salarial entre departamentos e segmentos por sexo.

## 🗄️ 04. Fontes de Dados e Banco de Dados

Os dados utilizados no projeto foram estruturados em um banco de dados MySQL, montado localmente com apoio do XAMPP e do phpMyAdmin.

A estrutura contempla as seguintes tabelas:

| Tabela | Finalidade |
|---|---|
| Employee | Cadastro de empregados |
| Department | Departamentos |
| Department Locations | Localizações dos departamentos |
| Project | Projetos |
| Works | Registros de trabalho e horas |
| Dependent | Dependentes dos empregados |

O Power BI Desktop foi conectado à base para realizar a extração, o tratamento e a modelagem das informações.

## 🔗 05. Modelagem de Dados

O projeto utiliza um modelo relacional estruturado a partir das entidades de Recursos Humanos.

**Principais relacionamentos:**

- Employee → Works
- Department → Employee
- Department → Department Locations
- Project → Works
- Employee → Dependent

A configuração dos relacionamentos foi realizada no modelo do Power BI, permitindo integrar as informações e construir as análises apresentadas no dashboard.

## ⚙️ 06. Tratamento e Preparação dos Dados

O tratamento foi realizado utilizando o **Power Query**, contemplando atividades de preparação e padronização dos dados.

**Etapas documentadas:**

- Verificação das estruturas das tabelas.
- Definição dos tipos de dados.
- Conversão de campos numéricos.
- Configuração de campos de texto.
- Configuração de campos de data.
- Verificação de identificadores.
- Preparação das tabelas para o modelo.
- Validação dos relacionamentos.
- Aplicação das alterações no modelo.

Essa etapa é fundamental para garantir consistência na estrutura das informações utilizadas nas análises.

## 📈 07. Visualizações e Análises

O dashboard foi desenvolvido em página única, com foco na apresentação objetiva dos principais indicadores de Recursos Humanos.

| Visualização | Objetivo analítico |
|---|---|
| Empregados por Departamento | Distribuição do quadro de funcionários |
| Horas Trabalhadas por Projeto | Análise da alocação de horas |
| Dependentes por Empregado | Distribuição de dependentes |
| Salário por Departamento e Sexo | Comparação da distribuição salarial |

As visualizações permitem explorar os dados sob diferentes perspectivas, contribuindo para uma interpretação consolidada das informações disponíveis.

## 🛠️ 08. Tecnologias e Ferramentas Utilizadas

<div align="center">

### BUSINESS INTELLIGENCE

<a href="https://www.microsoft.com/pt-br/power-platform/products/power-bi"><img src="https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=333333" alt="Power BI Desktop"></a>
<a href="https://learn.microsoft.com/pt-br/power-query/"><img src="https://img.shields.io/badge/Power_Query-ETL-0891B2?style=for-the-badge" alt="Power Query"></a>
<a href="https://learn.microsoft.com/pt-br/dax/"><img src="https://img.shields.io/badge/DAX-Data_Analysis-F0ABFC?style=for-the-badge" alt="DAX"></a>

### BANCO DE DADOS E PREPARAÇÃO

<a href="https://www.mysql.com/"><img src="https://img.shields.io/badge/MySQL-Database-0284C7?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"></a>
<a href="https://www.apachefriends.org/"><img src="https://img.shields.io/badge/XAMPP-Local_Server-EC7C23?style=for-the-badge&logo=xampp&logoColor=white" alt="XAMPP"></a>
<a href="https://www.phpmyadmin.net/"><img src="https://img.shields.io/badge/phpMyAdmin-Database_Admin-7C3AED?style=for-the-badge&logo=phpmyadmin&logoColor=white" alt="phpMyAdmin"></a>
<a href="https://www.microsoft.com/pt-br/microsoft-365/excel"><img src="https://img.shields.io/badge/Excel-Data_Handling-15803D?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel"></a>

### DESENVOLVIMENTO E VERSIONAMENTO

<a href="https://www.ibm.com/"><img src="https://img.shields.io/badge/IBM_Bob-Development_Assistance-2563EB?style=for-the-badge&logo=ibm&logoColor=white" alt="IBM Bob"></a>
<a href="https://git-scm.com/"><img src="https://img.shields.io/badge/Git-Version_Control-EA580C?style=for-the-badge&logo=git&logoColor=white" alt="Git"></a>
<a href="https://github.com/"><img src="https://img.shields.io/badge/GitHub-Repository-334155?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>

</div>

## 🔄 09. Jornada de Desenvolvimento e Configuração do Ambiente

Este repositório documenta não apenas a entrega técnica do painel, mas também os desafios enfrentados durante a preparação do ambiente e a publicação dos arquivos.

**Organização inicial**

Estruturação local dos diretórios e artefatos do projeto para garantir a integridade e a organização dos arquivos.

**Adaptação de ferramentas**

Utilização do editor integrado IBM Bob como apoio à estruturação do trabalho e aos fluxos de desenvolvimento.

**Resolução de permissões**

Identificação de restrições de escrita no sistema de arquivos e ajuste de permissões para permitir a edição direta do README.md.

**Configuração do controle de versão**

Instalação do Git for Windows, configuração de identidade de usuário e e-mail via terminal integrado, realização de commits e publicação estruturada no GitHub.

## 🔐 10. Governança e Rastreabilidade

A organização do projeto contempla práticas de controle de versão e proteção do repositório.

| Controle | Aplicação |
|---|---|
| Git | Histórico de alterações |
| Commits | Registro das modificações |
| GitHub | Hospedagem dos artefatos |
| Branch Protection | Proteção da branch principal |
| Documentação | Registro da jornada técnica |

A proteção de branch contribui para estabelecer critérios de controle sobre alterações e preservar a integridade do repositório.

## 📁 11. Arquivos do Projeto

| Arquivo | Descrição |
|---|---|
| `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pbix` | Arquivo-fonte editável do Power BI |
| `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pdf` | Versão do dashboard para visualização |
| `1795843666204.gif` | Banner de apresentação do projeto |
| `Ecossistema Neon de Dados em Ação.gif` | Banner animado do ecossistema tecnológico |

## 🚀 12. Como Reproduzir o Dashboard

1. Baixe o arquivo `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pbix` deste repositório.
2. Abra o arquivo utilizando o Power BI Desktop.
3. Explore os indicadores e as visualizações disponíveis no painel.
4. Para atualizar os dados com uma nova fonte, recrie a base MySQL com a mesma estrutura de tabelas utilizando XAMPP e phpMyAdmin.
5. Reconfigure a conexão no Power BI Desktop, caso necessário.
6. Utilize a opção **Atualizar** para recarregar o modelo com os dados atualizados.

O arquivo PBIX contém o modelo e as visualizações do projeto. A atualização com outra base depende da disponibilidade e compatibilidade da fonte de dados.

## 💡 13. Próximas Evoluções

- Implementação de medidas DAX avançadas.
- Desenvolvimento de indicadores adicionais de Recursos Humanos.
- Ampliação das análises gerenciais.
- Documentação complementar de validação de dados e QA.
- Evolução da estrutura de modelagem e análise.

## 👤 Autor

<div align="center">

# Rafael Ornelas Tozato

**Engenharia Química | Qualidade & P&D | Dados | Power BI**

<a href="https://rafael-tozato-hub.vercel.app/"><img src="https://img.shields.io/badge/Hub_Profissional-Acessar-DBEAFE?style=flat-square&logo=vercel&logoColor=1E40AF&labelColor=F8FAFC" alt="Hub Profissional"></a>
<a href="https://tozato-ai-core.vercel.app/"><img src="https://img.shields.io/badge/Tozato_AI_Core-Acessar-EDE9FE?style=flat-square&logo=vercel&logoColor=5B21B6&labelColor=FAF5FF" alt="Tozato AI Core"></a>
<a href="Curr%C3%ADculo_Executivo_Rafael_Ornelas_Tozato.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo_Executivo-PDF-DCFCE7?style=flat-square&logo=adobeacrobatreader&logoColor=166534&labelColor=F0FDF4" alt="Currículo Executivo"></a>
<a href="https://www.linkedin.com/in/rafaeltozato81"><img src="https://img.shields.io/badge/LinkedIn-Perfil-DBEAFE?style=flat-square&logo=linkedin&logoColor=1D4ED8&labelColor=F8FAFC" alt="LinkedIn"></a>
<a href="https://github.com/Rafael-TOZATO"><img src="https://img.shields.io/badge/GitHub-Repositórios-E2E8F0?style=flat-square&logo=github&logoColor=334155&labelColor=F8FAFC" alt="GitHub"></a>

<a href="https://www.agensi.io/creators/rafael-ornelas-tozato"><img src="https://img.shields.io/badge/Agensi.io-Creator-DBEAFE?style=flat-square&logoColor=1E40AF&labelColor=F8FAFC" alt="Agensi.io"></a>
<a href="https://medium.com/@ornelas.tozato"><img src="https://img.shields.io/badge/Medium-Artigos-E2E8F0?style=flat-square&logo=medium&logoColor=334155&labelColor=F8FAFC" alt="Medium"></a>
<a href="https://dev.to/rafaeltozato"><img src="https://img.shields.io/badge/DEV-Community-E2E8F0?style=flat-square&logo=devdotto&logoColor=334155&labelColor=F8FAFC" alt="DEV Community"></a>
<a href="https://learn.microsoft.com/pt-br/users/rafaelornelastozato-2209"><img src="https://img.shields.io/badge/Microsoft_Learn-Perfil-DBEAFE?style=flat-square&logo=microsoft&logoColor=1D4ED8&labelColor=F8FAFC" alt="Microsoft Learn"></a>
<a href="mailto:ornelas.tozato@gmail.com"><img src="https://img.shields.io/badge/E--mail-Contato-FCE7F3?style=flat-square&logo=gmail&logoColor=9D174D&labelColor=FFF7FA" alt="E-mail"></a>

<br>

**Dados transformados em informação. Informação aplicada à tomada de decisão.**

</div>

