# IMAP Photo Extractor

Pipeline desenvolvido em Python para recuperação automatizada de imagens
armazenadas em caixas de e-mail via IMAP, com processamento em lotes,
extração seletiva de anexos, deduplicação por SHA-256 e retomada incremental.

O projeto nasceu da necessidade de recuperar fotografias de um acervo
familiar de aproximadamente 20 anos de e-mails, evitando o download
desnecessário de mensagens e o armazenamento de arquivos duplicados.

## Funcionalidades

- Conexão IMAP segura via SSL/TLS.
- Acesso às caixas de e-mail em modo somente leitura.
- Processamento de mensagens em lotes.
- Análise de estruturas MIME através de BODYSTRUCTURE.
- Download seletivo de anexos de imagem.
- Fallback para download integral de mensagens.
- Deduplicação de imagens utilizando SHA-256.
- Persistência de progresso utilizando SQLite.
- Retomada incremental após interrupções.
- Organização automática das imagens por ano.
- Preservação dos nomes originais dos arquivos.
- Logs de execução, velocidade e estimativa de conclusão (ETA).
- Configuração por variáveis de ambiente.
- Execução local ou em containers Docker.

## Benchmark de desempenho

Testes realizados em 12/12/2026, utilizando uma conta Gmail com
2.749 mensagens, uma conexão IMAP e lotes de 200 mensagens.

Foram avaliados três cenários:

- **Full Scan:** download integral de todas as mensagens.
- **Extração otimizada:** análise MIME e download seletivo,
  utilizando um diretório de saída novo.
- **Execução incremental:** consulta ao checkpoint SQLite após
  o processamento anterior das mensagens.

### Comparação de desempenho

| Indicador | Full Scan | Otimizado | Incremental |
| --- | ---: | ---: | ---: |
| Mensagens verificadas | 2.749 | 2.749 | 2.749 |
| Mensagens processadas | 2.749 | 2.749 | 0 |
| Mensagens ignoradas pelo checkpoint | 0 | 0 | 2.749 |
| Downloads integrais | 2.749 | 136 | 0 |
| Extrações parciais | 0 | 3 | 0 |
| Mensagens filtradas | 0 | 2.610 | 0 |
| Velocidade média | 3,6 e-mails/s | 16,5 e-mails/s | 1.205,6 e-mails/s |
| Tempo aproximado | 12min 44s* | 2min 47s | 3s |
| Fotos únicas registradas | 4 | 4 | 4 |
| Erros registrados | 0 | 0 | 0 |

*Tempo do Full Scan estimado a partir da velocidade observada.

### Ganhos de desempenho

A estratégia otimizada apresentou:

- Aumento de aproximadamente 4,58x na velocidade de processamento.
- Redução estimada de 78,2% no tempo de execução.
- Redução de aproximadamente 95,1% nos downloads integrais.
- Filtragem de aproximadamente 95% das mensagens.
- Nenhum erro registrado durante o benchmark.

Em um teste otimizado anterior, a aplicação atingiu uma média
de 25,7 e-mails por segundo.

A execução incremental verificou mais de 1.200 mensagens por
segundo, sem precisar baixar novamente os e-mails já processados.

> A velocidade incremental representa consultas ao checkpoint,
> não a velocidade efetiva de download de mensagens ou imagens.

### Projeção de escalabilidade

Estimativas baseadas nas velocidades médias observadas.

| Quantidade de e-mails | Full Scan | Otimizado | Incremental** |
| ---: | ---: | ---: | ---: |
| 10.000 | 46min | 10min | 8s |
| 25.000 | 1h 56min | 25min | 21s |
| 50.000 | 3h 51min | 50min | 41s |
| 100.000 | 7h 43min | 1h 41min | 1min 23s |
| 200.000 | 15h 26min | 3h 22min | 2min 46s |

**Considerando todas as mensagens previamente processadas.

Os resultados são estimativas lineares e podem variar conforme:

