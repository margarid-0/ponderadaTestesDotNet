# Pondareda de Testes

Este repositório reúne três conjuntos de testes automatizados em **.NET 8 / C#**, cobrindo
testes de unidade (xUnit), testes com *mock* (Moq + FluentAssertions) e testes de
comportamento/BDD (SpecFlow).

## Estrutura

```
DotNet5-MSTest/
├── Temperatura/
│   ├── Temperatura/                                  # Código-fonte: conversor de temperatura
│   └── Temperatura.Testes/                           # Testes de unidade (xUnit) do conversor
├── ConsultaCredito/
│   ├── ConsultaCredito/                              # Código-fonte: análise de crédito por CPF
│   └── ConsultaCredito.Testes/                       # Testes com mock (Moq + FluentAssertions)
├── JurosCompostos/
│   ├── APIFinancas/                                  # API Web + cálculo de juros compostos
│   └── APIFinancas.Especificacoes/                   # Testes de comportamento (SpecFlow / Gherkin)
└── images/                                           # Prints da execução dos testes
```

Cada pasta `*.Testes` / `*.Especificacoes` referencia o projeto de produção correspondente
via `ProjectReference` (caminhos relativos) e possui seu próprio arquivo `.sln`.

## Pré-requisitos

- **.NET SDK 8.0** ou superior (`dotnet --version`).
- Os runtimes que aparecem em `dotnet --list-runtimes`.
  > Observação: o projeto `APIFinancas` depende do *shared framework* **ASP.NET Core**.
  > Caso você só tenha o ASP.NET Core 9 instalado (e não o 8), o
  > `APIFinancas.Especificacoes.csproj` usa `<RollForward>Major</RollForward>`
  > para rodar o test host no runtime mais novo disponível — não é preciso instalar nada.

## Como rodar os testes

A partir da raiz do repositório:

```bash
# Conversor de temperatura (xUnit)
dotnet test Temperatura/Temperatura.Testes

# Análise de crédito (Moq + FluentAssertions)
dotnet test ConsultaCredito/ConsultaCredito.Testes

# Juros compostos (SpecFlow / BDD)
dotnet test JurosCompostos/APIFinancas.Especificacoes
```

Para rodar todos de uma vez (bash/zsh):

```bash
for d in \
  Temperatura/Temperatura.Testes \
  ConsultaCredito/ConsultaCredito.Testes \
  JurosCompostos/APIFinancas.Especificacoes
do
  echo "===== $d ====="
  dotnet test "$d"
done
```

Resultado esperado (17 testes no total):

| Projeto                     | Testes | Status |
|-----------------------------|:------:|:------:|
| Temperatura.Testes          |   6    | Passou |
| ConsultaCredito.Testes      |   4    | Passou |
| APIFinancas.Especificacoes  |   7    | Passou |

---

## Como corrigi os testes que não estavam passando

Quando rodei os testes pela primeira vez, **nenhum** deles executava. Encontrei dois tipos
de problema: (A) **infraestrutura/pacotes desatualizados** e (B) um **bug de lógica plantado**
no cálculo de juros compostos. Abaixo está o que fiz em cada caso.

### A) Pacotes e framework desatualizados (bloqueavam toda a execução)

Todos os projetos tinham como alvo o **`net5.0`**, que está fora de suporte e cujo runtime
nem estava instalado na máquina. Além disso, o test host falhava com o erro:

```
Não foi possível 'dotnet' o host para a 'X64' configuração.
```

Isso acontecia porque o `Microsoft.NET.Test.Sdk 16.7.1` e o `xunit.runner.visualstudio 2.4.3`
eram antigos e tentavam subir o host de testes em **x64**, enquanto a máquina é **arm64**
(Apple Silicon). Para corrigir, atualizei todos os `.csproj`:

| Item                                | Antes      | Depois    |
|-------------------------------------|------------|-----------|
| `TargetFramework`                   | `net5.0`   | `net8.0`  |
| `Microsoft.NET.Test.Sdk`            | `16.7.1`   | `17.11.1` |
| `xunit`                             | `2.4.1`    | `2.9.2`   |
| `xunit.runner.visualstudio`         | `2.4.3`    | `2.8.2`   |
| `coverlet.collector`                | `1.3.0`    | `6.0.2`   |
| `Moq`                               | `4.15.2`   | `4.20.72` |
| `FluentAssertions`                  | `5.10.3`   | `6.12.2`* |
| `SpecFlow.xUnit`                    | `3.5.14`   | `3.9.74`  |
| Pacotes ASP.NET Core / Swashbuckle  | `5.x`      | `8.x`     |

> \* Mantive o **FluentAssertions na 6.12** de propósito: a versão 7+ passou a exigir
> licença comercial paga. A 6.12 é a última versão gratuita/open-source.

Duas correções adicionais que a atualização exigiu:

1. **`ConsultaCredito.Testes/TestesAnaliseCredito.cs`** — a chamada `.Throws(new (...))`
   ficou **ambígua** no Moq 4.20, porque a nova versão adicionou o overload
   `Throws(Delegate)` além do `Throws(Exception)`. Tornei o tipo explícito:

   ```csharp
   // antes
   .Throws(new ("Testando erro de comunicação"));
   // depois
   .Throws(new Exception("Testando erro de comunicação"));
   ```

