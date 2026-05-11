# 📚 Miniguia de Estudos: Introdução à Linguagem SQL

> Caderno temático construído no **NotebookLM** com curadoria de fontes abertas, engenharia de prompts e síntese assistida por IA. Projeto desenvolvido como desafio prático da **DIO (Digital Innovation One)**.

---

## 🎯 Contexto e Objetivos

### Assunto escolhido
**Introdução à Linguagem SQL (Structured Query Language)** — fundamentos de bancos de dados relacionais, comandos DDL/DML/DCL e construção de consultas.

### Por que esse tema?
SQL é uma das habilidades técnicas mais demandadas do mercado de tecnologia. Mesmo profissionais que não atuam diretamente como DBAs (analistas de dados, devs back-end, engenheiros de software, pessoas de produto, analistas de BI) precisam dominar pelo menos o básico para extrair informação de bancos relacionais. Diferentemente de linguagens de programação que mudam de moda, **a sintaxe SQL se manteve praticamente estável desde a década de 1970**, o que torna o investimento no aprendizado especialmente duradouro.

### Objetivos de estudo
1. **Compreender** os fundamentos do modelo relacional (tabelas, tuplas, atributos, chaves primárias e estrangeiras).
2. **Dominar** os três blocos principais da linguagem: DDL (definição), DML (manipulação) e DCL (controle de acesso).
3. **Construir** consultas progressivamente mais complexas, partindo do `SELECT-FROM-WHERE` simples até `JOIN`, subconsultas, agregações e visões.
4. **Aplicar** boas práticas de restrição de integridade (`NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`) na modelagem de tabelas.
5. **Produzir** um material de revisão rápida — resumo + glossário + prompts reutilizáveis — para consultas futuras.

---

## 📖 Curadoria de Fontes

As fontes abaixo foram carregadas no NotebookLM. A escolha priorizou:
- **Diversidade de profundidade** (uma apostila acadêmica + um material vendor-neutral + um material conceitual de mercado).
- **Acessibilidade em português** (reduz fricção cognitiva no aprendizado inicial).
- **Confiabilidade da fonte** (instituição de ensino, Microsoft e IBM).

