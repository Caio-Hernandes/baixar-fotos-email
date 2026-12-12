# Email Photo Extractor

Pipeline desenvolvido em Python para extração automatizada de imagens
de caixas de e-mail, com suporte a múltiplas fontes de ingestão,
deduplicação por SHA-256, processamento incremental e preservação
da hierarquia original de pastas.

O projeto surgiu da necessidade de recuperar fotografias de um
acervo familiar de aproximadamente 20 anos de e-mails.

## Funcionalidades

- Extração de imagens via IMAP ou arquivos MBOX.
- Suporte a arquivos locais do Mozilla Thunderbird.
- Download seletivo de anexos via IMAP.
- Parser recursivo de estruturas MIME.
- Fallback para download integral de mensagens.
- Processamento em lotes no modo IMAP.
- Deduplicação por SHA-256.
- Persistência de progresso utilizando SQLite.
- Retomada após interrupções.
- Preservação da hierarquia original de pastas.
- Decodificação de nomes de pastas em IMAP Modified UTF-7.
- Organização configurável dos arquivos extraídos.
- Logs e estatísticas de processamento.
- Configuração por variáveis de ambiente.
- Suporte a Docker.

## Arquitetura

```mermaid
flowchart TD
    A[Servidor IMAP] --> C[Análise BODYSTRUCTURE]
    B[Thunderbird / MBOX] --> F[Parser MIME]

    C --> D{Estratégia de download}
    D -->|Seletivo| E[Download parcial]
    D -->|Fallback| G[Download integral]
    D -->|Sem imagens| K[Checkpoint SQLite]

    E --> F
    G --> F

    F --> H[Extração de imagens]
    H --> I[Deduplicação SHA-256]
    I --> J[Organização e armazenamento]
    J --> K
```

A aplicação possui duas fontes de ingestão independentes,
compartilhando a lógica de extração, deduplicação,
organização e persistência.

### IMAP

Conecta-se diretamente ao servidor de e-mail utilizando IMAP
sobre TLS.

A estratégia otimizada analisa a estrutura MIME das mensagens
antes de realizar o download, evitando transferências integrais
desnecessárias.

### MBOX

Processa arquivos de e-mail armazenados localmente pelo
Thunderbird ou provenientes de backups no formato MBOX.

Não necessita de conexão com a internet ou credenciais
de e-mail durante a extração.

## Tecnologias

- Python 3.10+
- IMAP / IMAP4 SSL
- MIME
- MBOX
- SQLite
- SHA-256
- python-dotenv
- Docker
- Docker Compose

## Instalação

Clone o repositório:

```bash
git clone https://github.com/Caio-Hernandes/baixar-fotos-email.git
cd baixar-fotos-email
```

Crie um ambiente virtual:

```bash
python -m venv .venv
```

Windows:

```powershell
.\.venv\Scripts\Activate.ps1
```

Linux/macOS:

```bash
source .venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

## Configuração

A aplicação utiliza um arquivo `.env`.

Existem dois modelos disponíveis:

- `.env.imap.example`
- `.env.mbox.example`

Escolha o modelo correspondente à fonte de ingestão desejada
e copie seu conteúdo para `.env`.

## Modo 1 — IMAP

Indicado para contas que permitem autenticação IMAP
por senha de aplicativo.

### Configuração

Windows:

```powershell
Copy-Item .env.imap.example .env
```

Linux/macOS:

```bash
cp .env.imap.example .env
```

Edite o arquivo `.env`:

```dotenv
SOURCE_TYPE=imap

EMAIL=seu_email@gmail.com
APP_PASSWORD=sua_senha_de_aplicativo
IMAP_HOST=
IMAP_PORT=993

OUTPUT_PATH=./output

ORGANIZATION_MODE=year
DEDUPLICATION_MODE=global

