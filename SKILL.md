---
name: hr-analytics-workforce-intelligence
description: Analisa dados de Recursos Humanos, estrutura indicadores de força de trabalho e orienta a criação, validação e documentação de dashboards de RH com Power BI, Power Query, DAX e fontes relacionais como MySQL.
---

# HR Analytics & Workforce Intelligence

## Objetivo

Apoiar profissionais de RH, analistas de dados e gestores na transformação de dados de pessoas em análises gerenciais rastreáveis. A habilidade utiliza como referência a estrutura demonstrativa deste repositório, que integra dados relacionais de empregados, departamentos, localizações de departamentos, projetos, alocação de trabalho e dependentes, com preparação em Power Query e análise no Power BI.

A habilidade deve orientar a análise, a modelagem, a definição de indicadores, a validação e a documentação. Não deve afirmar que criou ou alterou um arquivo PBIX se não tiver efetivamente executado essa operação em um ambiente com Power BI Desktop ou ferramenta compatível.

## Quando usar

Use esta habilidade quando o usuário solicitar uma ou mais destas atividades:

- Diagnosticar uma base de dados de Recursos Humanos.
- Planejar ou revisar um modelo relacional ou dimensional para análise de pessoas.
- Preparar dados no Power Query.
- Definir medidas e indicadores em DAX.
- Analisar quadro de empregados, departamentos, projetos, dependentes, remuneração ou horas trabalhadas.
- Planejar páginas, visuais e filtros de um dashboard de RH.
- Verificar consistência, qualidade, granularidade e relacionamento dos dados.
- Documentar premissas, regras de cálculo, limitações e procedimentos de atualização.

## Dados de referência do projeto

O repositório de referência documenta estas entidades:

- `Employee`
- `Department`
- `Department Locations`
- `Project`
- `Works`
- `Dependent`

Relacionamentos documentados:

- Employee → Works
- Department → Employee
- Department → Department Locations
- Project → Works
- Employee → Dependent

O README do projeto apresenta uma amostra com 8 empregados, 3 departamentos, 6 projetos, 7 dependentes e aproximadamente 2 mil horas trabalhadas. Esses valores são indicadores da amostra demonstrativa, não metas, benchmarks ou resultados generalizáveis. Recalcule todos os números a partir dos dados efetivamente fornecidos pelo usuário.

## Fluxo de trabalho obrigatório

### 1. Entender o objetivo analítico

Identifique a decisão que o dashboard deve apoiar. Se o pedido não indicar objetivo, apresente uma estrutura inicial de análise e explicite as premissas, sem inventar políticas de RH.

Determine:
- Público-alvo: RH operacional, business partner, liderança ou diretoria.
- Período de análise.
- Unidade de análise e granularidade.
- Perguntas de negócio.
- Definições disponíveis para cada indicador.

### 2. Inspecionar os dados

Leia os arquivos e metadados fornecidos antes de propor cálculos. Identifique tabelas, colunas, tipos, chaves, datas, valores ausentes e duplicidades.

Verifique especialmente:
- Identificador único de empregado.
- Identificador de departamento.
- Identificador de projeto.
- Chaves e cardinalidade das relações.
- Datas de admissão e desligamento, quando existirem.
- Unidade de remuneração e periodicidade, quando existirem.
- Unidade de medida de horas trabalhadas.
- Possibilidade de registros históricos ou múltiplas linhas por empregado.

Não presuma que uma coluna existe apenas porque é comum em sistemas de RH. Se faltarem campos, informe o impacto analítico e solicite os dados necessários ou apresente uma alternativa explicitamente limitada.

### 3. Preparar os dados no Power Query

Proponha etapas reproduzíveis e não destrutivas:
- Definir tipos de dados corretamente.
- Padronizar nomes, categorias e valores.
- Tratar nulos com regra documentada, sem substituir automaticamente por zero.
- Identificar duplicidades segundo a chave de negócio.
- Validar integridade referencial.
- Separar fatos e dimensões quando a granularidade justificar.
- Registrar origem, transformações e premissas.

Não descarte linhas ou colunas sem justificar o impacto. Preserve uma cópia da origem sempre que o ambiente permitir.

### 4. Projetar o modelo

Escolha o modelo relacional ou dimensional conforme a finalidade e a estrutura real dos dados. Para análises temporais e multidimensionais, avalie um esquema estrela com dimensões conformadas e tabelas fato na granularidade correta.

Não crie relações muitos-para-muitos ou filtros bidirecionais por conveniência. Explique a cardinalidade, direção de filtro e risco de dupla contagem.

A tabela Employee pode se relacionar com Works e Dependent, mas a combinação direta dessas tabelas pode multiplicar linhas. Agregue cada fato na granularidade apropriada antes de combinar resultados.

### 5. Definir indicadores e medidas

