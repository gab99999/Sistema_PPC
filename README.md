# PPC-UFCAT

**Gestão de Projetos Pedagógicos de Curso e de matrizes curriculares de referência.**

![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB)
![Django 6.0.7](https://img.shields.io/badge/Django-6.0.7-092E20)
![MySQL](https://img.shields.io/badge/MySQL-banco%20de%20dados-4479A1)
![django-ckeditor-5 0.2.20](https://img.shields.io/badge/django--ckeditor--5-0.2.20-blue)
![WeasyPrint 66.0](https://img.shields.io/badge/WeasyPrint-66.0-4B8BBE)

Sistema web pensado para o contexto da UFCAT, que reúne em um só fluxo a escrita dos PPCs, a estrutura curricular, as bibliografias e as matrizes de referência institucionais, com as regras de negócio validadas no servidor.

## Índice

- [Sobre o projeto](#sobre-o-projeto)
- [Destaques](#destaques)
- [Em números](#em-números)
- [Funcionalidades por módulo](#funcionalidades-por-módulo)
- [Regras de negócio implementadas](#regras-de-negócio-implementadas)
- [Arquitetura](#arquitetura)
- [Decisões técnicas e qualidade](#decisões-técnicas-e-qualidade)
- [Stack](#stack)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Como executar localmente](#como-executar-localmente)
- [Configuração e segurança](#configuração-e-segurança)
- [Comandos de gestão](#comandos-de-gestão)
- [Formato dos arquivos de importação](#formato-dos-arquivos-de-importação)
- [Testes](#testes)
- [Capturas de tela](#capturas-de-tela)
- [Roadmap](#roadmap)
- [Autoria e licença](#autoria-e-licença)

## Sobre o projeto

Um Projeto Pedagógico de Curso (PPC) é um documento extenso: reúne dezenas de seções de texto, uma estrutura curricular com períodos, pré-requisitos e cargas horárias, bibliografias por componente e o histórico de edições do curso. Na prática, isso costuma ser mantido em textos e planilhas separados, o que dificulta conferir regras, comparar edições e saber o que já foi revisado.

O PPC-UFCAT concentra esse trabalho em um sistema único. Ele valida as regras curriculares no servidor, guarda o histórico de alterações, permite reaproveitar matrizes de referência institucionais e gera o PDF do projeto.

Há dois perfis de acesso:

| Perfil | Quem é | O que acessa |
|---|---|---|
| **NDE** | Integrantes dos núcleos docentes estruturantes | Os cursos aos quais estão vinculados |
| **DAA (staff)** | Equipe institucional | Todos os cursos, painel institucional, importações, aprovações e relatórios |

## Destaques

- **Edição de PPC por seções**, com indicador de completude, revisão por seção (que fica desatualizada se o conteúdo mudar), histórico, reversão de versões e exportação em PDF.
- **Catálogo compartilhado de componentes curriculares**, com fila de aprovação para componentes criados por usuários sem perfil staff.
- **Matrizes de referência institucionais** com ciclo "aprovada / em mudança" e permissões por curso.
- **Aplicação de uma matriz de referência a um PPC**: pré-visualização, bibliografias selecionáveis, equivalências traduzidas, tudo em uma transação e sempre como cópia, nunca como vínculo vivo.
- **Equivalências entre edições** avaliadas por uma regra central (carga horária total e ACEx), com sugestão automática por ementa.
- **Importações seguras**: simulação antes de gravar, idempotência, gravação em lotes com retomada e uma tela para staff com confirmação amarrada ao arquivo simulado.
- **Regras sempre no servidor** e tolerância a dados legados inválidos: o sistema mostra alertas em vez de falhar.
- **Observabilidade**: eventos de uso e de edição, contagem de acessos por tela e relatórios em CSV.

## Em números

Contagens estáticas do código.

| Item | Quantidade |
|---|---:|
| Classes de modelo | 28 |
| Migrações | 39 |
| Rotas nomeadas | 119 |
| Templates | 96 |
| Comandos de gestão | 10 |
| Relatórios registrados | 12 |
| Testes automatizados | mais de 80 |

## Funcionalidades por módulo

### Projetos Pedagógicos de Curso

Cada PPC organiza dados gerais, seções textuais, estrutura curricular, bibliografias e apêndices. O texto é editado com CKEditor 5 em português.

- **Status e duração:** rascunho, em revisão e aprovado, com regras de duração em semestres.
- **Completude e revisão:** o sistema mostra o preenchimento de cada seção e permite confirmar sua revisão. Se o texto mudar depois da confirmação, a revisão passa a ser indicada como desatualizada.
- **Edições anteriores:** o PPC pode apontar para uma edição anterior do mesmo curso (sem ciclos) e ser duplicado.
- **Histórico e reversão:** versões anteriores podem ser consultadas e restauradas.
- **Quadro de carga horária:** consolida as cargas do PPC a partir dos vínculos curriculares e dos valores informados manualmente.
- **Exportação em PDF:** reúne os dados do projeto, a estrutura curricular e as equivalências do PPC.

<details>
<summary>Seções textuais e conteúdos condicionais</summary>

- Apresentação e exposição de motivos.
- Objetivos e princípios norteadores.
- Perfil do curso e perfil do egresso.
- Trabalho de conclusão de curso e estágio.
- Atividades complementares e integração de ensino, pesquisa e extensão.
- Avaliação do ensino-aprendizagem e do projeto de curso.
- Qualificação de docentes e técnicos.
- Requisitos legais e normativos.
- Estrutura curricular e referências.
- Informações e dinâmica de EAD, quando aplicáveis.
- Apêndices e membros do NDE.

</details>

### Componentes curriculares

O catálogo compartilhado contempla disciplinas, módulos, seminários e atividades orientadas, com carga teórica, prática, ACEx, cargas de estudante e professor e ementa.

- **Fila de aprovação:** componentes criados por usuários sem perfil staff nascem pendentes e aguardam aprovação. Quem criou acompanha os seus pendentes.
- **Uso em matrizes:** componentes pendentes podem ser usados em matrizes de referência, com um selo "Aguardando aprovação", mas nunca entram em um PPC.
- **Sugestão de componentes parecidos:** ao criar um componente em uma matriz de referência, o sistema sugere componentes semelhantes enquanto o nome é digitado (mínimo de três caracteres, até cinco sugestões). A sugestão não impede a criação e permite reaproveitar o componente existente.
- **Código único:** a validação ignora diferença de maiúsculas e espaços e só é aplicada quando o código muda, de modo que registros antigos não impedem edições.

### Matriz do PPC

A matriz de cada PPC associa componentes a períodos, natureza (obrigatória ou optativa), núcleo comum ou específico e grupos de licenciatura.

- **Pré e co-requisitos** validados dos dois lados e em todos os caminhos de edição.
- **Bibliografia por componente**, com mínimo de obras básicas e complementares distintas do catálogo da biblioteca.
- **Carga horária semanal** calculada a partir das cargas e do período letivo.
- **Fluxograma curricular** gerado a partir dos períodos e das relações entre componentes; relações legadas inválidas aparecem como alerta.

### Matrizes de referência institucionais

Matrizes de referência são modelos curriculares institucionais que servem de base para os PPCs.

- **Ciclo de estados:** cada matriz está "aprovada" ou "em mudança". Matrizes aprovadas só são alteradas pela equipe staff; matrizes em mudança também podem ser alteradas por quem tem vínculo com o curso. A leitura é aberta a qualquer usuário autenticado.
- **Edições:** é possível criar do zero, duplicar e criar uma nova edição a partir de uma matriz. Os resultados nascem em mudança e a origem permanece intacta.
- **Edição na própria tela:** vínculos de componentes editáveis na linha, movimentação por arrastar e soltar, relações de pré e co-requisito e painel de bibliografias.
- **Importação e exportação:** importação por planilha, com simulação, e exportação para Excel.
- **Equivalências entre edições:** cada par liga um item da edição nova a um item de uma edição anterior do mesmo curso.

### Aplicação de uma matriz de referência a um PPC

1. A **pré-visualização** separa componentes novos, existentes iguais e conflitos, e lista os componentes pendentes, que não são copiados e podem entrar depois, reaplicando a matriz após a aprovação.
2. As **operações de bibliografia** (adicionar, remover, substituir) aparecem selecionáveis.
3. As **equivalências** da matriz são traduzidas para o PPC, usando a cadeia de PPCs anteriores do curso. O que não pode ser aplicado é listado com o motivo.
4. A aplicação roda em **uma transação**, recalcula tudo no servidor, ignora operações obsoletas e preserva o que já existe no PPC.

O resultado é sempre uma cópia: depois de aplicada, a matriz do PPC evolui de forma independente.

### Biblioteca

O catálogo institucional de referências bibliográficas é vinculado a componentes de PPCs e de matrizes de referência.

- **Importação idempotente:** repetir o mesmo arquivo não cria obras novas. A chave de deduplicação combina título, autores, editora, cidade e ano normalizados (acentos, caixa e espaços).
- **Gravação em lotes com retomada:** se a execução for interrompida, repetir o comando continua de onde parou.
- **Simulação por padrão:** o relatório informa linhas lidas, inválidas, repetidas, já existentes e novas, e exemplos de registros unidos por diferença de acento.
- **Reconciliação:** compara bibliografias já cadastradas com o catálogo e sugere vínculos.

### Equivalências

A regra de elegibilidade é única e centralizada: o componente anterior deve ter carga horária total e carga ACEx maiores ou iguais às do novo, dentro da mesma cadeia e do mesmo curso. A ementa idêntica só serve para a sugestão automática. Pares legados que violam a regra são sinalizados na tela e na prévia, nunca apagados.

### Observabilidade e relatórios

- **Eventos de uso** (acessos, duplicações, geração de PDF, aplicação de matriz, importações) e **eventos de edição** alimentados pelo histórico.
- **Contagem diária de páginas** por usuário, hora e tela.
- **Relatórios em CSV** exclusivos para staff, com retenção configurada para eventos de acesso.
- **Edições só de formatação** no texto rico ficam no histórico, mas não contam como edição de conteúdo.

### Recursos para staff

- **Painel institucional** com indicadores de matrizes, pendências e componentes aguardando aprovação.
- **Tela de importações:** envio do arquivo, simulação e confirmação. Nos comandos com simulação, a confirmação só é liberada para o mesmo arquivo simulado (verificado por hash). Cada execução registra evento de auditoria com usuário, arquivo, hash e duração. O arquivo temporário é descartado após o uso.
- **Pendências de importação, chamados de suporte e ajuda contextual.**

### Editor de texto rico

O CKEditor 5 está configurado em português, com 16 opções de destaque: oito cores de letra sobre fundo preto e oito sobre fundo branco. Um único arquivo de estilos é usado no editor, nas telas e no PDF.

## Regras de negócio implementadas

| Regra | O que garante | Onde é validada |
|---|---|---|
| Cadeia de PPCs | O PPC anterior é do mesmo curso e a cadeia não forma ciclos | `PPC.save()` |
| Status e duração | A duração máxima sempre bloqueia; a mínima é exigida na mudança para revisão ou aprovação | `PPC.clean()` e `services/regras_matriz.py` |
| Carga horária do componente | A carga total é múltipla de 8 | `ComponenteCurricular.clean()` |
| Código do componente | Único, sem diferenciar caixa e espaços; vazio permitido; validado só quando muda | `services/codigos_componentes.py` |
| Núcleo comum | Componentes do núcleo comum são sempre obrigatórios | Modelos de vínculo curricular |
| Pré e co-requisitos | Pré-requisito em período estritamente anterior; co-requisito no mesmo período ou anterior; vale nos dois lados | Modelos de relação e `services/regras_matriz.py` |
| Bibliografia mínima | Três obras básicas e cinco complementares distintas da biblioteca; registros manuais não contam | Serviços de bibliografia em `services/` |
| Carga semanal | Carga teórica mais prática dividida por 16 semanas, sem ACEx | `services/carga_semanal.py` |
| Edições de matriz | A matriz anterior é do mesmo curso e a cadeia não forma ciclos | `MatrizReferenciaCurricular.save()` |
| Estados da matriz | Escrita só por staff (aprovada) ou por staff e vinculados (em mudança); só staff altera estado e curso | `permissions.py` e views |
| Equivalências | CH total e ACEx da anterior maiores ou iguais; mesma cadeia e curso | `services/regras_equivalencia.py` |
| Componentes pendentes | Nunca entram em um PPC, nem por aplicação de matriz nem por inclusão manual | Views de PPC e `services/aplicacao_equivalencias.py` |
| Revisão de seções | Mudança no texto invalida a revisão confirmada | `completude.py` |
| Acesso por curso | Usuários sem vínculo recebem 403, inclusive em endpoints JSON | `permissions.py` e `middleware.py` |
| Importações | Simulação não grava; confirmação exige o mesmo arquivo simulado | `services/importacoes_web.py` |

<!-- CONFIRMAR: o arquivo/nome exato das regras de bibliografia mínima, de componentes pendentes e do módulo de equivalências na aplicação; ajustar a coluna "Onde é validada" se algum nome estiver diferente. -->

## Arquitetura

### Camadas da aplicação

```mermaid
flowchart LR
    U["Usuário"] --> MW["Middleware de acesso e uso"]
    MW --> V["Views"]
    V --> T["Templates"]
    V --> S["Serviços de domínio"]
    S --> M["Modelos e ORM"]
    M --> DB[("MySQL")]
    V --> A["Eventos de auditoria"]
    S --> A
    A --> M
```

### Relações principais

```mermaid
erDiagram
    CURSO ||--o{ PPC : possui
    PPC ||--o| PPC : "edicao anterior"
    CURSO ||--o{ MATRIZ_REFERENCIA : possui
    MATRIZ_REFERENCIA ||--o| MATRIZ_REFERENCIA : "edicao anterior"
    PPC ||--o{ COMPONENTE_NA_MATRIZ : organiza
    COMPONENTE_CURRICULAR ||--o{ COMPONENTE_NA_MATRIZ : compoe
    MATRIZ_REFERENCIA ||--o{ COMPONENTE_NA_MATRIZ_REFERENCIA : organiza
    COMPONENTE_CURRICULAR ||--o{ COMPONENTE_NA_MATRIZ_REFERENCIA : compoe
    COMPONENTE_NA_MATRIZ ||--o{ BIBLIOGRAFIA : utiliza
    REFERENCIA_BIBLIOGRAFICA ||--o{ BIBLIOGRAFIA : identifica
    COMPONENTE_NA_MATRIZ ||--o{ RELACAO_COMPONENTE : "pre e co-requisitos"
    COMPONENTE_NA_MATRIZ ||--o{ EQUIVALENCIA_PPC : "novo e anterior"
    COMPONENTE_NA_MATRIZ_REFERENCIA ||--o{ EQUIVALENCIA_MATRIZ : "novo e anterior"
    PPC ||--o{ REVISAO_SECAO : acompanha
    CURSO ||--o{ VINCULO_USUARIO_CURSO : restringe
```

### Estados de uma matriz de referência

```mermaid
stateDiagram-v2
    [*] --> EmMudanca: criar do zero, duplicar ou nova edição
    [*] --> Aprovada: importação por planilha
    EmMudanca --> Aprovada: staff marca como aprovada
    Aprovada --> EmMudanca: staff libera para mudanças
```

### Aplicação de uma matriz de referência a um PPC

```mermaid
flowchart TD
    A["Selecionar a matriz de referência"] --> B["Verificar acesso ao PPC"]
    B --> C["Montar a pré-visualização"]
    C --> D["Separar novos, existentes e conflitos"]
    D --> E["Excluir componentes pendentes"]
    E --> F["Selecionar operações de bibliografia"]
    F --> G["Selecionar equivalências aplicáveis"]
    G --> H["Recalcular no servidor e aplicar em transação"]
    H --> I["Mostrar o resultado e registrar o evento"]
```

## Decisões técnicas e qualidade

- **Camada de serviços:** as regras compartilhadas entre telas, comandos e importações ficam em `services/`, e as views só orquestram.
- **Regras no servidor:** esconder um botão é só a primeira camada. Toda operação é revalidada no servidor, e endpoints JSON respondem 403 em JSON.
- **Valores derivados são calculados:** totais, cargas semanais e pendências nunca são gravados como campo, o que evita dados inconsistentes.
- **Tolerância a dados legados:** registros antigos que violam regras novas aparecem como alerta; nunca derrubam uma tela nem são apagados.
- **Cópia, não vínculo vivo:** aplicar uma matriz a um PPC copia os dados, para que a evolução de um não altere o outro.
- **Importações seguras:** simulação por padrão, idempotência, lotes e retomada, e confirmação amarrada ao arquivo simulado.
- **Atenção ao MySQL:** o projeto considera a ausência de DDL transacional, o comportamento de índices únicos com valores vazios e a comparação de texto do banco; comparações sensíveis são feitas em Python para o resultado não depender do banco.
- **Histórico com `django-simple-history`:** alterações ficam registradas e reversíveis, e operações em lote preservam o histórico.
- **JavaScript sem framework:** a interface interativa usa JS puro, sem cadeia de build.
- **Testes em dois níveis:** a suíte rápida roda em SQLite em memória; a completa roda contra MySQL.
- **Testes de guarda:** verificam que nomes de rota usados em templates existem, que todos os campos têm `verbose_name` e que nomes de eventos cabem no limite da coluna.

## Stack

As versões abaixo são as fixadas no `requirements.txt` da raiz.

| Tecnologia | Versão | Uso |
|---|---:|---|
| Python | 3.12 (usado no desenvolvimento) | Linguagem da aplicação |
| Django | 6.0.7 | Aplicação web e ORM |
| MySQL | definida pela imagem do Docker | Banco de dados |
| mysqlclient | 2.2.8 | Conector Python para MySQL |
| django-ckeditor-5 | 0.2.20 | Edição de texto rico |
| django-simple-history | 3.13.0 | Histórico de modelos |
| django-environ | 0.14.0 | Leitura de configurações do ambiente |
| WeasyPrint | 66.0 | Geração de PDF |
| pandas | 3.0.5 | Leitura e normalização de planilhas |
| openpyxl | 3.1.5 | Leitura e escrita de planilhas Excel |

<!-- CONFIRMAR: a versão do Python usada e a tag da imagem do MySQL no docker-compose.yml; se quiser, citar a versão do MySQL na tabela. -->

## Estrutura de pastas

```text
Sistema_PPC/
├── requirements.txt              # Dependências fixadas
├── docker-compose.yml            # Serviço local de banco
└── code/
    ├── manage.py
    ├── requirements.txt          # Subconjunto de dependências da aplicação
    ├── config/
    │   ├── settings.py           # Configuração principal
    │   ├── settings_test.py      # Configuração de testes (SQLite em memória)
    │   └── urls.py               # Rotas nomeadas
    └── ppc/
        ├── models.py             # Modelos e validações
        ├── views.py              # Fluxos da aplicação
        ├── forms.py              # Formulários
        ├── permissions.py        # Permissões por curso e por estado de matriz
        ├── middleware.py         # Acesso por curso e registro de uso
        ├── completude.py         # Completude e revisão de seções
        ├── exportar.py           # Exportação de PPC em PDF
        ├── signals.py            # Eventos de login e de edição
        ├── services/             # Regras e operações de domínio
        ├── management/commands/  # Comandos de gestão
        ├── templates/ppc/        # Templates HTML
        ├── static/ppc/           # Estilos e scripts (JS puro)
        ├── migrations/
        └── tests.py              # Suíte de testes
```

## Como executar localmente

### Pré-requisitos

- Python 3.12.
- Docker e Docker Compose, se for usar o serviço de banco incluído, ou um MySQL acessível.
- Bibliotecas do sistema exigidas pelo WeasyPrint para gerar PDF (veja a documentação do WeasyPrint para o seu sistema operacional).

### Ambiente virtual e dependências

A partir da raiz do repositório:

```bash
python -m venv .venv
source .venv/bin/activate        # Linux e macOS
python -m pip install -r requirements.txt
```

No Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

O `requirements.txt` da raiz contém o conjunto completo e fixado. O de `code/` é menor e não inclui todas as dependências dos importadores.

### Variáveis de ambiente

A aplicação lê o arquivo `.env` do diretório `code/`.

| Variável | Finalidade | Exemplo |
|---|---|---|
| `DB_NAME` | Nome do banco | `SUA_BASE_AQUI` |
| `DB_USER` | Usuário do banco | `SEU_USUARIO_AQUI` |
| `DB_PASSWORD` | Senha do banco | `SUA_SENHA_AQUI` |
| `DB_HOST` | Endereço do banco | `HOST_DO_BANCO_AQUI` |
| `DB_PORT` | Porta do banco | `PORTA_DO_BANCO_AQUI` |

Crie `code/.env` com essas variáveis e use valores do seu ambiente local. Nunca versione esse arquivo.

<!-- CONFIRMAR: como as variáveis chegam ao docker-compose.yml (o Compose só lê automaticamente um .env no diretório do próprio compose) e explicar aqui em uma frase. -->

### Banco de dados e servidor

```bash
docker compose up -d db
cd code
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

O serviço de banco do Compose chama-se `db`. As configurações do serviço e as variáveis da aplicação precisam corresponder.

## Configuração e segurança

- A conexão com o banco é configurada por variáveis de ambiente, e o arquivo `.env` fica fora do controle de versão.
- As regras de acesso são aplicadas no servidor, por curso e por perfil.
- Uploads da tela de importações passam por validação de tipo e tamanho e são descartados após o uso.
- Este repositório não deve conter documentos de curso nem dados institucionais reais. Use apenas dados fictícios em exemplos, testes e capturas de tela.

## Comandos de gestão

Execute a partir de `code/` com `python manage.py <comando>`.

| Comando | Finalidade | Simulação ou confirmação |
|---|---|---|
| `importar_matriz_referencia` | Importar componentes e matrizes de referência de uma planilha | Simula por padrão; grava com `--confirmar` |
| `importar_bibliografias` | Importar referências bibliográficas, de forma idempotente e em lotes | Simula por padrão; grava com `--confirmar` |
| `importar_ccu` | Marcar componentes identificados como CCU | Grava direto |
| `importar_cine_brasil` | Importar a classificação de cursos | Grava direto |
| `reconciliar_bibliografias` | Conciliar bibliografias existentes com o catálogo | Simula por padrão; grava com `--confirmar` |
| `converter_equivalencias_legadas` | Converter grupos legados em pares explícitos | Simula por padrão; grava com `--aplicar` |
| `backfill_edicoes` | Gerar eventos de edição a partir do histórico | Suporta `--dry-run` |
| `limpar_eventos` | Remover eventos antigos conforme a retenção | Suporta `--dry-run` |
| `listar_identificadores_pendentes` | Listar identificadores de matriz sem mapeamento | Somente leitura |
| `popular_mapeamentos_pendentes` | Criar mapeamentos para identificadores pendentes | Grava direto |

As importações também estão disponíveis na tela de importações para staff.

## Formato dos arquivos de importação

Os arquivos de dados não fazem parte do repositório. A tabela descreve só o tipo e os nomes das colunas lidas.

| Importador | Tipo de arquivo | Colunas ou campos |
|---|---|---|
| `importar_bibliografias` | CSV delimitado por ponto e vírgula, UTF-8 | `titulo`, `autores`, `editora`, `cidade`, `ano` |
| `importar_matriz_referencia` | Planilha Excel | `matriz_curricular`, `codigo`, `nucleo`, `disciplina`, `fase`, `cargahorariateorica`, `cargahorariapratica`, `ementa`, `cargahorariaacex` |
| `importar_cine_brasil` | CSV | `nome_curso`, `area_geral_codigo`, `area_geral_nome`, `rotulo_codigo`, `rotulo_nome`; `origem` é opcional |
| `importar_ccu` | Planilha Excel | Códigos dos componentes na coluna B; o cabeçalho é ignorado |

No importador de matrizes, `fase` é o período, `disciplina` é o nome do componente e `ementa` é a ementa.

## Testes

A suíte fica em `code/ppc/tests.py`. Para a execução rápida, com SQLite em memória:

```bash
cd code
python manage.py test ppc.tests --settings=config.settings_test
```

Para a execução completa contra o MySQL configurado:

```bash
python manage.py test ppc.tests -v 2
```

Os testes cobrem regras de matriz e de equivalência, permissões por curso e por estado, aplicação de matriz a PPC, importações (simulação, idempotência e retomada), editor de texto rico, revisão de seções, histórico e a consistência de nomes de rota e de rótulos de campos.

## Capturas de tela

<!--
Sugestões de capturas (usar apenas dados fictícios):
- docs/img/painel-institucional.png — painel institucional
- docs/img/completude-ppc.png — completude e revisão de seções de um PPC
- docs/img/edicao-secao.png — editor de uma seção, com os destaques
- docs/img/matriz-referencia.png — edição de uma matriz de referência
- docs/img/aplicacao-matriz.png — pré-visualização da aplicação de uma matriz
- docs/img/fluxograma.png — fluxograma curricular
- docs/img/importacoes.png — tela de importações (simulação e confirmação)
-->

## Roadmap

Próximos passos considerados:

- Incluir o fluxograma curricular no PDF do PPC.
- Quadro de atendimento dos grupos de licenciatura na matriz de referência.
- Agrupar os eventos gerados ao mover itens da matriz.
- Revisão individual por componente e versões de segurança das matrizes.
- Execução de importações longas em segundo plano, com acompanhamento de andamento.
- Testes de interface ponta a ponta.

## Autoria e licença

<!-- Autoria: preencher antes de publicar. -->
<!-- Licença: preencher antes de publicar. -->