<p align="center">
  <img src="1795843666204.gif" alt="Dashboard de Gestão de Recursos Humanos — Projeto DIO + Santander" title="Dashboard de Gestão de Recursos Humanos — Projeto DIO + Santander" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-AI%20Engineer-success?style=for-the-badge&logo=git" alt="Status">
  <img src="https://img.shields.io/badge/Qualidade-ISO%209001-blue?style=for-the-badge&logo=checkmarx&logoColor=white" alt="ISO 9001">
  <img src="https://img.shields.io/badge/Governança-Indústria%204.0-orange?style=for-the-badge&logo=databricks&logoColor=white" alt="Indústria 4.0">
  <img src="https://img.shields.io/badge/Python-%20AI-yellow?style=for-the-badge&logo=python&logoColor=white" alt="Python & IA">
  <img src="https://img.shields.io/badge/Lean%20Six%20Sigma-Green%20Belt-purple?style=for-the-badge&logo=ercot&logoColor=white" alt="Lean Six Sigma">
</p>

# Dashboard de Gestão de RH (Power BI) desenvolvido com apoio da plataforma IBM Bob — inclui documentação da jornada técnica e resolução de desafios de ambiente.

> **AI Engineer | Especialista em Governança 4.0 e Qualidade | Engenheiro Químico**  
> [Mauá, SP](mailto:ornelas.tozato@gmail.com) | [LinkedIn](https://www.linkedin.com/in/rafaeltozato81) | [GitHub](https://github.com/Rafael-TOZATO) | [Portfólio PWA](https://tozato-dev-hub.vercel.app) | [Medium](https://medium.com/@ornelas.tozato)

![Branch Protection](https://img.shields.io/badge/branch%20protection-active-success)

Projeto desenvolvido em Power BI no contexto do desafio da DIO em parceria com o Santander.

O projeto tem como objetivo transformar dados estruturados de Recursos Humanos em indicadores e análises visuais para apoio à tomada de decisão.

## 🛠️ Jornada de Desenvolvimento e Configuração do Ambiente

Este repositório documenta não apenas a entrega técnica do painel, mas também a resolução autônoma de desafios de infraestrutura e versionamento:

**Organização Inicial:** Estruturação local dos diretórios e artefatos do projeto em pastas para garantir a integridade dos arquivos.

**Adaptação de Ferramentas:** Utilização do editor integrado IBM Bob para conduzir a estruturação do código e dos fluxos de trabalho.

**Superação de Barreiras de Permissão:** Identificação de restrições de escrita no sistema de arquivos e ajuste de permissões para desbloquear a edição direta do arquivo de documentação (`README.md`).

**Instalação e Configuração de Controle de Versão:**

Instalação autônoma do utilitário Git for Windows, configuração de identidade de usuário e e-mail via terminal integrado, realização de commits e publicação estruturada diretamente para o GitHub.

## Objetivo

Desenvolver um dashboard de Gestão de Recursos Humanos utilizando Power BI, contemplando tratamento, modelagem, relacionamento e análise dos dados.

O projeto demonstra a aplicação prática de conceitos de Business Intelligence, modelagem de dados, Power Query, DAX e visualização de informações.

## Fontes de Dados

Os dados utilizados no projeto foram estruturados em um banco de dados MySQL, montado localmente com apoio do XAMPP e do phpMyAdmin, contendo as tabelas Employee, Department, Department Locations, Project, Works e Dependent.

O Power BI Desktop foi conectado a essa base para realizar a extração, o tratamento via Power Query e a modelagem dos dados que compõem o dashboard.

## Dashboard

O dashboard foi desenvolvido em página única, com foco em uma apresentação objetiva dos principais indicadores de Recursos Humanos.

### Indicadores apresentados

| Indicador | Resultado |
|---|---:|
| Total de empregados | 8 |
| Total de departamentos | 3 |
| Total de projetos | 6 |
| Total de dependentes | 7 |
| Total de horas trabalhadas | 2 mil |

### Análises desenvolvidas

- Empregados por departamento
- Horas trabalhadas por projeto
- Dependentes por empregado
- Salário por departamento e sexo

## Modelo de Dados

O projeto utiliza um modelo relacional estruturado a partir de tabelas de Recursos Humanos.

Entre as entidades utilizadas estão:

- Employee
- Department
- Department Locations
- Project
- Works
- Dependent

Entre os principais relacionamentos utilizados estão:

- Employee → Works
- Department → Employee
- Department → Department Locations
- Project → Works
- Employee → Dependent

A configuração dos relacionamentos foi feita no modelo do Power BI, permitindo a integração das informações e a construção das análises.

## Tratamento dos dados

O tratamento dos dados foi realizado utilizando o Power Query.

Foram executadas etapas como:

- verificação das estruturas das tabelas;
- definição dos tipos de dados;
- conversão de campos numéricos;
- configuração de campos de texto;
- configuração de campos de data;
- verificação de identificadores;
- preparação das tabelas para o modelo;
- validação dos relacionamentos;
- aplicação das alterações no modelo.

## Visualizações

### Empregados por Departamento

Apresenta a distribuição dos empregados entre os departamentos da organização.

### Horas Trabalhadas por Projeto

Apresenta a quantidade de horas registradas para cada projeto.

### Dependentes por Empregado

Apresenta a distribuição dos dependentes associados aos empregados.

### Salário por Departamento e Sexo

Permite comparar a distribuição salarial entre departamentos e segmentos por sexo.

## Tecnologias e ferramentas

- Power BI Desktop
- Power Query
- DAX
- MySQL
- XAMPP
- phpMyAdmin
- Excel
- GitHub

## Contexto do projeto

Projeto desenvolvido como parte de uma atividade prática da plataforma DIO, em parceria com o Santander.

A atividade teve como foco o desenvolvimento de uma solução de análise de dados utilizando Power BI, envolvendo preparação dos dados, modelagem, relacionamentos, indicadores e visualização.

## Resultado

O resultado é um dashboard interativo de Gestão de Recursos Humanos, estruturado para apresentar indicadores e análises de forma objetiva, permitindo uma visão consolidada das informações disponíveis na base de dados.

O projeto também demonstra a importância da preparação e da modelagem dos dados antes da construção dos indicadores e visualizações.

## Arquivos do projeto

- `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pbix` — arquivo-fonte editável do Power BI.
- `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pdf` — versão final do dashboard para visualização.

## Como Reproduzir o Dashboard

1. Baixe o arquivo `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pbix` deste repositório.
2. Abra o arquivo com o Power BI Desktop — os dados e visualizações já estão incorporados no arquivo, permitindo visualizar e interagir com o painel sem necessidade de conexão externa.
3. Para atualizar com uma nova fonte de dados, é necessário recriar a base MySQL com a mesma estrutura de tabelas (Employee, Department, Department Locations, Project, Works, Dependent) via XAMPP/phpMyAdmin e reconfigurar a conexão no Power BI Desktop.
4. Após reconectar a fonte, use a opção "Atualizar" no Power BI Desktop para recarregar o modelo com os dados atualizados.

## 💡 Próximos Passos

- Implementação de medidas DAX avançadas para indicadores preditivos.
- Criação de documentação complementar de validação de dados (QA).

## Autor

**Rafael Ornelas Tozato**

Engenharia Química | Qualidade & P&D | Dados | Power BI

<p align="center">
  <a href="https://rafael-tozato-hub.vercel.app/"><img src="https://img.shields.io/badge/Hub_Profissional-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Hub Profissional"></a>
  <a href="https://tozato-ai-core.vercel.app/"><img src="https://img.shields.io/badge/Tozato_AI_Core-Acessar-BFDBFE?style=flat-square&logo=vercel&logoColor=1E3A8A&labelColor=EFF6FF" alt="Tozato AI Core"></a>
  <a href="Curr%C3%ADculo_Executivo_Rafael_Ornelas_Tozato.pdf"><img src="https://img.shields.io/badge/Curr%C3%ADculo_Executivo-PDF-BBF7D0?style=flat-square&logo=adobeacrobatreader&logoColor=14532D&labelColor=F0FDF4" alt="Currículo Executivo"></a>
  <a href="https://www.linkedin.com/in/rafaeltozato81"><img src="https://img.shields.io/badge/LinkedIn-Perfil-BAE6FD?style=flat-square&logo=linkedin&logoColor=0C4A6E&labelColor=F0F9FF" alt="LinkedIn"></a>
  <a href="https://github.com/Rafael-TOZATO"><img src="https://img.shields.io/badge/GitHub-Reposit%C3%B3rios-CBD5E1?style=flat-square&logo=github&logoColor=0F172A&labelColor=F8FAFC" alt="GitHub"></a>
  <br>
  <a href="https://www.agensi.io/creators/rafael-ornelas-tozato"><img src="https://img.shields.io/badge/Agensi.io-Creator-BFDBFE?style=flat-square&logoColor=1E3A8A&labelColor=EFF6FF" alt="Agensi.io"></a>
  <a href="https://medium.com/@ornelas.tozato"><img src="https://img.shields.io/badge/Medium-Artigos-E9D5FF?style=flat-square&logo=medium&logoColor=581C87&labelColor=FAF5FF" alt="Medium"></a>
  <a href="https://dev.to/rafaeltozato"><img src="https://img.shields.io/badge/DEV-Community-E2E8F0?style=flat-square&logo=devdotto&logoColor=1E293B&labelColor=F8FAFC" alt="DEV Community"></a>
  <a href="https://learn.microsoft.com/pt-br/users/rafaelornelastozato-2209"><img src="https://img.shields.io/badge/Microsoft_Learn-Transcript-E0F2FE?style=flat-square&logo=microsoft&logoColor=0369A1&labelColor=F0F9FF" alt="Microsoft Learn"></a>
  <a href="mailto:ornelas.tozato@gmail.com"><img src="https://img.shields.io/badge/E--mail-Contato-FECDD3?style=flat-square&logo=gmail&logoColor=881337&labelColor=FFF1F2" alt="E-mail"></a>
</p>
