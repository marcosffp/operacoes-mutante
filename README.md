<img width="1600" style="height:auto; border-radius: 12px;" alt="banner" src="image/banner.png" />

# 🧬 Calculadora Mutante: Teste de Mutação com StrykerJS

> Trabalho prático de análise da eficácia de uma suíte de testes por meio de **teste de mutação**: de 73,71% para **98,12%** de *mutation score*, sem alterar uma linha do código de produção.

**Curso:** Engenharia de Software
**Disciplina:** Teste de Software
**Aluno:** Marcos Alberto Ferreira Pinto
**Matrícula:** 854547
**Tema:** Análise de Eficácia de Testes com Teste de Mutação

![JavaScript](https://img.shields.io/badge/JavaScript-ES_Modules-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Jest](https://img.shields.io/badge/Jest-29-C21325?style=for-the-badge&logo=jest&logoColor=white)
![StrykerJS](https://img.shields.io/badge/StrykerJS-10-E74C3C?style=for-the-badge&logo=stryker&logoColor=white)
![Babel](https://img.shields.io/badge/Babel-preset--env-F9DC3E?style=for-the-badge&logo=babel&logoColor=black)
![Cobertura](https://img.shields.io/badge/Cobertura-100%25-brightgreen?style=for-the-badge&logo=jest&logoColor=white)
![Mutation Score](https://img.shields.io/badge/Mutation_Score-98%2C12%25-brightgreen?style=for-the-badge&logo=stryker&logoColor=white)

---

## Sumário

- [Visão geral](#-visão-geral)
- [Objetivos](#-objetivos)
- [Conceitos essenciais](#-conceitos-essenciais)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Como executar](#️-como-executar)
- [Resultados](#-resultados)
- [Evolução da suíte de testes](#-evolução-da-suíte-de-testes)
- [Mutantes equivalentes](#-mutantes-equivalentes)
- [Evidências](#-evidências)
- [Decisões e lições aprendidas](#-decisões-e-lições-aprendidas)
- [Referências bibliográficas](#-referências-bibliográficas)

---

## 📌 Visão geral

A biblioteca `src/operacoes.js` reúne **50 funções matemáticas** (aritmética, arrays, trigonometria, geometria, conversões de temperatura, predicados numéricos etc.). A suíte original tinha **50 testes, um por função**, e uma cobertura de código aparentemente boa. Mesmo assim, deixava passar muitos defeitos.

Para medir isso de forma objetiva, o projeto usa o **StrykerJS**: a ferramenta injeta pequenas falhas (*mutantes*) no código e verifica se os testes as detectam. Cada mutante que sobrevive aponta um teste fraco ou ausente.

| | Antes | Depois |
|---|---|---|
| Testes | 50 | **78** |
| Cobertura (statements / branches) | 85,41% / 58,82% | **100% / 100%** |
| Mutation score | 73,71% | **98,12%** |
| Mutantes vivos | 44 + 12 sem cobertura | **4** (todos equivalentes) |

> ✅ **Regra do trabalho respeitada:** `src/operacoes.js` é idêntico ao do repositório original. Toda a melhoria veio exclusivamente dos testes.

---

## 🎯 Objetivos

1. Medir a qualidade real da suíte original com **cobertura de código** e com **teste de mutação**, e comparar as duas métricas.
2. Analisar os mutantes sobreviventes (*survived*) e os sem cobertura (*no coverage*) e entender por que os testes originais não os detectaram.
3. Escrever testes novos que **matem** esses mutantes, justificando cada um.
4. Identificar os **mutantes equivalentes** e demonstrar, com evidência, que não podem ser mortos.
5. Documentar o processo e os resultados em um relatório técnico.

---

## 📚 Conceitos essenciais

| Conceito | Definição |
|---|---|
| **Mutante** | Cópia do código com uma pequena alteração sintática (ex.: `+` vira `-`, `>` vira `>=`, `true` vira `false`). |
| **Mutante morto** (*killed*) | Pelo menos um teste falha diante do mutante. É o resultado desejado. |
| **Mutante sobrevivente** (*survived*) | Todos os testes passam apesar da alteração. Indica teste fraco ou ausente. |
| **Sem cobertura** (*no coverage*) | Nenhum teste executa a linha mutada. |
| **Mutante equivalente** | Mutante que **não altera o comportamento observável** do programa. Nenhum teste consegue matá-lo. |
| **Mutation score** | Percentual de mutantes detectados pela suíte. Mede a capacidade de **detectar defeitos**, não apenas de **executar código**. |

> 🔗 **Conexão com a teoria:** cobertura mede quanto do código é *executado* pelos testes; o mutation score mede quanto do comportamento é efetivamente *verificado* pelas asserções. Uma suíte pode ter cobertura de 100% e ainda assim não conter nenhuma asserção útil.

---

## 📁 Estrutura do repositório

```
operacoes-mutante/
├── image/
│   ├── banner.png                    # Banner do README
│   └── banner-institucional.svg      # Banner do rodapé
├── src/
│   └── operacoes.js                  # Código testado (50 funções, NÃO modificado)
├── test/
│   └── operacoes.test.js             # 50 testes originais + 28 acrescentados
├── evidencias/
│   ├── prints/                       # Capturas de tela dos relatórios do Stryker
│   ├── stryker-inicial.html          # Relatório do Stryker: execução inicial
│   ├── stryker-inicial.json          # JSON da 1ª execução (IDs citados nos testes)
│   ├── stryker-final.html            # Relatório do Stryker: execução final
│   ├── cobertura-inicial.txt         # Saída do Jest --coverage (inicial)
│   ├── cobertura-final.txt           # Saída do Jest --coverage (final)
│   └── prova-equivalentes.js         # Prova empírica dos 4 mutantes equivalentes
├── relatorio/
│   ├── relatorio.pdf                 # Relatório final do trabalho
│   └── fonte/                        # Fonte editável (HTML + imagens)
├── stryker.conf.json                 # Configuração do StrykerJS
└── package.json                      # Scripts e dependências
```

---

## ⚙️ Como executar

### Pré-requisitos

- [Node.js](https://nodejs.org/) (versão LTS recomendada) e npm.

### Passo a passo

```bash
# 1. Clonar e entrar no projeto
git clone <url-do-repositorio>
cd operacoes-mutante

# 2. Instalar as dependências
npm install

# 3. Executar os testes (Jest)
npm test

# 4. Medir a cobertura de código
npm run coverage

# 5. Executar o teste de mutação (StrykerJS)
npm run mutate
```

| Script | Comando | O que faz |
|---|---|---|
| `npm test` | `jest` | Roda os 78 testes unitários. |
| `npm run coverage` | `jest --coverage` | Gera o relatório de cobertura (statements, branches, funções, linhas). |
| `npm run mutate` | `stryker run` | Gera os mutantes, roda a suíte contra cada um e produz os relatórios. |

> 📄 O relatório HTML interativo do Stryker é gerado em `reports/mutation/mutation.html`. A pasta `reports/` não é versionada; as versões de referência ficam em `evidencias/`.

### Configuração do Stryker

```json
{
  "packageManager": "npm",
  "reporters": ["html", "clear-text", "progress", "json"],
  "testRunner": "jest",
  "coverageAnalysis": "perTest",
  "mutate": ["src/**/*.js"],
  "jest": { "enableFindRelatedTests": false }
}
```

- `coverageAnalysis: "perTest"`: o Stryker registra quais testes cobrem cada mutante e executa **apenas esses**, o que acelera a execução.
- `mutate: ["src/**/*.js"]`: só o código de produção é mutado, nunca os testes.

---

## 📊 Resultados

Foram feitas **três execuções** do Stryker, que documentam a evolução da suíte.

| Execução | Testes | Cobertura (statements / branches) | Mutation score | Mutantes vivos |
|---|---|---|---|---|
| Inicial | 50 | 85,41% / 58,82% | 73,71% | 44 + 12 sem cobertura |
| Com 75 testes | 75 | 98,95% / 97,05% | 96,71% | 7 |
| **Final** | **78** | **100% / 100%** | **98,12%** | **4** |

Totais da execução final: **N = 213** mutantes gerados, **209 mortos** e **4 sobreviventes**. Nenhum mutante foi marcado como ignorado.

> 💡 **Observação importante:** a suíte inicial já tinha 85,41% de cobertura de statements, mas apenas 73,71% de mutation score. É a diferença entre *executar* o código e *verificar* o seu comportamento.

---

## 🧪 Evolução da suíte de testes

Foram acrescentados **28 testes** em `test/operacoes.test.js`. Cada um traz um comentário indicando **quais mutantes ele mata** (pelo ID da execução inicial, disponível em `evidencias/stryker-inicial.json`).

| Categoria | Funções envolvidas | O que os testes passaram a verificar |
|---|---|---|
| **Exceções** | `divisao`, `raizQuadrada`, `fatorial`, `maximoArray`, `minimoArray`, `inverso`, `medianaArray` | Condição que dispara o erro **e** o texto exato da mensagem. |
| **Fronteiras** | `isMaiorQue`, `isMenorQue`, `isEqual`, `isPar`, `isImpar`, `isDivisivel`, `isPrimo`, `clamp` | Valores iguais, limites exatos e também as respostas `false`, que os testes originais ignoravam. |
| **Fórmulas coincidentes** | `celsiusParaFahrenheit`, `fahrenheitParaCelsius` | Usar valores diferentes de 0 °C e 32 °F, pontos em que a fórmula original e o mutante dão o mesmo resultado. |
| **Mediana** | `medianaArray` | Ordenação do array de entrada e quantidade par de elementos. |
| **Bordas do JavaScript** | `clamp`, `produtoArray` | `-0` em `clamp` e o objeto `{ length: 0 }` em `produtoArray`. |

### Exemplo: por que a cobertura não basta

```js
// src/operacoes.js
function celsiusParaFahrenheit(celsius) { return (celsius * 9/5) + 32; }
```

O único teste original era `celsiusParaFahrenheit(0) === 32`. Um mutante que troque `*` por `/` (`(celsius / 9/5) + 32`) **sobrevive**, porque `0 * x` e `0 / x` valem ambos 0. A linha estava 100% coberta e a fórmula, não verificada. A correção foi testar `100 → 212`, `-40 → -40` e `37 → 98,6`, valores em que cada operador contribui com um resultado distinto.

---

## ♾️ Mutantes equivalentes

Restaram **4 mutantes vivos**, todos na **linha 19** de `fatorial`:

```js
if (n === 0 || n === 1) return 1;
```

| ID | Mutação |
|---|---|
| #31 | `if (false)` |
| #32 | `n === 0 \|\| n === 1` → `n === 0 && n === 1` |
| #33 | `(n === 0)` → `false` |
| #35 | `(n === 1)` → `false` |

Eles são **equivalentes ao original**: para `n = 0` e `n = 1`, o laço `for (let i = 2; i <= n; i++)` não executa nenhuma iteração e `resultado` já vale `1`. O `if` é, portanto, uma otimização redundante, e remover ou alterar essa condição não muda nenhum resultado observável.

Para não depender apenas do raciocínio, `evidencias/prova-equivalentes.js` compara a função original com cada um dos 4 mutantes sobre inteiros de 0 a 170 e sobre entradas exóticas (`-0`, `NaN`, `null`, `BigInt`, strings, objetos com `valueOf` etc.), incluindo o número de coerções de tipo:

```bash
node evidencias/prova-equivalentes.js
```

**Mutation score ajustado**, pela fórmula vista em aula, `100 × D / (N − E)`:

```
N = 213 (mutantes gerados)   E = 4 (equivalentes)   D = 209 (mortos)

100 × 209 / (213 − 4) = 100%
```

---

## 🖼️ Evidências

Tudo o que sustenta os números deste README está versionado em `evidencias/`:

| Arquivo | Conteúdo |
|---|---|
| `prints/1-inicial-resumo.png` | Resumo do Stryker na execução inicial (73,71%). |
| `prints/1-inicial-clamp-temperaturas.png` | Mutantes vivos em `clamp` e nas conversões de temperatura. |
| `prints/1-inicial-isMaiorQue-mediana.png` | Mutantes vivos em `isMaiorQue` e `medianaArray`. |
| `prints/2-com-75-testes-resumo.png` | Resumo intermediário (96,71%). |
| `prints/3-final-resumo.png` | Resumo final (98,12%). |
| `prints/3-final-fatorial-linha-19.png` | Os 4 mutantes equivalentes em `fatorial`. |
| `stryker-inicial.html` / `stryker-final.html` | Relatórios interativos completos. |
| `stryker-inicial.json` | Dados brutos da 1ª execução (IDs citados nos testes). |
| `cobertura-inicial.txt` / `cobertura-final.txt` | Saída do `jest --coverage`. |
| `prova-equivalentes.js` | Script que verifica a equivalência dos 4 mutantes. |

O relatório completo do trabalho está em [`relatorio/relatorio.pdf`](relatorio/relatorio.pdf); a fonte editável fica em `relatorio/fonte/`.

---

## 🧠 Decisões e lições aprendidas

- **Cobertura é condição necessária, não suficiente.** Subir de 58,82% para 100% de branches ajudou, mas o ganho de qualidade veio de asserções mais precisas.
- **Teste a resposta negativa.** Muitos mutantes sobreviveram porque só havia testes para o caso `true` de predicados como `isPar` e `isMaiorQue`.
- **Valores "bonitos" escondem defeitos.** `0`, `1` e `32` fazem diferentes operadores aritméticos coincidirem. Prefira valores que distingam as operações.
- **Mensagens de erro são comportamento.** Verificar apenas `toThrow()` deixa passar mutantes que trocam o texto por `""`.
- **Nem todo mutante deve ser morto.** Os 4 restantes são equivalentes; forçar um teste para eles seria impossível ou artificial, e a decisão foi **documentar e provar** em vez de ignorá-los com `// Stryker disable`.

---

## 📚 Referências Bibliográficas

STRYKER MUTATOR. **StrykerJS Documentation**. Disponível em: https://stryker-mutator.io/docs/stryker-js/introduction/. Acesso em: 2026.

STRYKER MUTATOR. **Mutant states and metrics**. Disponível em: https://stryker-mutator.io/docs/mutation-testing-elements/mutant-states-and-metrics/. Acesso em: 2026.

OPENJS FOUNDATION. **Jest Documentation**. Disponível em: https://jestjs.io/docs/getting-started. Acesso em: 2026.

JIA, Y.; HARMAN, M. **An Analysis and Survey of the Development of Mutation Testing**. IEEE Transactions on Software Engineering, v. 37, n. 5, p. 649-678, 2011.

DEMILLO, R. A.; LIPTON, R. J.; SAYWARD, F. G. **Hints on Test Data Selection: Help for the Practicing Programmer**. IEEE Computer, v. 11, n. 4, p. 34-41, 1978.

---

---

<div align="center">
  <img width="70%" alt="pucminas" src="image/banner-institucional.svg"/>
</div>
<p align="center">Fonte do banner: <a href="https://github.com/joaopauloaramuni">João Paulo Carneiro Aramuni</a></p>

---