- Latência da conexão.
- Provedor de e-mail.
- Quantidade e tamanho dos anexos.
- Complexidade das estruturas MIME.
- Limites de requisições do servidor IMAP.
- Capacidade de processamento e armazenamento.

Os testes não representam um benchmark controlado de infraestrutura.
O volume de dados transferidos e o consumo de memória ainda não
foram mensurados.

## Arquitetura

```mermaid
flowchart TD
    A[Conexão IMAP SSL] --> B[UID SEARCH]
    B --> C{Checkpoint SQLite}
    C -->|Já processado| D[Ignorar mensagem]
    C -->|Pendente| E[BODYSTRUCTURE em lotes]
    E --> F{Plano de extração}
    F -->|Sem imagens identificadas| G[Registrar progresso]
    F -->|Imagem MIME| H[Download parcial BODY.PEEK]
    F -->|Estrutura desconhecida| I[Download integral]
    H -->|Falha de interpretação| I
    H --> J[Parser MIME]
    I --> J
    J --> K[Calcular SHA-256]
    K --> L{Hash registrado e arquivo existente?}
    L -->|Sim| M[Contabilizar duplicata]
    L -->|Não| N[Salvar imagem]
    N --> O[Registrar hash no SQLite]
    O --> G
    M --> G
```

### Extração seletiva

Em vez de baixar todas as mensagens integralmente, a aplicação
consulta inicialmente suas estruturas MIME utilizando BODYSTRUCTURE.

A partir dessas informações, determina se a mensagem pode ser
filtrada, se permite a extração seletiva de anexos ou se exige
download integral.

Estruturas desconhecidas, tipos MIME genéricos e mensagens
encaminhadas podem utilizar o fallback para download integral.

### Deduplicação

Cada imagem extraída recebe um hash SHA-256 calculado a partir
de seu conteúdo binário.

O hash é consultado no SQLite antes da gravação do arquivo.

Caso a imagem já esteja registrada e o arquivo correspondente
exista, uma nova cópia não será gravada.

A deduplicação independe do nome original do arquivo.

### Processamento incremental

O SQLite mantém o registro das mensagens processadas utilizando:

- Conta de e-mail.
- Pasta IMAP.
- UIDVALIDITY.
- UID da mensagem.
- Regras de extração utilizadas.

Em execuções posteriores, mensagens já processadas são ignoradas,
evitando downloads e análises desnecessárias.

Caso a aplicação seja interrompida, o processamento poderá ser
retomado utilizando o mesmo diretório de saída.

Mensagens que apresentaram erros permanecem pendentes para
tentativas posteriores.

## Tecnologias

- Python
- IMAP / IMAP4_SSL
- MIME
- SQLite
- SHA-256
- python-dotenv
- Docker
- Docker Compose
- Logging

## Estrutura do projeto

```text
baixar-fotos-email/
├── main.py
├── requirements.txt
├── Dockerfile
├── compose.yaml
├── .dockerignore
├── .gitignore
├── .env.example
└── README.md
```

## Instalação e configuração

Clone o repositório:

```bash
git clone https://github.com/Caio-Hernandes/baixar-fotos-email.git
cd baixar-fotos-email
```

### Configuração das variáveis de ambiente

No Windows (PowerShell):

```powershell
Copy-Item .env.example .env
```

No Linux ou macOS:

```bash
cp .env.example .env
```

Edite o arquivo `.env`:

```dotenv
EMAIL=seu_email@gmail.com
APP_PASSWORD=
OUTPUT_PATH=./output
IMAP_HOST=
IMAP_PORT=993
INCLUDE_INLINE=true
FULL_SCAN=false
TEST_LIMIT=
BATCH_SIZE=200
MAX_ATTEMPTS=3
TIMEOUT=90
```

### Variáveis disponíveis

