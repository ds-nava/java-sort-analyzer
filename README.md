# Java Sort Analyzer

[![Build & Package](https://github.com/ds-nava/java-sort-analyzer/actions/workflows/build-release.yml/badge.svg)](https://github.com/ds-nava/java-sort-analyzer/actions/workflows/build-release.yml)
![Java](https://img.shields.io/badge/Java-17%20LTS-0f766e?style=flat-square&logo=openjdk&logoColor=white)
![UI](https://img.shields.io/badge/UI-Swing%20%2B%20FlatLaf%20%2B%20Java%202D-1d4ed8?style=flat-square)
![Dependencies](https://img.shields.io/badge/Algoritmos-Zero%20Deps%20(UI%3A%20FlatLaf)-10b981?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-475569?style=flat-square)

Aplicação desktop em **Java 17 (Swing + FlatLaf + Java 2D)** para **análise comparativa de desempenho** e **visualização animada** de algoritmos clássicos de ordenação, com interface moderna em **tema claro/escuro** e tipografia **Inter**.

> **Contexto do Projeto:** desenvolvido como projeto acadêmico de **Ciência da Computação**, inspirado no desafio real de **geoprocessamento e catalogação de imagens de satélite da Floresta Amazônica** (~100.000 imagens geradas a cada 24 horas para fiscalização ambiental).

---

## Interface Gráfica

![Análise e Catálogo — Java Sort Analyzer](docs/screenshots/aba1-analise-catalogo.png)

<table>
  <tr>
    <td width="50%">
      <img src="docs/screenshots/aba2-visualizador-animado.png" alt="Visualizador Animado" />
      <p align="center"><sub><b>Aba 2:</b> Visualizador Animado (Modo Individual e Corrida Simultânea)</sub></p>
    </td>
    <td width="50%">
      <img src="docs/screenshots/aba3-bateria-benchmark.png" alt="Bateria de Benchmark" />
      <p align="center"><sub><b>Aba 3:</b> Bateria de Benchmark Automatizada (CSV e PNG)</sub></p>
    </td>
  </tr>
</table>

> A aplicação conta com alternância instantânea entre **Tema Claro** e **Tema Escuro** no cabeçalho superior.

---

## Principais Funcionalidades

- **Interface Moderna (FlatLaf + Tema Claro/Escuro):**
  - Alternância instantânea entre tema claro e tema escuro diretamente no cabeçalho (`Tema Escuro` / `Tema Claro`), tipografia **Inter** (`flatlaf-fonts-inter`), identidade visual *Teal + Slate* e paleta de cores canônica por algoritmo compartilhada entre tabelas, gráficos e visualizador.
- **Análise & Catálogo (Aba 1):**
  - **3 fontes de dados:** gerador interno determinístico (até `500.000` registros, com preset de `100.000` imagens/24h e *seed* configurável), importação de arquivos externos `.csv` / `.txt` (detecção automática de catálogo completo ou lista numérica simples + relatório de linhas inválidas) e entrada manual direta.
  - **Medição isolada:** todos os algoritmos ordenam cópias idênticas da mesma base, com cronômetro via `System.nanoTime()` exclusivamente ao redor da ordenação (excluindo leitura, geração, clonagem e exibição) e autoverificação automática pós-ordenação.
  - **Tabelas paginadas Antes e Depois:** inspeção fluida de `100.000+` registros sem travar a interface e exportação do **catálogo ordenado em CSV**.
  - **Gráfico Java 2D nativo:** alternância entre escala linear e logarítmica + exportação em **PNG** de alta resolução (`1200×620`).
- **Visualizador Animado (Aba 2):**
  - **Modo Individual:** reprodução passo a passo (`▶ Iniciar`, `⏸ Pausar`, `‹ Passo`, `Passo ›`, `Reiniciar`, `Nova Sequência`), controle de quantidade de barras (10–150) e velocidade, escolha de cenários e contadores ao vivo de comparações e movimentações.
  - **Modo Corrida Simultânea:** grade 2×3 com os **5 algoritmos disputando sobre a mesma sequência inicial** (15–100 barras) e placar de chegada em tempo real na 6ª célula.
- **Bateria de Benchmark (Aba 3):**
  - Execução em segundo plano (`SwingWorker`) da matriz de tamanhos (`1.000`, `10.000`, `50.000`, `100.000`) × 4 cenários (*Aleatório*, *Já Ordenado*, *Inversamente Ordenado* e *Semi-Ordenado*) com aquecimento da JVM (*warm-up*), repetições inteligentes configuráveis (`1 rep.` para `O(n²)` ≥ 25k ou repetições uniformes), barra de progresso, cancelamento seguro, gráfico filtrável por tamanho/cenário e exportação das métricas em **CSV** e do gráfico em **PNG**.

---

## Algoritmos Implementados

| Algoritmo | Melhor Caso | Caso Médio | Pior Caso | Memória Auxiliar | Estável |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Bubble Sort** *(parada antecipada)* | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Sim |
| **Insertion Sort** | $O(n)$ | $O(n^2)$ | $O(n^2)$ | $O(1)$ | Sim |
| **Merge Sort** *(buffer único)* | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(n)$ | Sim |
| **Quick Sort** *(Mediana de 3 + Hoare)* | $O(n \log n)$ | $O(n \log n)$ | $O(n^2)$ | $O(\log n)$ | Não |
| **Heap Sort** *(iterativo in-place)* | $O(n \log n)$ | $O(n \log n)$ | $O(n \log n)$ | $O(1)$ | Não |

> **Notas de implementação:** o `Merge Sort` inclui verificação antecipada (`dados[meio] <= dados[meio + 1]`) que evita intercalações desnecessárias em subvetores já ordenados (reduzindo o custo prático no cenário *Já Ordenado* para comportamento linear $O(n)$), e o `Quick Sort` aplica eliminação de recursão de cauda sempre na menor partição para garantir pilha limitada a $O(\log n)$.

---

## Resultados do Benchmark Oficial

Valores registrados em [`docs/resultados/benchmark_uniforme.csv`](docs/resultados/benchmark_uniforme.csv) (`seed = 42`, critério `ID da Imagem`, média aritmética de **3 execuções uniformes** em todas as células da matriz e *warm-up* prévio da JVM em Linux `amd64` / OpenJDK 21).

### Volume diário completo — `n = 100.000` registros (24h)

| Algoritmo | Aleatório | Já Ordenado | Inversamente Ordenado | Semi-Ordenado (90%) |
| :--- | ---: | ---: | ---: | ---: |
| **Bubble Sort** | 73.140,38 ms | **1,86 ms** | 51.847,68 ms | 32.366,53 ms |
| **Insertion Sort** | 19.610,21 ms | 2,81 ms | 44.269,43 ms | 1.793,52 ms |
| **Merge Sort** | 56,00 ms | 5,22 ms | 43,59 ms | 15,52 ms |
| **Quick Sort (Mediana de 3)** | **31,62 ms** | 9,15 ms | **12,74 ms** | **8,84 ms** |
| **Heap Sort** | 48,54 ms | 32,28 ms | 43,41 ms | 28,49 ms |

No cenário aleatório com `100.000` imagens, o **Quick Sort (`31,62 ms`)** foi **~2.313× mais rápido** que o **Bubble Sort (`73,14 s`)**.

<details>
<summary>Ver também: amostra para <code>n = 10.000</code> registros</summary>

| Algoritmo | Aleatório | Já Ordenado | Inversamente Ordenado | Semi-Ordenado (90%) |
| :--- | ---: | ---: | ---: | ---: |
| **Bubble Sort** | 407,04 ms | **0,06 ms** | 340,43 ms | 188,90 ms |
| **Insertion Sort** | 98,91 ms | 0,08 ms | 199,13 ms | 11,19 ms |
| **Merge Sort** | 4,43 ms | 0,11 ms | 1,20 ms | 0,99 ms |
| **Quick Sort (Mediana de 3)** | **2,10 ms** | 0,87 ms | **0,48 ms** | **0,59 ms** |
| **Heap Sort** | 3,16 ms | 2,02 ms | 1,95 ms | 2,20 ms |

</details>

<table>
  <tr>
    <td width="50%">
      <img src="docs/resultados/figuras/escalabilidade_aleatorio_log.png" alt="Escalabilidade Log-Log (Cenário Aleatório)" />
      <p align="center"><sub>Escalabilidade de 1.000 a 100.000 imagens em escala log-log (Aleatório)</sub></p>
    </td>
    <td width="50%">
      <img src="docs/resultados/figuras/barras_100k_aleatorio_log.png" alt="Comparativo 100k em Escala Log" />
      <p align="center"><sub>Comparativo em n = 100.000 no gráfico nativo Java 2D (Escala Log)</sub></p>
    </td>
  </tr>
</table>

> Todas as 9 figuras do benchmark oficial estão disponíveis em [`docs/resultados/figuras/`](docs/resultados/figuras/). Os tempos absolutos variam conforme o hardware e a JVM utilizada; para reproduzir no seu computador, utilize a Aba 3 ou o modo `--benchmark` abaixo.

---

## Como Compilar e Executar

### Requisitos
- **JDK 17 ou superior** (os algoritmos e a suíte de testes não possuem dependências externas; a interface utiliza `FlatLaf 3.5.4` e `flatlaf-fonts-inter 4.1`, baixados automaticamente pelo Maven ou pelos scripts de build na primeira execução — após o cache em `.deps/` ou `~/.m2`, os builds seguintes funcionam offline).

### Build recomendado (scripts automáticos)
Os scripts detectam o **Maven** automaticamente (ou usam `javac + jar` como *fallback* caso o Maven não esteja instalado), executam a suíte de testes e geram o `.jar` autocontido em `dist/`:

**Linux / macOS:**
```bash
./scripts/build.sh
java -jar dist/java-sort-analyzer.jar
```

**Windows (Prompt de Comando):**
```bat
scripts\build.bat
java -jar dist\java-sort-analyzer.jar
```

### Build direto com Maven
```bash
mvn package
java -jar target/java-sort-analyzer.jar
```
> *Nota:* `mvn package` empacota o JAR em `target/java-sort-analyzer.jar`, mas não executa `SuiteTestes` automaticamente (veja a seção de testes abaixo).

### Modo Linha de Comando (CLI)
*(Substitua `dist/java-sort-analyzer.jar` por `target/java-sort-analyzer.jar` caso tenha compilado diretamente com `mvn package`.)*

```bash
# Gerar arquivos de teste externos (1k, 10k, 100k registros + lista simples + arquivo com erros)
java -jar dist/java-sort-analyzer.jar --gerar-dados dados-gerados

# Executar bateria de benchmark headless (1k a 100k) e salvar CSV
java -jar dist/java-sort-analyzer.jar --benchmark resultados/benchmark.csv

# Executar bateria completa com metodologia uniforme (3 repetições em todos os testes)
java -jar dist/java-sort-analyzer.jar --benchmark resultados/benchmark.csv --uniforme

# Executar bateria rápida (1k, 5k e 10k)
java -jar dist/java-sort-analyzer.jar --benchmark resultados/benchmark_rapido.csv --rapido

# Exibir ajuda da linha de comando
java -jar dist/java-sort-analyzer.jar --help
```

---

## Testes Automatizados

A suíte [`SuiteTestes.java`](src/test/java/com/sortanalyzer/SuiteTestes.java) reúne **9 verificações automatizadas** sem dependência de framework externo:
- Casos de borda (vetor vazio, 1 elemento, 2 elementos e todos iguais) nos 5 algoritmos;
- Matriz completa: 5 algoritmos × 4 cenários × 3 critérios de ordenação;
- Preservação de estabilidade (`Bubble Sort`, `Insertion Sort` e `Merge Sort`);
- Escala de `100.000` itens ordenados e inversos (validando ausência de `StackOverflowError`);
- Determinismo de `GeradorDados` com *seed* fixa e validação da entrada manual;
- Leitura flexível de `.csv`/`.txt`, relatório de linhas inválidas e rejeição de arquivo vazio;
- Motor de benchmark (`ExecutorBenchmark`, `BateriaBenchmark` e repetições inteligentes/uniformes);
- Visualizador animado: avanço até o fim e retrocesso exato passo a passo para todos os 5 algoritmos;
- Exportação *headless* de gráfico Java 2D em PNG.

**Como executar:**
- Automaticamente ao rodar `./scripts/build.sh` (Linux/macOS) ou `scripts\build.bat` (Windows); ou
- Diretamente após `mvn package`:

```bash
# Linux / macOS
java -Djava.awt.headless=true -cp "target/java-sort-analyzer.jar:target/test-classes" com.sortanalyzer.SuiteTestes
```

```bat
REM Windows (Prompt de Comando)
java -Djava.awt.headless=true -cp "target\java-sort-analyzer.jar;target\test-classes" com.sortanalyzer.SuiteTestes
```

---

## Empacotamento Nativo (`jpackage`) e Releases

Para distribuir a aplicação sem exigir que o usuário final tenha o Java instalado:

- **Windows:** execute `scripts\package-windows.bat` em um ambiente Windows com JDK 17+ (gera a pasta portátil `dist\package-windows\JavaSortAnalyzer\` contendo `JavaSortAnalyzer.exe` e o runtime Java embutido).
- **Linux:** execute `./scripts/package-linux.sh` (gera `dist/package-linux/JavaSortAnalyzer/bin/JavaSortAnalyzer`).
- **CI/CD & GitHub Releases:** o workflow [`.github/workflows/build-release.yml`](.github/workflows/build-release.yml) compila e executa os testes em pushes e pull requests na branch `main`, gera os artefatos (`.jar` e pacote portátil Windows `.zip`) e publica automaticamente uma **GitHub Release** com ambos os anexos sempre que uma tag de versão (`v*`, ex.: `git tag v1.0.0 && git push origin v1.0.0`) é enviada.

---

## Documentação Adicional

- [Arquitetura e Metodologia Técnica](docs/ARCHITECTURE.md)
- [Resultados Oficiais do Benchmark (`benchmark_uniforme.csv`)](docs/resultados/benchmark_uniforme.csv)
- [Gráficos de Escalabilidade e Comparativos (`docs/resultados/figuras/`)](docs/resultados/figuras/)
- [Arquivos didáticos prontos para importação (`dados-exemplo/`)](dados-exemplo/)

## Licença

Distribuído sob a licença [MIT](LICENSE).