| # | Fonte | Tipo | Por que entrou na curadoria |
|---|-------|------|------------------------------|
| 1 | **Apostila "Introdução à Linguagem SQL"** — Prof. Edberto Ferneda | PDF acadêmico | Cobertura completa: do modelo relacional até DCL e sintaxe ANSI. Base teórica do caderno. |
| 2 | **Acessar SQL: conceitos básicos, vocabulário e sintaxe** — Microsoft Support | Artigo web | Explica cláusulas (`SELECT`, `FROM`, `WHERE`, `ORDER BY`, `GROUP BY`, `HAVING`, `UNION`) com a metáfora de "partes da fala", ótima para iniciantes. [Acessar](https://support.microsoft.com/pt-br/topic/acessar-sql-conceitos-b%C3%A1sicos-vocabul%C3%A1rio-e-sintaxe-444d0303-cde1-424e-9a74-e8dc3e460671) |
| 3 | **O que é SQL?** — IBM Think | Artigo web | Visão de mercado: histórico da linguagem, padrão ANSI/ISO, ecossistema de SGBDs modernos. [Acessar](https://www.ibm.com/br-pt/think/topics/structured-query-language) |

> 💡 **Dica de curadoria que aprendi na prática:** misturar uma fonte densa (apostila) com fontes mais "mastigadas" (Microsoft/IBM) ajudou o NotebookLM a produzir respostas com profundidade técnica E linguagem acessível. Quando só usei a apostila, as respostas saíram acadêmicas demais; quando só usei os artigos web, faltou rigor conceitual.

---

## 🧪 Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Aqui documento o caminho real — incluindo os erros — para extrair as melhores respostas do NotebookLM.

### Prompt 1 — Tentativa de visão geral
**Prompt inicial (ruim):**
> "Me explica SQL."

**Problema:** resposta genérica, parecida com o que qualquer LLM responderia sem fontes. O NotebookLM citou pouco as fontes carregadas.

**Prompt refinado (bom):**
> "Com base nas fontes carregadas, explique o que é SQL, qual sua origem histórica e como ela se divide (DDL, DML, DCL). Cite trechos específicos da apostila do Prof. Ferneda quando relevante."

**Resultado:** resposta estruturada citando a evolução do SEQUEL para SQL nos anos 70 (IBM System R), com referências numeradas às páginas da apostila. ✅

---

### Prompt 2 — Diferenciar conceitos próximos
**Prompt:**
> "Qual a diferença entre chave primária, chave estrangeira e a cláusula UNIQUE? Quando devo usar cada uma? Dê um exemplo prático com a tabela `funcionario` e `departamento` mencionada na apostila."

**Cicatriz:** na primeira tentativa o NotebookLM respondeu apenas com definições. Tive que **pedir explicitamente o exemplo prático** e citar as tabelas das fontes para obter código SQL útil.

**Lição aprendida:** prompts que **referenciam objetos concretos das fontes** (nomes de tabelas, exemplos de página específica) geram respostas mais aterradas e menos genéricas.

---

### Prompt 3 — Comparação cruzada entre fontes
**Prompt:**
> "Compare como a apostila do Prof. Ferneda e o artigo da Microsoft explicam a cláusula `GROUP BY`. Há divergências? Qual abordagem é mais didática para iniciantes?"

**Resultado:** o NotebookLM identificou que a Microsoft usa a analogia "partes da fala" (identificador = substantivo, operador = verbo), enquanto a apostila vai direto à sintaxe formal. Concluiu que **as abordagens são complementares**, não conflitantes. 

**Por que esse prompt vale ouro:** força o NotebookLM a *triangular* entre fontes, evidenciando seu valor real comparado a um chatbot comum.

---

### Prompt 4 — Geração de exercícios
**Prompt:**
> "Crie 5 exercícios práticos de SQL com nível de dificuldade crescente, usando o esquema banco de dados bancário da apostila (tabelas: `cliente`, `conta`, `emprestimo`, `agencia`). Para cada exercício, forneça o enunciado, a consulta SQL esperada e uma explicação curta da lógica."

**Cicatriz:** a primeira versão tinha exercícios todos no mesmo nível. Refinei pedindo **gradação explícita**: "do exercício 1 (apenas SELECT-WHERE simples) até o exercício 5 (com JOIN, subconsulta e agregação combinados)". Aí funcionou.

---

### Prompt 5 — Pedido que NÃO funcionou bem
**Prompt:**
> "Me dê todas as funções agregadas que existem no SQL moderno."

**Problema:** o NotebookLM respondeu **apenas** com as 5 funções listadas na apostila (`AVG`, `MIN`, `MAX`, `SUM`, `COUNT`). Funções modernas como `STRING_AGG`, `PERCENTILE_CONT`, funções de janela (`OVER`, `PARTITION BY`) não apareceram **porque não estavam nas fontes**.

**Lição aprendida importantíssima:** o NotebookLM é **fiel às fontes carregadas**, não inventa conteúdo além delas. Isso é uma **virtude** (confiabilidade), mas exige que a curadoria seja consciente das lacunas. Para suprir, adicionei uma observação manual no glossário sobre o que ficou de fora.

---

### 📌 Princípios de prompting que destilei do processo

1. **Referencie objetos concretos das fontes** (nomes de tabelas, capítulos, autores).
2. **Peça citações explícitas** quando quiser rastrear de onde a informação vem.
3. **Force triangulação entre fontes** ("compare", "há divergência?", "qual é mais clara?").
4. **Especifique gradação** quando pedir múltiplos itens (dificuldade crescente, do mais simples ao mais complexo).
5. **Aceite os limites do NotebookLM**: ele não navega na web nem inventa — se faltar conteúdo, melhore a curadoria, não o prompt.

---

## 📘 Miniguia de Estudo (Entrega Final)

### 1. Resumo estruturado

#### 1.1 Banco de Dados e SGBD
Banco de dados é um **conjunto organizado de informações** inter-relacionadas. Um **Sistema Gerenciador de Banco de Dados (SGBD)** é o software que faz a ponte entre o usuário e os dados físicos, oferecendo: recuperação rápida, compartilhamento entre usuários, eliminação de redundância, controle de inconsistências e regras de segurança.

Componentes principais: **hardware** (discos), **dados**, **software** (o próprio SGBD) e **usuários** (programadores de aplicação, usuários finais e o DBA — Database Administrator).

#### 1.2 Modelo Relacional
Proposto por **E. F. Codd em 1970**. Representa dados como **tabelas** (relações), compostas por **linhas** (tuplas/registros) e **colunas** (atributos/campos). Conceitos centrais:

- **Chave primária**: identifica univocamente cada linha.
- **Chave estrangeira**: referencia a chave primária de outra tabela, garantindo integridade referencial.
- **Domínio**: conjunto de valores válidos para um atributo.

Operações da álgebra relacional (base teórica do SQL): **união, interseção, diferença, produto cartesiano, seleção, projeção e junção**.

#### 1.3 As três subdivisões da SQL

| Sublinguagem | Função | Comandos principais |
|--------------|--------|---------------------|
| **DDL** (Data Definition Language) | Define a estrutura | `CREATE`, `ALTER`, `DROP` |
| **DML** (Data Manipulation Language) | Manipula os dados | `SELECT`, `INSERT`, `UPDATE`, `DELETE` |
| **DCL** (Data Control Language) | Controla acesso | `GRANT`, `REVOKE` |
| **TCL** (Transaction Control) | Controla transações | `COMMIT`, `ROLLBACK`, `SAVEPOINT` |

#### 1.4 Anatomia de um `SELECT`

```sql
SELECT  coluna1, coluna2          -- projeção (quais colunas)
FROM    tabela1, tabela2          -- produto cartesiano (de onde)
WHERE   condicao                  -- seleção (filtro de linhas)
GROUP BY coluna                   -- agrupamento
HAVING  condicao_de_grupo         -- filtro pós-agrupamento
ORDER BY coluna ASC|DESC;         -- ordenação (sempre por último)
```

Ordem **lógica** de execução (importante!): `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY`.

#### 1.5 Restrições de Integridade (DDL)

```sql
CREATE TABLE funcionario (
  matricula  DECIMAL(5)  NOT NULL PRIMARY KEY,
  nome       CHAR(30)    NOT NULL,
  rg         DECIMAL(9)  NOT NULL UNIQUE,
  sexo       CHAR(1)     CHECK (sexo IN ('M','F')),
  depto      DECIMAL(5)  REFERENCES departamento(codigo),
  cidade     VARCHAR(20) DEFAULT 'São Paulo',
  salario    DECIMAL(10,2) CHECK (salario > 350)
);
```

Cada cláusula serve a um propósito:
- `NOT NULL` → preenchimento obrigatório
- `UNIQUE` → sem duplicatas
- `PRIMARY KEY` → identificador único
- `REFERENCES` (FK) → integridade referencial
- `DEFAULT` → valor padrão
- `CHECK` → validação de domínio

#### 1.6 Operadores e padrões de uso

- **Comparação**: `=`, `<>`, `<`, `>`, `<=`, `>=`, `BETWEEN ... AND ...`
- **Lógicos**: `AND`, `OR`, `NOT`
- **Conjunto**: `IN`, `NOT IN`, `EXISTS`, `NOT EXISTS`, `ANY/SOME`, `ALL`
- **Texto**: `LIKE` com curingas `%` (qualquer subcadeia) e `_` (um caractere)
- **Combinação de resultados**: `UNION`, `UNION ALL`, `INTERSECT`, `MINUS`/`EXCEPT`
- **Agregação**: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` (combinadas com `GROUP BY`/`HAVING`)

#### 1.7 Visões (Views)
**Tabela virtual** definida por uma consulta. Não armazena dados — armazena a consulta.

```sql
CREATE VIEW clientes_sp AS
  SELECT codigo, nome FROM cliente WHERE cidade = 'São Paulo';
```

**Por que usar?**
- Simplifica consultas complexas que se repetem.
- Segurança: expõe só o que cada perfil de usuário deve ver.
- Independência: muda a tabela base sem quebrar a aplicação que consome a visão.

#### 1.8 Controle de acesso (DCL)
```sql
GRANT SELECT, INSERT ON funcionario TO usuario1;
REVOKE INSERT ON funcionario FROM usuario1;
```
Privilégios podem ser de **sistema** (criar tabelas, criar usuários) ou de **objeto** (SELECT/INSERT/UPDATE/DELETE em uma tabela específica). A cláusula `WITH GRANT OPTION` permite que quem recebeu o privilégio repasse a terceiros.

---

### 2. Glossário

| Termo | Definição |
|-------|-----------|
| **ANSI SQL** | Padrão da linguagem SQL mantido pelo American National Standards Institute. A versão ANSI 92 é a base de quase todos os SGBDs atuais. |
| **Atributo** | Coluna de uma tabela; equivalente a "campo". |
| **Cardinalidade** | Quantidade de tuplas (linhas) em uma relação. |
| **Chave estrangeira (FK)** | Atributo que aponta para a chave primária de outra tabela. Garante integridade referencial. |
| **Chave primária (PK)** | Atributo (ou combinação) que identifica univocamente cada linha de uma tabela. Não pode ser nula nem duplicada. |
| **Cláusula** | Parte componente de uma instrução SQL (ex: `WHERE` é uma cláusula do `SELECT`). |
| **DBA** | Database Administrator — profissional responsável pela administração do banco. |
| **DCL** | Data Control Language — comandos de controle de acesso (`GRANT`, `REVOKE`). |
| **DDL** | Data Definition Language — comandos de definição de estrutura (`CREATE`, `ALTER`, `DROP`). |
| **DML** | Data Manipulation Language — comandos de manipulação de dados (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). |
| **Domínio** | Conjunto de valores possíveis para um atributo (ex: domínio de "sexo" = {'M', 'F'}). |
| **Função agregada** | Função que computa um valor único a partir de um conjunto de linhas (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`). |
| **Índice** | Estrutura auxiliar que acelera a busca por valores em uma coluna. Tem custo de espaço e de manutenção em escritas. |
| **Integridade referencial** | Garantia de que toda chave estrangeira aponta para uma chave primária existente. |
| **Junção (JOIN)** | Operação que combina linhas de duas ou mais tabelas com base em uma condição. |
| **Metadados** | "Dados sobre os dados". Ficam no dicionário de dados do SGBD. |
| **Modelo relacional** | Modelo de dados proposto por E. F. Codd (1970), no qual os dados são representados como tabelas. |
| **Predicado** | Expressão lógica que retorna verdadeiro/falso, usada em cláusulas `WHERE`/`HAVING`. |
| **Projeção** | Operação que seleciona colunas específicas (corresponde ao `SELECT col1, col2`). |
| **Relação** | Termo formal para "tabela" no modelo relacional. |
| **Restrição (constraint)** | Regra aplicada a uma coluna ou tabela para garantir integridade (`NOT NULL`, `UNIQUE`, `CHECK`, `FK`, `PK`). |
| **Seleção** | Operação que filtra linhas com base em condição (corresponde ao `WHERE`). |
| **SGBD** | Sistema Gerenciador de Banco de Dados — software que gerencia o banco (Oracle, PostgreSQL, MySQL, SQL Server, etc). |
| **Subconsulta** | Consulta dentro de outra consulta, geralmente entre parênteses. |
| **Tupla** | Linha de uma tabela; equivalente a "registro". |
| **View (visão)** | Tabela virtual definida por uma consulta armazenada. |

> ⚠️ **Limitações da curadoria atual** — tópicos que NÃO foram cobertos pelas fontes e ficam como sugestão para próxima iteração: funções de janela (`OVER`, `PARTITION BY`), Common Table Expressions (`WITH ... AS`), índices compostos, tipos `JSON`, particionamento de tabelas, e nuances entre dialetos SQL (PostgreSQL vs MySQL vs SQL Server).

---

### 3. Prompts Reutilizáveis para Revisão

Cole estes prompts no NotebookLM (com as fontes carregadas) sempre que quiser revisar:

#### 🔁 Prompt de revisão rápida (5 minutos)
> "Resuma em 5 bullets o conteúdo mais importante das fontes sobre SQL, priorizando o que cai com mais frequência em entrevistas técnicas para vagas de analista de dados."

#### 🔁 Prompt de quiz autodirigido
> "Gere 10 perguntas no formato múltipla escolha (4 alternativas, indicando a correta com justificativa) cobrindo: DDL, DML, restrições de integridade, JOIN, GROUP BY e visões. Use os exemplos das tabelas das fontes sempre que possível."

#### 🔁 Prompt para esclarecer dúvida pontual
> "Considerando as fontes carregadas, explique [CONCEITO] em três níveis: (1) uma analogia para quem nunca viu SQL; (2) a definição técnica formal; (3) um exemplo de código rodável. Cite a fonte de onde tirou cada parte."

#### 🔁 Prompt para fixação por contraste
> "Qual a diferença entre [CONCEITO_A] e [CONCEITO_B]? Monte uma tabela comparando: propósito, sintaxe, quando usar, e armadilhas comuns. Use exemplos das fontes."
>
> Exemplos de pares úteis: `WHERE` vs `HAVING` · `UNION` vs `UNION ALL` · `INNER JOIN` vs `LEFT JOIN` · `DELETE` vs `DROP` vs `TRUNCATE` · `PRIMARY KEY` vs `UNIQUE`.

#### 🔁 Prompt para gerar exercícios práticos
> "Crie 3 exercícios de SQL em dificuldade crescente usando o esquema bancário das fontes (`cliente`, `conta`, `emprestimo`, `agencia`). Para cada um: enunciado em linguagem natural, query esperada, e explicação da lógica. Não me dê a resposta de imediato — primeiro só os enunciados; eu peço a resolução depois."

#### 🔁 Prompt para conectar com a vida real
> "Dê 3 cenários do dia a dia de uma empresa (RH, financeiro, marketing) em que cada uma das cláusulas a seguir seria útil: `GROUP BY`, `HAVING`, `LEFT JOIN`, `EXISTS`. Use as tabelas das fontes como base, adaptando os nomes."

#### 🔁 Prompt para entrevistas
> "Liste as 15 perguntas de SQL mais comuns em entrevistas técnicas, organizadas em: (1) conceituais, (2) de sintaxe, (3) de troubleshooting/otimização. Para cada uma, dê uma resposta-modelo de 2-3 frases baseada nas fontes."

---

## 🗂️ Estrutura sugerida do repositório

```
miniguia-estudos-notebooklm/
├── README.md                    ← este arquivo (a entrega principal)
├── fontes/
│   ├── Apostila_SQL.pdf         ← apostila do Prof. Ferneda
│   └── links.md                 ← URLs da Microsoft e IBM
├── prompts/
│   └── prompts-reutilizaveis.md ← prompts isolados para fácil cópia
└── exercicios/
    └── exercicios-resolvidos.sql ← código SQL gerado pelos prompts
```

---

## 🚀 Conclusão e próximos passos

Este projeto demonstrou que o NotebookLM não é "mais um chatbot", mas uma **ferramenta de estudo ativa** quando combinada com:
1. **Curadoria intencional** de fontes (diversidade de profundidade e linguagem).
2. **Engenharia de prompts iterativa** (prompts ruins primeiro, refinamento depois).
3. **Aceitação dos limites** da ferramenta (fidelidade às fontes = virtude, não bug).

### Próximas iterações
- [ ] Adicionar fontes sobre funções de janela e CTEs.
- [ ] Incluir um material comparativo entre dialetos SQL.
- [ ] Criar um caderno irmão sobre **modelagem dimensional** para BI.
- [ ] Gravar um vídeo curto demonstrando o fluxo de prompts.

---

## 📌 Sobre

Projeto desenvolvido como parte do desafio prático da **[DIO — Digital Innovation One](https://www.dio.me/)**.

**Autor:** *Rafael*  
**Data:** maio de 2026  
**Licença:** este material é livre para uso educacional. Os textos das fontes originais permanecem sob suas respectivas licenças.

> Se este miniguia te ajudou, deixe uma ⭐ no repositório!