| Variável | Padrão | Descrição |
| --- | --- | --- |
| EMAIL | - | Endereço de e-mail da conta |
| APP_PASSWORD | Vazio | Senha de aplicativo |
| OUTPUT_PATH | ./output | Diretório de armazenamento |
| IMAP_HOST | Automático | Servidor IMAP personalizado |
| IMAP_PORT | 993 | Porta do servidor IMAP |
| INCLUDE_INLINE | true | Inclui imagens incorporadas |
| FULL_SCAN | false | Ativa o download integral |
| TEST_LIMIT | Vazio | Limita a quantidade de mensagens por pasta |
| BATCH_SIZE | 200 | Quantidade de mensagens por lote |
| MAX_ATTEMPTS | 3 | Tentativas em falhas de conexão ou I/O |
| TIMEOUT | 90 | Timeout da conexão em segundos |

Caso APP_PASSWORD esteja vazio, a senha será solicitada
interativamente durante a execução, sem exibição no terminal.

### Configuração do diretório de saída

É possível utilizar um diretório relativo:

```dotenv
OUTPUT_PATH=./output
```

Ou um diretório absoluto no Windows:

```dotenv
OUTPUT_PATH=C:/FotosEmail
```

No Linux:

```dotenv
OUTPUT_PATH=/home/usuario/fotos-email
```

O diretório será criado automaticamente, caso não exista.

Utilize preferencialmente um diretório separado para cada conta.

## Autenticação

### Gmail

1. Acesse as configurações de segurança da conta Google.
2. Habilite a verificação em duas etapas.
3. Gere uma senha de aplicativo, caso a conta permita.
4. Utilize a senha gerada no arquivo `.env` ou no terminal.

Link:

https://myaccount.google.com/apppasswords

O servidor IMAP será identificado automaticamente:

```text
imap.gmail.com:993
```

### Yahoo Mail

Acesse as configurações de segurança:

https://login.yahoo.com/account/security

Gere uma senha de aplicativo, caso essa opção esteja disponível.

Servidor IMAP:

```text
imap.mail.yahoo.com:993
```

Algumas contas Yahoo não disponibilizam a geração de senhas
de aplicativo.

A compatibilidade com Yahoo ainda não foi homologada em uma
extração real. A autenticação via OAuth não está implementada.

### Outros provedores

Configure manualmente o servidor e a porta:

```dotenv
IMAP_HOST=imap.exemplo.com
IMAP_PORT=993
```

A compatibilidade depende do suporte IMAP e dos mecanismos
de autenticação disponibilizados pelo provedor.

## Executando localmente

### Requisitos

- Python 3.10 ou superior.
- pip.
- Acesso autorizado à conta de e-mail.
- Conexão com a internet.

O único pacote Python externo necessário é o `python-dotenv`.

### Windows

Instale as dependências:

```powershell
python -m pip install -r requirements.txt
```

Execute a aplicação:

```powershell
python main.py
```

### Windows com ambiente virtual (recomendado)

```powershell
python -m venv .venv
```

Instale as dependências no ambiente virtual:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Execute:

```powershell
.\.venv\Scripts\python.exe main.py
```

### Linux e macOS

Crie o ambiente virtual:

```bash
python3 -m venv .venv
```

Instale as dependências:

```bash
.venv/bin/python -m pip install -r requirements.txt
```

Execute:

```bash
.venv/bin/python main.py
```

### Erro de dependência

Caso seja apresentado o erro:

```text
ModuleNotFoundError: No module named 'dotenv'
```

Instale as dependências no mesmo ambiente Python utilizado
para executar a aplicação:

```bash
python -m pip install -r requirements.txt
```

As dependências instaladas dentro do Docker não são
compartilhadas com o Python instalado no computador.

## Executando com Docker

### Requisitos

- Docker.
- Docker Compose V2.
- Docker Desktop em execução, caso esteja utilizando Windows.
- Arquivo `.env` configurado.

Não é necessário instalar Python ou suas dependências
diretamente no computador.

### Construir a imagem

```bash
docker compose build
```

