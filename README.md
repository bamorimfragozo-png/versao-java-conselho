# Conselho de Classe IFSP — Versão Java

Aplicação web em Java para importar boletins em PDF, identificar alunos e dados do NAPNE, e manter um dashboard interativo para acompanhamento pedagógico.

Para uma explicação técnica detalhada de cada arquivo e fluxo, veja [DOCUMENTACAO_TECNICA.md](DOCUMENTACAO_TECNICA.md).

## O que o sistema faz

- Lê PDFs de boletins enviados pelo usuário e extrai alunos, turmas, disciplinas, notas, faltas e frequência.
- Lê um PDF complementar do NAPNE/SUAP e associa informações como necessidades especiais, transtorno, superdotação e observações.
- Mostra um dashboard web para consultar alunos, disciplinas, médias, frequência e pareceres NAPNE.
- Permite editar no navegador informações de NAPNE, ações pedagógicas e deliberações do conselho.
- Salva tudo em `dados_alunos.json` e pode sincronizar esse arquivo com o GitHub.

## Estrutura do projeto

- `pom.xml` — configuração Maven, Java 21 e dependências.
- `src/main/java/br/sp/dashboard/DashboardServer.java` — servidor HTTP e API do dashboard.
- `src/main/java/br/sp/dashboard/GitHubSync.java` — sincronização do JSON com o GitHub.
- `src/main/java/br/sp/readPDF/BoletimProcessor.java` — leitura dos PDFs e geração dos dados dos alunos.
- `src/main/resources/integracao.html` — interface web principal.
- `src/main/resources/manifest.webmanifest` e `icon.svg` — recursos do PWA.
- `dados_alunos.json` — arquivo de dados gerado/editado pelo sistema.
- `Dockerfile` e `render.yaml` — empacotamento e deploy.

**Nota:** os PDFs de exemplo **não** fazem parte do repositório. Os dados são sempre alimentados pelo upload feito na tela `/integracao`.

## Como executar

### Com Maven

```bash
mvn package -DskipTests
java -jar target/versao-java-1.0.0.jar
```

### Com Docker

```bash
docker build -t versao-java-conselho .
docker run -p 8080:8080 versao-java-conselho
```

## Acesso

- Dashboard: `http://localhost:8080/`
- Integração PDF: `http://localhost:8080/integracao`
- API de dados: `http://localhost:8080/api/dados`

## Variáveis de ambiente

- `PORT` — porta HTTP. Padrão: `8080`.
- `GITHUB_TOKEN` — token para sincronizar o JSON no GitHub.
- `GITHUB_REPO` — repositório no formato `owner/repo`.
- `GITHUB_BRANCH` — branch usada para o arquivo JSON. Padrão: `main`.
- `GITHUB_DATA_PATH` — caminho do JSON no repositório. Padrão: `dados_alunos.json`.

## Observações importantes

- O sistema foi ajustado para reconhecer os rótulos do NAPNE mesmo quando o PDF quebra palavras em várias linhas.
- As gravações no JSON agora usam uma trava interna para evitar que duas requisições simultâneas sobrescrevam dados uma da outra.
- Os PDFs são enviados manualmente pela tela de integração; não há PDFs embutidos no projeto.
- Se o NAPNE não aparecer após enviar os PDFs, processe novamente pela tela `/integracao` — o PDF do NAPNE é opcional, mas necessário para preencher `pneInfo`.
