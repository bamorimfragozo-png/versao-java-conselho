# Documentação técnica — Conselho de Classe IFSP (Java)

Este documento explica a arquitetura, os arquivos, os fluxos e os pontos críticos do projeto para facilitar manutenção, depuração e revisão pelo TI.

## 1. Visão geral da arquitetura

O projeto é uma aplicação Java 21 empacotada como JAR executável. Ela possui três responsabilidades principais:

1. **Servidor web local/remoto**: expõe o dashboard e as APIs HTTP.
2. **Processamento de PDFs**: extrai dados de boletins e de apontamentos NAPNE.
3. **Persistência e sincronização**: grava `dados_alunos.json` localmente e opcionalmente sincroniza esse arquivo com o GitHub.

Fluxo resumido:

```text
Usuário envia PDFs pela tela /integracao
        |
        v
POST /api/processar-pdfs (multipart)
        |
        v
BoletimProcessor extrai alunos + dados NAPNE
        |
        v
DashboardServer mescla e salva dados_alunos.json
        |
        v
GitHubSync envia/baixa o JSON do repositório
        |
        v
integracao.html consome /api/dados e renderiza o dashboard
```

**Importante:** este repositório **não inclui PDFs**. Todo o processamento acontece a partir dos arquivos enviados pelo usuário na tela `/integracao`.

## 2. Arquivos do projeto

### 2.1 `pom.xml`

Define o projeto Maven.

- `groupId`: `br.sp`
- `artifactId`: `versao-java`
- `version`: `1.0.0`
- `packaging`: `jar`
- `mainClass`: `br.sp.dashboard.DashboardServer`
- Java: 21
- Dependências:
  - Apache PDFBox 3.0.3 — leitura de PDFs, texto e imagens.
  - Jackson 2.17.2 — JSON.
  - Picocli 4.7.6 — argumentos de linha de comando do processador.
- Plugin `maven-shade-plugin` gera um JAR único com dependências embutidas.

### 2.2 `Dockerfile`

- Primeiro estágio: usa Maven + JDK 21 para compilar o projeto.
- Segundo estágio: usa JRE 21 e copia apenas o JAR final.
- Copia `dados_alunos.json` para dentro da imagem.
- Expõe a porta `8080` e executa `java -jar app.jar`.

### 2.3 `render.yaml`

Configuração de deploy no Render.

- Serviço web com runtime Docker.
- `PORT=10000`.
- `GITHUB_REPO=bamorimfragozo-png/versao-java-conselho`.
- `GITHUB_TOKEN` é configurado como segredo (`sync: false`).
- `healthCheckPath` aponta para `/api/dados`.

### 2.4 `dados_alunos.json`

Arquivo de dados persistido. Ele pode ser uma lista simples de alunos ou um objeto com a chave `alunos`.

Formato típico de cada aluno:

```json
{
  "num_chamada": 1,
  "prontuario": "BT3043819",
  "nome": "Aluno Exemplo",
  "curso": "Técnico em Redes de Computadores",
  "turma": "20261.3.BTV.INT.RED.2014.1I",
  "frequencia": 92.5,
  "napne": true,
  "pneInfo": "Laudo NAPNE: ...",
  "deliberacao": "",
  "foto": "data:image/jpeg;base64,...",
  "disciplinas": [
    {
      "nome": "INT.12345 (ILPR) - Introdução à Programação",
      "b1": 8.5,
      "b2": 7.0,
      "b3": null,
      "b4": 9.0,
      "nucleo": "Técnico",
      "faltas": 2,
      "freq": 96.0
    }
  ]
}
```

Campos importantes:

- `prontuario`: chave principal usada para mesclar alunos.
- `napne`: booleano que indica se há registro NAPNE/PNE.
- `pneInfo`: texto exibido no parecer NAPNE.
- `acoesNapne`: lista de ações pedagógicas adicionadas pelo usuário.
- `deliberacao`: texto do conselho de classe.
- `disciplinas`: notas por bimestre, faltas e frequência.
- `foto`: imagem embutida em Base64, quando encontrada no PDF.

### 2.5 `src/main/resources/integracao.html`

Interface web principal.