### Executar a aplicação

```bash
docker compose run --rm extrator
```

Caso APP_PASSWORD esteja vazio, informe a senha de aplicativo
quando solicitada no terminal.

O parâmetro `--rm` remove automaticamente o container após
o encerramento da aplicação.

### Construir e executar

Para construir a imagem e executar em um único comando:

```bash
docker compose run --rm --build extrator
```

Utilize esse comando após alterações no `main.py`,
no Dockerfile ou nas dependências.

Alterações apenas no `.env` não exigem reconstrução da imagem.

### Persistência dos dados

O Docker Compose utiliza um bind mount para compartilhar
o diretório de saída entre o container e o computador.

```yaml
services:
  extrator:
    build: .
    env_file:
      - .env
    environment:
      OUTPUT_PATH: /app/output
    volumes:
      - "${OUTPUT_PATH:-./output}:/app/output"
    stdin_open: true
    tty: true
```

O caminho configurado em OUTPUT_PATH corresponde ao diretório
no computador.

Internamente, o container utiliza `/app/output`.

Exemplo:

```dotenv
OUTPUT_PATH=C:/FotosEmail
```

```text
Computador                  Container

C:/FotosEmail      <---->   /app/output
```

As imagens, o banco SQLite e os logs permanecem no computador
mesmo após a remoção do container.

É possível alternar entre execução local e Docker utilizando
o mesmo diretório de saída, preservando o progresso.

Evite executar duas instâncias simultaneamente utilizando
o mesmo diretório e banco de progresso.

## Modos de execução

### Modo otimizado (recomendado)

```dotenv
FULL_SCAN=false
```

Utiliza análise MIME, filtragem de mensagens, extração seletiva
e fallback para download integral.

É o modo recomendado para grandes caixas de e-mail.

### Full Scan

```dotenv
FULL_SCAN=true
```

Desativa a filtragem e a extração seletiva, realizando o
download integral das mensagens pendentes.

Útil para:

- Validação da estratégia otimizada.
- Investigação de estruturas MIME desconhecidas.
- Comparação de desempenho.
- Verificação da completude da extração.

O Full Scan possui uma chave de checkpoint diferente
do modo otimizado.

Alterar esse parâmetro pode fazer com que mensagens
anteriormente processadas sejam analisadas novamente.

### Modo de teste

Para processar apenas os últimos 100 UIDs de cada pasta:

```dotenv
TEST_LIMIT=100
```

Para remover a limitação:

```dotenv
TEST_LIMIT=
```

As mensagens processadas durante o teste permanecem
registradas no SQLite.

## Organização dos arquivos

As imagens são organizadas automaticamente por ano.

```text
output/
├── 2006/
│   ├── familia.jpg
│   └── aniversario.png
├── 2015/
│   └── viagem.jpg
├── 2023/
│   ├── foto.jpg
│   └── foto_1.jpg
├── 2026/
│   └── imagem.png
├── extracao.log
└── progresso.sqlite3
```

O ano é obtido através da INTERNALDATE do servidor IMAP,
não necessariamente da data em que a fotografia foi tirada.

Os nomes originais são preservados quando possível.

Caso dois arquivos diferentes possuam o mesmo nome,
um sufixo numérico será acrescentado.

```text
foto.jpg
foto_1.jpg
foto_2.jpg
```

Imagens sem nome recebem um nome derivado do hash.

## Logs e monitoramento

Durante a execução, a aplicação registra:

- Quantidade de mensagens.
- Percentual de progresso.
- Velocidade média de processamento.
- Estimativa de tempo restante.
- Imagens salvas.
- Duplicatas identificadas.
- Erros de processamento.

Exemplo de resultado de uma extração otimizada:

```text
2749/2749 (100.0%) | 16.5 emails/s | ETA 0s
```

```python
{
    'processed': 2749,
    'skipped': 0,
    'downloaded': 136,
    'partial': 3,
    'filtered': 2610,
    'saved': 4,
    'duplicates': 0,
    'errors': 0
}
```