INCLUDE_INLINE=true
FULL_SCAN=false
TEST_LIMIT=
BATCH_SIZE=200
MAX_ATTEMPTS=3
TIMEOUT=90
```

### Provedores

| Provedor | Servidor IMAP | Porta |
| --- | --- | --- |
| Gmail | imap.gmail.com | 993 |
| Yahoo | imap.mail.yahoo.com | 993 |

Gmail e Yahoo possuem detecção automática do servidor
com base no domínio do endereço de e-mail.

Outros provedores podem ser configurados manualmente,
desde que sejam compatíveis com a autenticação utilizada.

### Gmail

1. Habilite a verificação em duas etapas.
2. Gere uma senha de aplicativo, caso disponível.
3. Configure EMAIL e APP_PASSWORD.

https://myaccount.google.com/apppasswords

### Yahoo

Utilize uma senha de aplicativo, caso a conta disponibilize
essa opção.

https://login.yahoo.com/account/security

Caso não seja possível gerar uma senha de aplicativo,
utilize o modo MBOX com o Thunderbird.

A autenticação OAuth2 não está implementada diretamente
na aplicação Python.

### Execução

```bash
python main.py
```

## Modo 2 — Thunderbird / MBOX

Indicado para contas que não disponibilizam autenticação
IMAP por senha de aplicativo ou para processamento de
backups locais de e-mails.

### Preparação do Thunderbird

1. Instale o Mozilla Thunderbird.
2. Adicione sua conta de e-mail utilizando IMAP.
3. Realize a autenticação disponibilizada pelo provedor.
4. Habilite o armazenamento local de todas as mensagens.
5. Selecione todas as pastas que deseja sincronizar.
6. Aguarde a conclusão da sincronização.
7. Feche o Thunderbird antes de executar o extrator.

https://www.thunderbird.net/

### Localização dos arquivos

No Windows, os perfis do Thunderbird normalmente estão em:

```text
%APPDATA%\Thunderbird\Profiles\
```

Exemplo de diretório de uma conta Yahoo:

```text
Thunderbird/
└── Profiles/
    └── perfil.default-release/
        └── ImapMail/
            └── imap.mail.yahoo.com/
                ├── INBOX
                ├── INBOX.msf
                ├── Familia
                ├── Familia.msf
                └── Familia.sbd/
                    ├── Natal
                    └── Natal.msf
```

Os arquivos MBOX armazenam mensagens completas, incluindo
anexos codificados em MIME.

Os arquivos `.msf` são índices do Thunderbird e não são
utilizados como fonte de mensagens.

Os diretórios `.sbd` representam subpastas.

A aplicação identifica arquivos MBOX pelo conteúdo,
sem depender exclusivamente da extensão do arquivo.

### Configuração

Windows:

```powershell
Copy-Item .env.mbox.example .env
```

Linux/macOS:

```bash
cp .env.mbox.example .env
```

Edite o arquivo `.env`:

```dotenv
SOURCE_TYPE=mbox

MBOX_PATH=C:/caminho/para/arquivos/mbox
OUTPUT_PATH=./output

ORGANIZATION_MODE=folder_year
DEDUPLICATION_MODE=folder

INCLUDE_INLINE=true
TEST_LIMIT=
BATCH_SIZE=200
```

MBOX_PATH deve apontar para o diretório que contém
os arquivos MBOX.

OUTPUT_PATH deve apontar para um diretório separado
do armazenamento original do Thunderbird.

### Execução

```bash
python main.py
```

## Organização dos arquivos

A variável ORGANIZATION_MODE determina como as imagens
extraídas serão organizadas.

| Modo | Estrutura |
| --- | --- |
| year | Ano / Imagem |
| folder | Pasta original / Imagem |
| folder_year | Pasta original / Ano / Imagem |
| year_folder | Ano / Pasta original / Imagem |

### Organização por ano

```text
output/
├── 2008/
│   └── foto.jpg
├── 2015/
│   └── viagem.jpg
└── 2026/
    └── familia.png
```

### Organização por pasta e ano

```text
output/
├── INBOX/
│   └── 2020/
│       └── foto.jpg
├── Família/
│   ├── 2010/
│   │   └── viagem.jpg
│   └── Natal/
│       └── 2015/
│           └── familia.jpg
└── Amigos/
    └── 2018/
        └── encontro.jpg