2. **`APIFinancas.Especificacoes.csproj`** — adicionei `<RollForward>Major</RollForward>`
   para o test host (net8.0) rodar no runtime ASP.NET Core 9 disponível na máquina.

### B) Bug de lógica plantado no cálculo de juros compostos

Depois de resolver a infraestrutura, 5 dos 7 cenários do SpecFlow ainda falhavam — mas por um
**motivo diferente**, não relacionado a pacotes. Em `APIFinancas/CalculoFinanceiro.cs` havia um
erro deixado de propósito (marcado com o comentário `// Simulação de falha`): o método retornava
o valor **sem arredondar**, enquanto os cenários `.feature` esperam o valor com **2 casas decimais**.

```csharp
// antes (retornava 30598,879541479018 em vez de 30598,88)
return valorEmprestimo * Math.Pow(1 + (percTaxa / 100), numMeses); // Simulação de falha
//return Math.Round(
//    valorEmprestimo * Math.Pow(1 + (percTaxa / 100), numMeses), 2);

// depois
return Math.Round(
    valorEmprestimo * Math.Pow(1 + (percTaxa / 100), numMeses), 2);
```

Com o `Math.Round(..., 2)`, os 7 cenários passaram a bater com os valores esperados.

> Curiosidade: o mesmo padrão de "Simulação de falha" existe em
> `Temperatura/ConversorTemperatura.cs`, porém lá a linha com bug já estava comentada e a
> versão correta (com `Math.Round`) ativa — ou seja, aquele já vinha corrigido.

---

## O que cada conjunto de testes realmente testa

### 1. `Temperatura.Testes` — conversão de Fahrenheit para Celsius

Testa o método `ConversorTemperatura.FahrenheitParaCelsius`, que aplica a fórmula
`(F - 32) / 1.8` arredondada para 2 casas. Usa um **`[Theory]`** do xUnit com 6 conjuntos de
dados (`[InlineData]`), validando que cada entrada em Fahrenheit produz o Celsius esperado:

| Fahrenheit | Celsius esperado |
|-----------:|-----------------:|
| 32         | 0                |
| 47         | 8.33             |
| 86         | 30               |
| 90.5       | 32.5             |
| 120.18     | 48.99            |
| 212        | 100              |

São **6 testes** (um por linha de dados).

Print do terminal:

![Resultado dos testes xUnit](images/xunit_test_run.png)

### 2. `ConsultaCredito.Testes` — análise de crédito por CPF (com mock)

Testa `AnaliseCredito.ConsultarSituacaoCPF`, que consulta um serviço externo
(`IServicoConsultaCredito`) e classifica a situação do CPF. Como o serviço externo não existe
de verdade, ele é **simulado com Moq** (`MockBehavior.Strict`), e cada teste configura o mock
para um cenário diferente. As asserções usam **FluentAssertions** (`.Should().Be(...)`).

São **4 testes**, um para cada estado possível do enum `StatusConsultaCredito`:

| Teste                        | Cenário simulado no mock                | Resultado esperado          |
|------------------------------|-----------------------------------------|-----------------------------|
| `TestarCPFInvalidoMoq`       | serviço retorna `null`                  | `ParametroEnvioInvalido`    |
| `TestarErroComunicacaoMoq`   | serviço lança exceção                   | `ErroComunicacao`           |
| `TestarCPFSemPendenciasMoq`  | serviço retorna lista vazia             | `SemPendencias`             |
| `TestarCPFInadimplenteMoq`   | serviço retorna lista com 1 pendência   | `Inadimplente`              |

Ou seja: validam a **regra de decisão** da análise de crédito, isolada da implementação real
do serviço de consulta.

Print do terminal:

![Resultado dos testes Moq + FluentAssertions](images/moq_test_run.png)

### 3. `APIFinancas.Especificacoes` — cálculo de juros compostos (BDD/SpecFlow)

Testes de comportamento escritos em **Gherkin** (`CalculoJurosCompostos.feature`), em português,
que exercitam `CalculoFinanceiro.CalcularValorComJurosCompostos` — a fórmula de juros compostos
`valor × (1 + taxa)^meses`, arredondada para 2 casas.

Cada cenário segue o padrão **Dado / Quando / Então**:

- **Dado** o valor do empréstimo, o número de meses e a taxa mensal;
- **Quando** o cálculo é solicitado;
- **Então** o valor final deve ser igual ao esperado.

São **7 cenários** (`SimulacaoJurosCompostos01` a `07`) com combinações diferentes de valor,
prazo e taxa — por exemplo: R$ 11.937,28 por 24 meses a 4% ao mês → **R$ 30.598,88**.
As ligações entre o texto Gherkin e o código C# ficam em `CalculoJurosCompostosStepDefinition.cs`.

Print do terminal:

![Resultado dos testes SpecFlow](images/specflow_test_run.png)