### Indicadores

| Indicador | Descrição |
| --- | --- |
| processed | Mensagens processadas com sucesso |
| skipped | Mensagens ignoradas pelo checkpoint |
| downloaded | Mensagens baixadas integralmente |
| partial | Mensagens com extração parcial |
| filtered | Mensagens descartadas pela triagem MIME |
| saved | Novas imagens gravadas |
| duplicates | Imagens repetidas identificadas na sessão |
| errors | Erros registrados durante o processamento |

Os contadores representam a sessão atual e são reiniciados
a cada execução.

O total de fotos únicas registradas é consultado diretamente
no SQLite e permanece disponível entre execuções.

O percentual de progresso representa mensagens visitadas,
incluindo mensagens ignoradas ou com erros.

## Retomando uma extração

Caso seja necessário interromper a aplicação, pressione:

```text
Ctrl+C
```

Para continuar, execute novamente:

```bash
python main.py
```

Ou utilizando Docker:

```bash
docker compose run --rm extrator
```

Não exclua o arquivo `progresso.sqlite3` caso queira preservar
o histórico de processamento e deduplicação.

## Reproduzindo o benchmark

Para realizar um novo benchmark sem interferência de
checkpoints anteriores, utilize diretórios separados.

### Extração otimizada

```dotenv
OUTPUT_PATH=./benchmark-optimized
FULL_SCAN=false
```

### Extração integral

```dotenv
OUTPUT_PATH=./benchmark-full
FULL_SCAN=true
```

Execute a aplicação uma vez para cada configuração.

### Execução incremental

Após finalizar a extração otimizada, execute novamente
utilizando o mesmo diretório e as mesmas regras.

Compare os resultados registrados nos arquivos de log.

Para validar a completude da extração, compare também
os conjuntos de hashes registrados no SQLite de cada
diretório.

A igualdade na quantidade de imagens, isoladamente,
não garante que os conjuntos de arquivos sejam idênticos.

## Segurança e privacidade

- Conexão IMAP protegida por SSL/TLS.
- Acesso às mensagens em modo somente leitura.
- Utilização de senhas de aplicativo.
- Credenciais configuradas por variáveis de ambiente.
- Armazenamento local das imagens.
- Nenhum envio de imagens para serviços externos.
- Nenhuma exclusão de mensagens no servidor de e-mail.

Nunca versione:

- Arquivos `.env`.
- Senhas de aplicativo.
- Bancos SQLite.
- Logs contendo informações pessoais.
- Imagens extraídas.

O `.gitignore` protege o diretório padrão `output/`.

Caso utilize outros diretórios de saída dentro do
repositório, adicione-os ao `.gitignore`.

## Limitações

- Não extrai imagens disponibilizadas apenas por links externos.
- Não extrai imagens contidas em arquivos compactados.
- Não interpreta anexos proprietários como winmail.dat.
- Estruturas MIME malformadas podem exigir tratamento adicional.
- A deduplicação considera igualdade binária, não similaridade visual.
- Arquivos existentes que não estejam registrados no SQLite
  não são indexados automaticamente.
- Não verifica continuamente a integridade dos arquivos já registrados.
- O contador de duplicatas não é acumulado entre sessões.
- Não possui suporte à autenticação OAuth.
- O processamento é sequencial, sem paralelismo.
- Mensagens grandes podem elevar o consumo de memória.
- A compatibilidade com Yahoo ainda precisa ser validada.

## Próximos passos

- Benchmark com caixas de e-mail de maior volume.
- Monitoramento do consumo de memória.
- Medição do volume de dados transferidos.
- Avaliação de processamento concorrente.
- Suporte à autenticação OAuth.

## Autor

**Caio Hernandes**

Estudante de Análise e Desenvolvimento de Sistemas — FATEC São Paulo.

GitHub: https://github.com/Caio-Hernandes