Proponha somente indicadores suportados pelos campos disponíveis. Para cada medida, documente:
- Nome e objetivo.
- Fórmula ou regra de negócio.
- Campos e tabelas utilizados.
- Granularidade.
- Filtros e contexto temporal.
- Tratamento de nulos e denominadores iguais a zero.
- Limitações e interpretações permitidas.

Exemplos possíveis, quando os campos existirem:
- Total de empregados distintos.
- Empregados por departamento.
- Distribuição de empregados por categoria.
- Horas trabalhadas por projeto.
- Dependentes por empregado.
- Remuneração agregada por departamento e categoria.
- Variação de quadro entre períodos, se houver histórico temporal adequado.

Exemplo de medida DAX, somente após confirmar a chave:

```dax
Total de Empregados =
DISTINCTCOUNT ( Employee[EmployeeID] )
```

Exemplo de horas, somente se a coluna e a unidade estiverem confirmadas:

```dax
Total de Horas =
SUM ( Works[Hours] )
```

Não apresente medidas de turnover, absenteísmo, headcount histórico, custo de pessoal, diversidade ou desempenho como calculáveis sem os campos e definições necessários.

### 6. Planejar o dashboard

Organize a experiência conforme o público e as perguntas de negócio. Uma estrutura possível:

1. Visão geral: indicadores de quadro e distribuição.
2. Estrutura organizacional: empregados por departamento e localização.
3. Alocação e projetos: horas por projeto e área.
4. Perfil da força de trabalho: dependentes e atributos disponíveis.
5. Remuneração: somente quando os dados e regras estiverem disponíveis.
6. Qualidade dos dados: cobertura, nulos, duplicidades e integridade.

Escolha visuais que facilitem comparação e leitura. Evite gráficos 3D, excesso de cores, escalas truncadas sem aviso e indicadores sem definição. Inclua filtros claros e indique o período e a data de atualização.

### 7. Validar os resultados

Antes de concluir:
- Compare totais do Power BI com consultas ou agregações na origem.
- Verifique se relações não multiplicam valores.
- Teste filtros e segmentações.
- Teste períodos sem registros.
- Valide medidas em amostras manuais.
- Registre discrepâncias e limitações.
- Diferencie dado observado, cálculo derivado e estimativa.

Não declare que os dados estão corretos apenas porque o dashboard renderiza.

### 8. Documentar e entregar

Entregue, conforme solicitado:
- Diagnóstico da fonte.
- Dicionário de dados.
- Diagrama ou descrição do modelo.
- Etapas de Power Query.
- Medidas DAX comentadas.
- Especificação das páginas e visuais.
- Plano de validação.
- Instruções de atualização e conexão.
- Limitações, premissas e riscos de interpretação.

Se não puder gerar ou editar um arquivo PBIX no ambiente disponível, forneça as consultas, medidas e instruções completas, declarando claramente que o arquivo não foi alterado.

## Privacidade, ética e segurança

Dados de RH podem conter informações pessoais e sensíveis. Aplique minimização de dados e princípio do menor privilégio.

- Solicite somente os campos necessários à análise.
- Prefira dados anonimizados ou agregados para exemplos.
- Não exponha nomes, documentos, contatos, salários individuais ou outros dados pessoais em saídas públicas.
- Não infira atributos sensíveis nem recomende decisões automatizadas de contratação, demissão, promoção ou remuneração.
- Não classifique pessoas como alto ou baixo desempenho sem critérios válidos, contexto e autorização explícita.
- Não envie dados para serviços externos sem autorização e sem informar a finalidade.
- Respeite políticas internas, legislação aplicável e controles de acesso da organização.

## Limites e transparência

- O projeto de referência é demonstrativo e utiliza uma amostra pequena.
- A habilidade não substitui validação do responsável por RH, dados ou compliance.
- Indicadores dependem da qualidade, cobertura e definição dos dados.
- Não prometa conformidade legal, precisão absoluta ou resultados organizacionais.
- Não invente dados, políticas, fórmulas ou resultados.
- Diferencie sempre exemplo, hipótese, dado real e recomendação.

## Recursos deste repositório

O projeto inclui:
- `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pbix`: arquivo editável do Power BI.
- `Dashboard_Gestao_Recursos_Humanos_DIO_Santander.pdf`: versão para visualização.
- `1795843666204.gif`: banner principal.
- `ecossistema-neon-dados-otimizado.gif`: visualização do ecossistema tecnológico.
- `fluxo-reproducao-power-bi.gif`: fluxo de reprodução do projeto.

## Início rápido

Quando o usuário fornecer dados, comece identificando os arquivos, tabelas, campos, granularidade e objetivo analítico. Em seguida, apresente um diagnóstico curto e proponha o fluxo de preparação, modelagem, indicadores e validação adequado aos dados disponíveis.

Quando o usuário pedir para reproduzir o projeto de referência, oriente a abertura do PBIX no Power BI Desktop e a configuração da fonte MySQL compatível. A atualização externa depende da disponibilidade da base e da configuração correta da conexão.
