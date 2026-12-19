# PPC-UFCAT

Sistema web para elaborar, revisar e manter Projetos Pedagógicos de Curso e matrizes curriculares de referência.

![Django 6.0.7](https://img.shields.io/badge/Django-6.0.7-092E20)
![django-ckeditor-5 0.2.20](https://img.shields.io/badge/django--ckeditor--5-0.2.20-blue)
![WeasyPrint 66.0](https://img.shields.io/badge/WeasyPrint-66.0-4B8BBE)

## Índice

- [Sobre o projeto](#sobre-o-projeto)
- [Destaques](#destaques)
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

O PPC-UFCAT é um sistema web desenvolvido para apoiar a elaboração, revisão e atualização de Projetos Pedagógicos de Curso (PPCs) e de matrizes curriculares de referência.

O sistema reúne conteúdo textual, componentes curriculares, relações entre componentes, bibliografias e informações de revisão em um mesmo fluxo de trabalho.

O acesso é organizado em dois perfis: integrantes do NDE acessam os cursos aos quais estão vinculados; usuários staff, associados ao perfil DAA no código, têm acesso institucional.

## Destaques

- Edição de PPC por seções, com acompanhamento de completude e revisão.
- Catálogo compartilhado de componentes curriculares.
- Matrizes de PPC e matrizes de referência com regras de validação.
- Pré-visualização e aplicação de matrizes de referência a PPCs.
- Histórico de alterações e reversão de versões de PPC.
- Biblioteca de referências bibliográficas e vínculo com componentes.
- Exportação de PPC em PDF, matriz em planilha e relatórios em CSV.
- No código: 28 classes de modelos, 39 migrações, 119 nomes de rota, 96 templates, 10 comandos de gestão, 12 relatórios registrados e 89 métodos de teste definidos.

## Funcionalidades por módulo

### Projetos Pedagógicos de Curso

Os PPCs organizam dados gerais, seções textuais, estrutura curricular, bibliografias e apêndices. O conteúdo textual é editado em campos de texto rico.

O sistema registra o status do PPC, acompanha o preenchimento das seções e permite confirmar revisões. Se uma seção muda após a confirmação, sua revisão passa a ser indicada como desatualizada.

PPCs podem ser duplicados e associados a uma edição anterior do mesmo curso. O histórico permite consultar e reverter versões.

<details>
<summary>Seções textuais e conteúdos condicionais</summary>

- Apresentação e exposição de motivos.
- Objetivos e princípios norteadores.
- Perfil do curso e perfil do egresso.
- Trabalho de conclusão de curso e estágio.
- Atividades complementares e integração de ensino, pesquisa e extensão.
- Avaliação do ensino-aprendizagem e do projeto de curso.
- Qualificação e requisitos legais.
- Estrutura curricular e referências.
- Informações e dinâmica de EAD, quando aplicáveis.

</details>

A exportação em PDF reúne os dados do PPC e sua estrutura curricular.

### Componentes curriculares

O catálogo compartilhado contempla disciplinas, módulos, seminários e atividades orientadas. Cada componente contém informações como código, nome, ementa e cargas horárias.

A interface permite consultar componentes existentes e receber sugestões de componentes semelhantes durante a busca. Componentes sujeitos a aprovação aparecem em uma fila própria.

### Matriz do PPC

A matriz de cada PPC associa componentes a períodos, natureza e núcleo curricular. Também registra grupos de licenciatura, relações de pré-requisito e co-requisito, bibliografias e informações usadas no fluxograma.

A carga horária semanal é apresentada a partir dos vínculos curriculares e das cargas horárias disponíveis.

### Matrizes de referência institucionais

As matrizes de referência têm estados de aprovação e mudança. A edição é condicionada ao perfil do usuário, ao vínculo com o curso e ao estado da matriz.

É possível criar uma matriz, duplicá-la e manter edições anteriores. A interface oferece edição de itens, movimentação, relações entre componentes, pré-visualização de importações e exportação para planilha.

### Aplicação de uma matriz de referência a um PPC

A aplicação começa com uma pré-visualização dos itens existentes, novos, conflitantes e pendentes. Os componentes que ainda aguardam aprovação não são incluídos.

As operações sobre bibliografias podem ser selecionadas na pré-visualização. As equivalências elegíveis podem ser traduzidas para os vínculos do PPC. A aplicação é executada em uma transação e os itens resultantes pertencem à matriz do PPC, sem vínculo vivo com a matriz de referência.

### Biblioteca

O catálogo de referências bibliográficas pode ser vinculado aos componentes de PPCs e matrizes de referência. Os recursos de importação e reconciliação comparam referências, ajudam a identificar correspondências e oferecem simulação em operações compatíveis.

### Acesso

O acesso a PPCs e a recursos associados é limitado por curso. O código verifica permissões no servidor, inclusive para endpoints que retornam JSON.

As matrizes de referência têm regras próprias de leitura e edição, aplicadas conforme perfil e vínculo com o curso.

### Observabilidade e relatórios

O sistema registra eventos de uso e de edição. O uso diário pode ser agregado por tela, usuário e período.

Há 12 relatórios registrados, relacionados a revisões, edições, PPCs e uso. Os resultados podem ser exportados em CSV.

### Recursos para staff

O painel institucional reúne informações de PPCs e matrizes. Há recursos para acompanhar importações, componentes pendentes, chamados de suporte e ajuda contextual.

### Editor de texto rico

O editor CKEditor 5 está configurado no projeto. A configuração e os testes verificam 16 opções de destaque de texto.

## Regras de negócio implementadas

| Regra | O que garante | Onde é validada |
|---|---|---|
| Cadeia de PPCs | O PPC anterior pertence ao mesmo curso e a cadeia não forma ciclos. | `PPC.save()` em `ppc/models.py` |
| Status e duração do PPC | Transições de status e durações passam pelas regras de matriz. | `PPC.clean()` e `ppc/services/regras_matriz.py` |
| Carga horária do componente | A carga total calculada deve ser múltipla de oito. | `ComponenteCurricular.clean()` |
| Código do componente | O código passa pela validação centralizada do catálogo. | `ppc/services/codigos_componentes.py` |
| Núcleo comum | Componentes do núcleo comum têm natureza obrigatória. | Modelos de vínculo curricular |
| Relações curriculares | Pré-requisitos e co-requisitos são validados em relação à matriz e aos períodos. | Modelos de relação e `ppc/services/regras_matriz.py` |
| Edições de matrizes | A matriz anterior pertence ao mesmo curso e não forma ciclos. | `MatrizReferenciaCurricular.save()` |
| Equivalências | Pares são avaliados pelas regras centrais de equivalência antes de serem salvos. | `ppc/services/regras_equivalencia.py` |
| Revisão de seções | Uma mudança no conteúdo altera o estado da revisão confirmada. | `ppc/completude.py` |
| Aplicação de matriz | A prévia filtra componentes pendentes e a aplicação usa transação. | `ppc/views.py` |
| Acesso por curso | Usuários sem vínculo não acessam as telas do curso. | `ppc/permissions.py` e `ppc/middleware.py` |

## Arquitetura

### Camadas da aplicação

```mermaid
flowchart LR
    U[Usuário] --> MW[Middleware]
    MW --> V[Views]
    V --> T[Templates]
    V --> S[Serviços de domínio]
    S --> M[Models e ORM]
    M --> DB[(MySQL)]
    V --> A[Eventos de auditoria]
    S --> A
    A --> M
```

### Relações principais

```mermaid
erDiagram
    CURSO ||--o{ PPC : possui
    PPC ||--o{ ITEM_PPC : organiza
    COMPONENTE ||--o{ ITEM_PPC : compoe
    ITEM_PPC ||--o{ BIBLIOGRAFIA : utiliza
    REFERENCIA ||--o{ BIBLIOGRAFIA : identifica
    CURSO ||--o{ MATRIZ_REFERENCIA : possui
    MATRIZ_REFERENCIA ||--o{ ITEM_REFERENCIA : organiza
    COMPONENTE ||--o{ ITEM_REFERENCIA : utiliza
    PPC ||--o{ REVISAO_SECAO : acompanha

    CURSO {
        int id PK
        string nome
    }
    PPC {
        int id PK
        int curso_id FK
        int ppc_anterior_id FK
        string status
    }
    COMPONENTE {
        int id PK
        string codigo
        string nome
    }
    ITEM_PPC {
        int id PK
        int ppc_id FK
        int componente_id FK
        int periodo
    }
    MATRIZ_REFERENCIA {
        int id PK
        int curso_id FK
        int matriz_anterior_id FK
        string status
    }
    ITEM_REFERENCIA {
        int id PK
        int matriz_id FK
        int componente_id FK
        int periodo
    }
    BIBLIOGRAFIA {
        int id PK
        int item_ppc_id FK
        int referencia_id FK
    }
    REFERENCIA {
        int id PK
        string titulo
    }
    REVISAO_SECAO {
        int id PK
        int ppc_id FK
        string secao
    }
```

### Aplicação de matriz de referência a um PPC

```mermaid
flowchart TD
    A[Selecionar matriz de referência] --> B[Verificar acesso e curso]
    B --> C[Preparar pré-visualização]
    C --> D[Separar itens existentes, novos e conflitos]
    D --> E[Ignorar componentes pendentes]
    E --> F[Selecionar operações de bibliografia]
    F --> G[Selecionar equivalências aplicáveis]
    G --> H[Aplicar em transação]
    H --> I[Exibir resumo do resultado]
```

## Decisões técnicas e qualidade

- **Camada de serviços:** concentra regras compartilhadas para matrizes, equivalências, cargas horárias e importações.
- **Histórico de alterações:** `django-simple-history` fornece histórico para modelos selecionados.
- **Regras no servidor:** permissões e validações não dependem apenas dos controles da interface.
- **Importações com simulação:** comandos que oferecem modo de simulação permitem conferir resultados antes da confirmação.
- **Testes isolados:** `config.settings_test` configura o banco de testes como SQLite em memória.
- **Compatibilidade de dependências:** `requirements.txt` na raiz contém dependências fixadas; `code/requirements.txt` lista um conjunto menor de dependências da aplicação.
- **Nomes de rota em templates:** a suíte verifica o uso de nomes de rota existentes.
- **Rótulos dos campos:** a suíte verifica `verbose_name` explícito nos campos concretos.
- **JavaScript da interface:** os scripts do app estão em `code/ppc/static/ppc/js/`; não há manifesto de dependências JavaScript no repositório.

## Stack

As versões abaixo foram conferidas no `requirements.txt` da raiz, que contém dependências fixadas.

| Tecnologia | Versão verificada | Uso |
|---|---:|---|
| Python | Não fixada nos arquivos de dependências | Linguagem da aplicação |
| Django | 6.0.7 | Aplicação web e ORM |
| MySQL | Não fixada nos arquivos de dependências | Banco configurado para a aplicação |
| mysqlclient | 2.2.8 | Conector Python para MySQL |
| django-ckeditor-5 | 0.2.20 | Edição de texto rico |
| django-simple-history | 3.13.0 | Histórico de modelos |
| django-environ | 0.14.0 | Leitura de configurações do ambiente |
| WeasyPrint | 66.0 | Geração de PDF |
| pandas | 3.0.5 | Leitura e normalização de planilhas |
| openpyxl | 3.1.5 | Leitura de planilhas Excel |

## Estrutura de pastas

```text
Sistema_PPC/
├── requirements.txt              # Dependências fixadas
├── docker-compose.yml            # Serviço local de banco
└── code/
    ├── manage.py                 # Entrada dos comandos Django
    ├── requirements.txt          # Dependências declaradas da aplicação
    ├── config/
    │   ├── settings.py           # Configuração principal
    │   ├── settings_test.py      # Configuração de testes
    │   └── urls.py               # Rotas
    └── ppc/
        ├── models.py             # Modelos e validações
        ├── views.py              # Fluxos da aplicação
        ├── forms.py              # Formulários
        ├── permissions.py        # Permissões por curso
        ├── middleware.py         # Acesso e registro de uso
        ├── completude.py         # Completude e revisão de seções
        ├── exportar.py           # Exportação de PPC em PDF
        ├── services/             # Regras e operações de domínio
        ├── management/commands/  # Comandos de gestão
        ├── templates/ppc/        # Templates HTML
        ├── static/ppc/js/        # Scripts JavaScript
        ├── migrations/           # Migrações do banco
        └── tests.py              # Testes da aplicação
```

## Como executar localmente

### Pré-requisitos

- Python compatível com as dependências do projeto.
- Docker e Docker Compose, caso utilize o serviço de banco incluído.
- Um banco MySQL acessível pela aplicação.

### Ambiente virtual e dependências

Execute a partir da raiz do repositório:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

O arquivo da raiz contém o conjunto fixado de dependências. `code/requirements.txt` é uma lista menor e não inclui todas as dependências usadas pelos importadores.

### Variáveis de ambiente

A configuração principal lê as variáveis abaixo sem valores padrão. O arquivo `.env` é carregado de `code/`, diretório-base da aplicação Django.

| Variável | Finalidade | Valor local |
|---|---|---|
| `DB_NAME` | Nome do banco usado pela aplicação | `SUA_BASE_AQUI` |
| `DB_USER` | Usuário do banco | `SEU_USUARIO_AQUI` |
| `DB_PASSWORD` | Senha do banco | `SUA_SENHA_AQUI` |
| `DB_HOST` | Endereço do banco no ambiente escolhido | `HOST_DO_BANCO_AQUI` |
| `DB_PORT` | Porta do banco no ambiente escolhido | `PORTA_DO_BANCO_AQUI` |

Crie `code/.env` com essas variáveis e substitua os placeholders pelos valores do seu ambiente local.

### Banco de dados e aplicação

Na raiz do repositório, o serviço de banco do Compose chama-se `db`. Para iniciá-lo localmente:

```bash
docker compose up -d db
```

Configure `DB_HOST` e `DB_PORT` conforme a forma escolhida para conectar a aplicação ao banco. As configurações usadas pelo Compose e pela aplicação precisam corresponder.

Em seguida, execute os comandos Django dentro de `code/`:

```bash
cd code
python manage.py migrate
python manage.py runserver
```

Para criar uma conta de administração local:

```bash
python manage.py createsuperuser
```

## Configuração e segurança

- A conexão com o banco é configurada por variáveis de ambiente.
- Mantenha o arquivo `.env` local e fora do controle de versão.
- As regras de acesso a PPCs e cursos são aplicadas no servidor.
- Use apenas dados fictícios em exemplos, documentação e capturas de tela.
- Não adicione documentos de curso ou dados institucionais reais ao repositório.

## Comandos de gestão

Execute os comandos abaixo a partir de `code/` com `python manage.py`.

| Comando | Finalidade | Simulação ou confirmação |
|---|---|---|
| `backfill_edicoes` | Preencher eventos de edição a partir do histórico | Suporta `--dry-run` |
| `converter_equivalencias_legadas` | Converter grupos legados em pares explícitos | Simula por padrão; grava com `--aplicar` |
| `importar_bibliografias` | Importar referências bibliográficas de arquivo | Simula por padrão; grava com `--confirmar` |
| `importar_ccu` | Marcar componentes identificados como CCU | Não oferece simulação |
| `importar_cine_brasil` | Importar classificações de cursos | Não oferece simulação |
| `importar_matriz_referencia` | Importar componentes e matrizes de referência | Simula por padrão; grava com `--confirmar` |
| `limpar_eventos` | Limpar eventos de uso antigos | Suporta `--dry-run` |
| `listar_identificadores_pendentes` | Listar identificadores pendentes da planilha | Não oferece simulação |
| `popular_mapeamentos_pendentes` | Popular mapeamentos de identificadores da planilha | Não oferece simulação |
| `reconciliar_bibliografias` | Conciliar referências existentes com o catálogo | Simula por padrão; grava com `--confirmar` |

## Formato dos arquivos de importação

Os arquivos de dados não são distribuídos como exemplos neste README. Os nomes abaixo correspondem aos campos lidos pelos importadores.

| Importador | Tipo de arquivo | Colunas ou campos esperados |
|---|---|---|
| `importar_bibliografias` | CSV delimitado por ponto e vírgula | `titulo`, `autores`, `editora`, `cidade`, `ano` |
| `importar_matriz_referencia` | Planilha Excel | `matriz_curricular`, `codigo`, `nucleo`, `disciplina`, `fase`, `cargahorariateorica`, `cargahorariapratica`, `ementa`, `cargahorariaacex` |
| `importar_cine_brasil` | CSV | `nome_curso`, `area_geral_codigo`, `area_geral_nome`, `rotulo_codigo`, `rotulo_nome`; `origem` é opcional |
| `importar_ccu` | Planilha Excel | Códigos de componentes na coluna B; o cabeçalho é ignorado |

O importador de matriz de referência usa `fase` como período, `disciplina` como nome do componente e `ementa` como ementa.

Os comandos `listar_identificadores_pendentes` e `popular_mapeamentos_pendentes` também leem a planilha normalizada de matrizes.

## Testes

A suíte está em `code/ppc/tests.py`. A contagem estática encontrou 89 métodos de teste em 13 classes.

Para executar os testes com SQLite em memória:

```bash
cd code
python manage.py test ppc.tests --settings=config.settings_test
```

Para executar com o banco configurado em `settings.py`:

```bash
python manage.py test ppc.tests
```

Os testes cobrem regras de matriz e equivalência, acesso, importações, editor, revisão, histórico e nomes de rota usados nos templates.

## Capturas de tela

<!--
Sugestões de capturas, sempre usando dados fictícios:
- docs/img/inicio.png — página inicial
- docs/img/edicao-ppc.png — edição de seções de um PPC
- docs/img/estrutura-curricular.png — matriz curricular de um PPC
- docs/img/matriz-referencia.png — edição de matriz de referência
- docs/img/aplicacao-matriz.png — pré-visualização da aplicação
- docs/img/fluxograma.png — fluxograma curricular
- docs/img/painel-institucional.png — painel e relatórios
-->

## Roadmap

O repositório não registra um roadmap oficial. As ideias abaixo são possibilidades para avaliação, não funcionalidades já disponíveis nem compromissos de entrega.

- Ampliar a documentação de execução e dos formatos de importação.
- Expandir cenários de teste ponta a ponta para importação e exportação.
- Avaliar melhorias de acessibilidade nas telas de edição.
- Evoluir filtros e agrupamentos de relatórios conforme as necessidades de uso.

## Autoria e licença

<!-- Autoria: preencher antes de publicar. -->
<!-- Licença: preencher antes de publicar. -->