- HTML + CSS + JavaScript em um único arquivo.
- Usa Bootstrap, Bootstrap Icons e Chart.js via CDN.
- Funcionalidades:
  - upload de PDFs de boletins;
  - upload opcional de PDF NAPNE;
  - seleção de aluno;
  - exibição de KPIs;
  - tabela de disciplinas;
  - gráficos de frequência, notas e evolução;
  - edição de `pneInfo`, `acoesNapne` e `deliberacao`;
  - salvamento automático no servidor.

### 2.6 `src/main/resources/manifest.webmanifest` e `icon.svg`

Arquivos auxiliares para instalação como app web/PWA.

## 3. `DashboardServer.java`

Classe principal do servidor.

### 3.1 Constantes e estado global

- `DADOS_JSON`: nome do arquivo de dados.
- `UPLOAD_DIR`: diretório temporário para uploads.
- `PDFs_BOLETINS` e `PDF_NAPNE`: nomes de PDFs usados pelo processamento inicial opcional. **Os arquivos não são distribuídos neste repositório**, então essa etapa simplesmente não encontra PDFs e segue sem dados até o primeiro upload.
- `MAPPER`: `ObjectMapper` do Jackson configurado para JSON indentado.
- `DADOS_LOCK`: trava usada para serializar leituras/gravações do JSON.

### 3.2 Inicialização (`main`)

Ordem de execução:

1. Verifica se `--processar-pdfs` foi passado.
2. Tenta baixar `dados_alunos.json` do GitHub.
3. Chama `garantirDados`, que tenta processar PDFs iniciais **se existirem** no diretório de trabalho ou no classpath. Como o repositório não inclui PDFs, na prática essa etapa só gera avisos e não altera nada.
4. Se for reprocessamento ou se não havia JSON remoto, envia o JSON ao GitHub.
5. Sobe o servidor HTTP na porta definida por `PORT` ou `8080`.

### 3.3 Rotas HTTP

- `GET /` e `GET /integracao` → `integracao.html`.
- `GET /api/dados` → retorna o JSON atual.
- `POST /api/dados` → salva uma nova lista de alunos.
- `POST /api/processar-pdfs` → recebe PDFs, processa e mescla os dados.
- `GET /manifest.webmanifest` e `GET /icon.svg` → recursos do PWA.

### 3.4 Processamento de PDFs via API

`apiProcessarPdfs` faz o seguinte:

1. Lê o corpo multipart.
2. Extrai boundary e partes.
3. Salva arquivos temporários.
4. Executa `BoletimProcessor.processar` para cada PDF de boletim.
5. Mescla o resultado com os dados atuais, salvo se `substituir=1`.
6. Grava `dados_alunos.json` e envia ao GitHub.
7. Remove os arquivos temporários.

### 3.5 Mesclagem de alunos

`mesclarAlunos` usa `prontuario` como chave principal.

Regras principais:

- Se o aluno não existir, ele é inserido.
- Se já existir, disciplinas novas são adicionadas sem duplicar nomes.
- Campos como `nome`, `curso`, `turma`, `frequencia` e `num_chamada` podem ser atualizados.
- `deliberacao`, `foto`, `acoesNapne` e `napne` são preservados quando já existem.
- `pneInfo` só é sobrescrito se estiver vazio e o novo registro tiver conteúdo.
- O resultado final é ordenado por `num_chamada` e depois por nome.

### 3.6 Leitura e gravação do JSON

- `carregarJson`: aceita tanto lista quanto objeto com `alunos`.
- `salvarJson`: grava JSON UTF-8 indentado e adiciona quebra de linha final.

### 3.7 Multipart

O servidor implementa um parser multipart mínimo, suficiente para o formulário do frontend.

Pontos de atenção:

- `extrairBoundary` encontra o boundary do `Content-Type`.
- `parseMultipart` separa headers e conteúdo de cada parte.
- `extrairParam` trata `name`, `filename` e `filename*`.
- `secureFilename` remove diretórios e caracteres inseguros.
- `salvarUpload` grava PDFs temporários com nome único (UUID) dentro de `uploads_tmp/`.