```

A hierarquia original das subpastas é preservada.

No modo IMAP, o ano é obtido pelo INTERNALDATE da mensagem.

No modo MBOX, o ano é obtido pelo cabeçalho Date.

Mensagens sem uma data válida podem ser organizadas
no diretório ano_desconhecido.

## Deduplicação

As imagens são identificadas pelo hash SHA-256 de seu
conteúdo binário, independentemente do nome do arquivo.

A variável DEDUPLICATION_MODE define o escopo da
deduplicação.

| Modo | Comportamento |
| --- | --- |
| global | Uma cópia de cada imagem no acervo |
| folder | Uma cópia de cada imagem por pasta original |
| none | Preserva ocorrências distintas das imagens |

O modo folder é especialmente útil para acervos organizados
manualmente, pois permite manter uma mesma fotografia
em diferentes categorias.

Arquivos diferentes com nomes iguais recebem sufixos
para evitar sobrescrita.

## Processamento incremental

O SQLite registra o progresso das mensagens processadas
e os hashes das imagens extraídas.

No modo IMAP, a identificação das mensagens considera:

- Conta de e-mail.
- Pasta.
- UIDVALIDITY.
- UID.
- Regras de processamento.

No modo MBOX, a identificação considera:

- Diretório de origem.
- Arquivo MBOX.
- Hash da mensagem.
- Ocorrência da mensagem.
- Regras de processamento.

Em uma nova execução, mensagens já registradas podem
ser ignoradas.

O modo MBOX ainda necessita de validação prática em
cenários de alteração e compactação dos arquivos.

Recomenda-se utilizar um diretório de saída separado
para cada conta e configuração de extração.

## Variáveis de ambiente

| Variável | Padrão | Descrição |
| --- | --- | --- |
| SOURCE_TYPE | imap | Fonte IMAP ou MBOX |
| EMAIL | — | Endereço de e-mail |
| APP_PASSWORD | — | Senha de aplicativo |
| IMAP_HOST | Automático | Servidor IMAP |
| IMAP_PORT | 993 | Porta IMAP |
| MBOX_PATH | — | Diretório dos arquivos MBOX |
| OUTPUT_PATH | ./output | Diretório de saída |
| ORGANIZATION_MODE | year | Organização dos arquivos |
| DEDUPLICATION_MODE | global | Escopo da deduplicação |
| INCLUDE_INLINE | true | Inclui imagens incorporadas |
| FULL_SCAN | false | Download integral via IMAP |
| TEST_LIMIT | Vazio | Limite de mensagens por pasta |
| BATCH_SIZE | 200 | Tamanho do lote ou intervalo de log |
| MAX_ATTEMPTS | 3 | Tentativas em falhas de conexão |
| TIMEOUT | 90 | Timeout da conexão IMAP em segundos |

EMAIL, APP_PASSWORD, IMAP_HOST, IMAP_PORT, FULL_SCAN,
MAX_ATTEMPTS e TIMEOUT são configurações específicas
do modo IMAP.

MBOX_PATH é utilizado exclusivamente no modo MBOX.

## Execução com Docker

### IMAP

Configure o arquivo `.env` e execute:

```bash
docker compose up --build
```

Os arquivos extraídos serão armazenados no diretório
configurado em OUTPUT_PATH.

### MBOX

Além do volume de saída, é necessário montar o diretório
de origem dos arquivos MBOX no container.

O diretório de origem deve ser montado preferencialmente
em modo somente leitura.

Exemplo de execução direta:

```bash
docker build -t email-photo-extractor .
```

```powershell
docker run --rm -it --env-file .env -e MBOX_PATH=/app/mbox -e OUTPUT_PATH=/app/output -v "C:/EmailsYahoo:/app/mbox:ro" -v "C:/FotosYahoo:/app/output" email-photo-extractor
```

Substitua os caminhos pelos diretórios correspondentes
ao seu ambiente.

## Benchmark

Os testes abaixo foram realizados com a versão V3
utilizando uma conta Gmail real.

### Processamento otimizado

| Indicador | Resultado |
| --- | ---: |
| Mensagens analisadas | 2.749 |
| Mensagens filtradas | 2.610 |
| Downloads integrais | 136 |
| Downloads parciais | 3 |
| Imagens extraídas | 4 |
| Duplicatas | 0 |
| Erros | 0 |
| Tempo aproximado | 2min 47s |
| Taxa de processamento | 16,5 e-mails/s |

### Comparação de estratégias

| Estratégia | Mensagens/s | Tempo aproximado |
| --- | ---: | ---: |
| Download integral | 3,6 | 12min 44s |
| Download seletivo | 16,5 | 2min 47s |
| Processamento incremental | 1.205,6 | 3s |

A estratégia seletiva apresentou uma taxa de processamento
aproximadamente 4,6 vezes superior à varredura integral.

O processamento incremental representa a verificação
de mensagens previamente registradas, sem necessidade
de baixar novamente seu conteúdo.

Os testes otimizado e integral identificaram a mesma
quantidade total de imagens únicas registradas.
Os conjuntos de hashes não foram comparados.

Os resultados podem variar conforme o provedor, conexão,
tamanho das mensagens e características do acervo.

Esses resultados correspondem à V3 via IMAP.
O benchmark do modo MBOX ainda está pendente.

## Logs e monitoramento

A aplicação registra informações como:

- Mensagens processadas.
- Mensagens ignoradas pelo checkpoint.
- Mensagens filtradas no modo IMAP.
- Downloads integrais e parciais.
- Imagens extraídas.
- Imagens duplicadas.
- Erros de processamento.
- Velocidade de processamento.

Os logs e o banco SQLite são armazenados no diretório
de saída.

## Segurança e privacidade

- O acesso IMAP utiliza TLS.
- As pastas IMAP são abertas em modo somente leitura.
- A aplicação não exclui mensagens do servidor.
- Os arquivos MBOX são utilizados como fonte de leitura.
- As credenciais são configuradas por variáveis de ambiente.
- A extração MBOX pode ser realizada inteiramente offline.
- O arquivo .env não deve ser versionado.
- Logs, bancos SQLite e imagens podem conter dados pessoais.

Mantenha uma cópia independente dos arquivos MBOX antes
de excluir mensagens da conta original.


## Autor

Caio Hernandes

GitHub: https://github.com/Caio-Hernandes