**Correção importante:** o parser tinha um erro de posicionamento que fazia com que **somente a primeira parte** do formulário fosse lida corretamente. As partes seguintes (`napne`, `substituir`, `turma`) tinham os headers corrompidos e eram ignoradas — ou seja, o PDF do NAPNE nunca chegava ao processador quando enviado pelo dashboard. A correção ajusta o avanço de posição para o início do boundary de cada parte.

## 4. `GitHubSync.java`

Sincroniza `dados_alunos.json` com o GitHub.

### 4.1 Configuração

Variáveis de ambiente:

- `GITHUB_TOKEN`
- `GITHUB_REPO`
- `GITHUB_BRANCH`
- `GITHUB_DATA_PATH`

Se token ou repositório não estiverem configurados, a classe vira no-op.

### 4.2 `pull`

- Faz `GET` no endpoint `contents` do GitHub.
- Se retornar 404, não havia arquivo remoto.
- Decodifica o conteúdo Base64 e grava no arquivo local.
- Retorna `true` se o arquivo remoto existia.

### 4.3 `push`

- Lê o arquivo local.
- Busca o SHA e o conteúdo remoto.
- Se o conteúdo remoto já for idêntico, não cria commit.
- Caso contrário, envia `PUT` com novo conteúdo Base64.

### 4.4 Segurança operacional

- O token nunca é exposto ao navegador.
- Falhas de rede/API geram log e não derrubam o servidor.
- O JSON remoto funciona como fonte central de dados entre execuções.

## 5. `BoletimProcessor.java`

Classe responsável pela extração dos dados dos PDFs.

### 5.1 Opções de linha de comando

- `-b/--boletim`: PDF de boletins, obrigatório.
- `-n/--napne`: PDF de NAPNE, opcional.
- `-t/--turma`: fallback de turma.
- `-o/--output`: arquivo JSON de saída.
- `--sem-fotos`: desativa extração de fotos.

### 5.2 Constantes e regex

- `TECNICAS`: siglas usadas para classificar disciplinas como técnicas.
- `CORRECOES_NOME`: corrige nomes de disciplinas quebrados pelo extrator.
- `PADRAO_DISCIPLINA`: extrai nome, sigla, notas, faltas e frequência.
- `PAT_PRONTUARIO`, `PAT_TURMA`, `PAT_FREQ`, `PAT_NOME_ALUNO`, `PAT_CURSO`: extraem campos do cabeçalho do boletim.
- `PAT_PNE`, `PAT_TRANSTORNO`, `PAT_SUPERDOTACAO`: extraem os campos do PDF NAPNE.
- `PAT_OBS`: extrai observações gerais.
- `PAT_URL`, `PAT_LINHA_SUAP`, `PAT_FRACAO`: limpam ruído do texto NAPNE.

### 5.3 Fluxo principal (`processar`)

1. Carrega o PDF NAPNE, se existir, em `dadosNapne`.
2. Abre o PDF de boletins com PDFBox.
3. Agrupa páginas por aluno.
4. Para cada grupo:
   - extrai nome, matrícula, turma, curso e frequência global;
   - verifica se o bloco contém disciplinas;
   - cria o objeto do aluno na primeira ocorrência;
   - adiciona as disciplinas encontradas;
   - associa o laudo NAPNE pelo prontuário, quando existir.
5. Retorna a lista final de alunos.

### 5.4 PDF NAPNE

`carregarDadosNapnePdf`:

- lê o texto completo do PDF;
- localiza prontuários `BT\d{7}`;
- divide o texto em blocos por prontuário;
- chama `extrairInfoNapneBloco` para cada bloco;
- monta um mapa `prontuario -> descrição`.

`extrairInfoNapneBloco` extrai:

- necessidades especiais;
- transtorno;
- superdotação;
- observações gerais;
- fallback textual quando os padrões específicos não são encontrados.

**Correção importante:** os padrões NAPNE foram ajustados para aceitar quebras de linha/espaços extras dentro dos rótulos, como `Necessidades Especiais` e `Tipo de Necessidade Especial`. Isso resolve casos em que o PDF quebra a frase em várias linhas e o regex antigo não encontrava o campo.

### 5.5 Fotos

- `agruparPaginasPorAluno` separa a primeira página de cada aluno das páginas de continuação.
- `ColetorImagens` captura imagens desenhadas na página.
- A foto escolhida é a maior imagem da primeira página que não se repete nas páginas seguintes, o que ajuda a evitar logos institucionais.
- `codificarImagem` converte a imagem para Base64.

### 5.6 Disciplinas

`extrairDisciplinas` aplica `PADRAO_DISCIPLINA` ao texto do aluno e monta objetos com:

- `nome`
- `b1`, `b2`, `b3`, `b4`
- `nucleo` (`Técnico` ou `Comum`)
- `faltas`
- `freq`

`tratarNota` converte `"-"` ou valores inválidos para `null`.

## 6. Fluxos de dados

### 6.1 Abertura do sistema

1. `DashboardServer.main` executa.
2. `GitHubSync.pull` tenta atualizar `dados_alunos.json` a partir do repositório.
3. `garantirDados` procura PDFs iniciais; como não existem no repositório, nada é processado.
4. O servidor HTTP é iniciado.
5. O navegador acessa `/integracao`.
6. O frontend chama `/api/dados`.
7. O usuário envia PDFs pela tela, e o fluxo de upload (seção 6.2) alimenta o sistema.

### 6.2 Upload de PDFs pelo dashboard

1. Usuário seleciona PDFs no frontend.
2. O frontend envia `POST /api/processar-pdfs`.
3. O backend salva temporariamente os arquivos.
4. `BoletimProcessor.processar` extrai os alunos.
5. `mesclarAlunos` combina com os dados existentes.
6. `salvarJson` grava o arquivo local.
7. `GitHubSync.push` envia ao GitHub.
8. O frontend recarrega os dados e atualiza a tela.

### 6.3 Edição manual no dashboard

1. Usuário altera `pneInfo`, `acoesNapne` ou `deliberacao`.
2. O frontend atualiza o objeto em memória.
3. `POST /api/dados` envia a lista completa.
4. O backend grava o JSON e sincroniza com o GitHub.

## 7. Pontos de atenção para manutenção

- **NAPNE não era lido pelo dashboard**: a causa raiz era o parser multipart que descartava todas as partes após a primeira. Corrigido — agora `napne`, `substituir` e `turma` são lidos corretamente.
- **NAPNE intermitente no PDF**: os padrões NAPNE também foram ajustados para tolerar quebras de linha/espaços extras nos rótulos.
- **Concorrência**: `DADOS_LOCK` evita que duas gravações simultâneas leiam o mesmo estado antigo e sobrescrevam uma à outra.
- **Upload temporário**: arquivos enviados via multipart são apagados ao final da requisição. O nome inclui UUID para evitar colisões.
- **Sem PDFs no repositório**: o processamento inicial automático não produz dados. O sistema depende do upload manual em `/integracao` ou de um `dados_alunos.json` já existente (local ou remoto).
- **GitHub opcional**: sem `GITHUB_TOKEN`/`GITHUB_REPO`, o sistema continua funcionando só com arquivo local.
- **JSON local vs remoto**: se o remoto falhar, o servidor usa o arquivo local. Se o arquivo local estiver desatualizado, pode parecer que o NAPNE “sumiu”.
- **Reprocessamento**: a flag `--processar-pdfs` só tem efeito se os PDFs esperados existirem no diretório de trabalho ou no classpath; sem eles, use o upload do dashboard.

## 8. Verificações executadas

- Compilação manual com `javac` usando as dependências do Maven local.
- Compilação da pasta `versao-java-conselho-clean` (sem PDFs) — OK.
- Processamento do PDF `BoletinsDuas2026.pdf` com o PDF NAPNE via linha de comando.
- Processamento dos mesmos PDFs via `POST /api/processar-pdfs` em servidor local — reproduziu o bug do multipart e validou a correção.
- Resultado validado: `2` alunos extraídos e `1` aluno marcado com `napne=true`, com `pneInfo` preenchido corretamente.

## 9. Recomendação sobre granularidade da documentação

Para TI, o ideal é manter este documento em nível de **método/bloco**, não linha por linha. Explicar cada linha de `integracao.html` ou dos regexes deixaria o documento extenso e difícil de manter. Quando surgir um erro específico, o TI pode usar este documento para localizar a classe/método e depois abrir o arquivo correspondente.
