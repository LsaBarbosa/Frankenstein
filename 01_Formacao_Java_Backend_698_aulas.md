# Formação Java Backend — do fundamento à arquitetura de software

**Trilha de aulas para desenvolvedores Java com experiência profissional, em preparação para entrevistas sênior e evolução para arquitetura.**

Base: material original de revisão fornecido pelo estudante. A ordem, os 25 capítulos, os 698 itens e as referências existentes foram preservados. Cada item ganhou um cenário ou atividade específica para desenvolver raciocínio técnico, não apenas decorar uma definição.

## Como estudar

- Cada aula possui um código estável `capítulo.aula` e pode ser estudada em uma conversa ou branch independente.
- **Conceito e fundamento:** síntese técnica original; ponto de partida para a explicação do professor.
- **Aplicação e atividade:** cenário individual, experimento ou problema de design. São propostas de estudo, não resultados de testes já executados.
- **Verificação de domínio:** ao terminar cada atividade, explique o mecanismo, o resultado esperado, uma limitação e, quando aplicável, uma alternativa. Em aulas de revisão, sintetize e responda como em entrevista.
- Execute os exemplos em ambiente de desenvolvimento, com Java 17 como base de compatibilidade quando pertinente e Java 21/25 para recursos mais recentes, conforme o tópico. Recursos dependentes de versão, banco ou infraestrutura devem ser conferidos na documentação correspondente. Exemplos de comandos e fragmentos não são aplicações completas.
- Use o arquivo `02_Instrucoes_do_professor_Java.md` para condução interativa: explicação aprofundada, exemplos, exercício, avaliação, revisão e handoff entre branches.

<a id="sumario-geral"></a>

## Sumário Geral

### Etapa 1 — Java, orientação a objetos e design

- [01. Fundamentos de Java](#java-fundamentos-sumario)
- [02. Programação Orientada a Objetos em Java](#java-programacao-orientada-a-objetos-em-java-sumario)
- [03. Java Collections](#java-java-collections-sumario)
- [04. Java Funcional e APIs Modernas](#java-funcional-sumario)
- [05. SOLID e Princípios de Design](#design-solid-sumario)
- [06. Design Patterns — Padrões de Projeto](#design-patterns-sumario)

### Etapa 2 — Execução, concorrência e build

- [07. JVM Memory & Garbage Collection](#java-jvm-memory-garbage-collection-sumario)
- [08. Concorrência em Java](#java-concorrencia-em-java-sumario)
- [09. Build e Dependências — Maven e Gradle](#build-dependencias-sumario)

### Etapa 3 — Persistência e comunicação HTTP

- [10. SQL & Bancos Relacionais](#sql-sql-bancos-relacionais-sumario)
- [11. HTTP e APIs REST](#http-rest-sumario)

### Etapa 4 — Spring e testes automatizados

- [12. Ecossistema Spring — Visão Geral](#spring-ecossistema-spring-visao-geral-sumario)
- [13. Spring Core](#spring-spring-core-sumario)
- [14. Spring Boot](#spring-spring-boot-sumario)
- [15. Spring MVC](#spring-spring-mvc-sumario)
- [16. Spring Data](#spring-spring-data-sumario)
- [17. Spring Security](#spring-spring-security-sumario)
- [18. Testes Automatizados em Java e Spring](#testes-java-spring-sumario)

### Etapa 5 — Arquitetura e sistemas distribuídos

- [19. Arquitetura de Software](#arquitetura-arquitetura-de-software-sumario)
- [20. Microsserviços](#microservicos-microservicos-sumario)
- [21. Kafka](#kafka-kafka-sumario)
- [22. Spring Cloud](#spring-spring-cloud-sumario)

### Etapa 6 — Containers, AWS e entrega contínua

- [23. Docker e Kubernetes](#containers-kubernetes-sumario)
- [24. AWS](#aws-aws-sumario)
- [25. CI/CD](#cicd-cicd-sumario)

> Cada capítulo possui seu próprio sumário. Ao final de cada aula, há atalhos para o sumário do capítulo e o sumário geral.

---

<a id="java-fundamentos-sumario"></a>

# 01. Fundamentos de Java

**20 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [01.01 — Visão Geral](#java-fundamentos-visao-geral)
- [01.02 — JDK, JVM e Runtime](#java-fundamentos-jdk-jvm-e-runtime)
- [01.03 — Compilação, Bytecode e Portabilidade](#java-fundamentos-compilacao-bytecode-e-portabilidade)
- [01.04 — Tipos Primitivos e Referências](#java-fundamentos-tipos-primitivos-e-referencias)
- [01.05 — Passagem por Valor](#java-fundamentos-passagem-por-valor)
- [01.06 — Wrappers, Autoboxing e Unboxing](#java-fundamentos-wrappers-autoboxing-e-unboxing)
- [01.07 — == vs equals](#java-fundamentos-vs-equals)
- [01.08 — String, Imutabilidade e String Pool](#java-fundamentos-string-imutabilidade-e-string-pool)
- [01.09 — StringBuilder vs StringBuffer](#java-fundamentos-stringbuilder-vs-stringbuffer)
- [01.10 — final, finally e finalize](#java-fundamentos-final-finally-e-finalize)
- [01.11 — Exceções Checked e Unchecked](#java-fundamentos-excecoes-checked-e-unchecked)
- [01.12 — throw, throws e Preservação da Causa](#java-fundamentos-throw-throws-e-preservacao-da-causa)
- [01.13 — try-with-resources e AutoCloseable](#java-fundamentos-try-with-resources-e-autocloseable)
- [01.14 — Generics e Segurança de Tipos](#java-fundamentos-generics-e-seguranca-de-tipos)
- [01.15 — Wildcards e PECS](#java-fundamentos-wildcards-e-pecs)
- [01.16 — Type Erasure](#java-fundamentos-type-erasure)
- [01.17 — BigDecimal e Valores Monetários](#java-fundamentos-bigdecimal-e-valores-monetarios)
- [01.18 — java.time e Fusos Horários](#java-fundamentos-java-time-e-fusos-horarios)
- [01.19 — Annotations e Reflection](#java-fundamentos-annotations-e-reflection)
- [01.20 — Resumo de Entrevista](#java-fundamentos-resumo-de-entrevista)

---

<a id="java-fundamentos-visao-geral"></a>

## Aula 01.01 — Visão Geral

**Conceito e fundamento**

Java combina tipagem estática, orientação a objetos e execução de bytecode na JVM. Para dominar frameworks, começo por tipos, referências, contratos de objetos, exceções e gerenciamento de recursos.

**Aplicação prática e aprofundamento**

Em um serviço de pedidos, identifique o que é verificado pelo compilador e o que só é descoberto na execução. Relacione tipagem, exceções e portabilidade.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-jdk-jvm-e-runtime"></a>

## Aula 01.02 — JDK, JVM e Runtime

**Conceito e fundamento**

A JVM executa bytecode. O JDK reúne ferramentas como compilador, depurador e runtime; JRE é o conceito de ambiente necessário para executar uma aplicação, cuja distribuição varia conforme o fornecedor e a versão.

**Aplicação prática e aprofundamento**

Execute `javac App.java`, depois `java App`. Diferencie ferramentas do JDK, execução pela JVM e bibliotecas do runtime; explique o que instalar em build e produção.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-compilacao-bytecode-e-portabilidade"></a>

## Aula 01.03 — Compilação, Bytecode e Portabilidade

**Conceito e fundamento**

O compilador transforma código Java em bytecode, executado por uma JVM compatível. A portabilidade depende também da versão alvo e de dependências nativas; um binário compilado para uma versão mais nova não roda automaticamente em uma JVM antiga.

**Aplicação prática e aprofundamento**

Use `javap -c App` para inspecionar bytecode e compile com `javac --release 17 App.java`. Explique o que acontece ao tentar executar classes de versão incompatível.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-tipos-primitivos-e-referencias"></a>

## Aula 01.04 — Tipos Primitivos e Referências

**Conceito e fundamento**

Primitivos armazenam valores como números e booleanos. Variáveis de referência apontam para objetos e podem conter `null`; várias referências podem alcançar o mesmo objeto, permitindo alterações compartilhadas quando ele é mutável.

**Aplicação prática e aprofundamento**

Compare `int a = 3; int b = a;` com duas referências para a mesma lista. Altere a lista por uma delas e explique por que ambas observam a alteração.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-passagem-por-valor"></a>

## Aula 01.05 — Passagem por Valor

**Conceito e fundamento**

Java sempre passa argumentos por valor. Para objetos, copia o valor da referência: alterar o objeto pode ser observado pelo chamador, mas reatribuir o parâmetro não troca a variável original do chamador.

**Aplicação prática e aprofundamento**

Crie um método que recebe uma lista, adiciona um elemento e depois atribui outra lista ao parâmetro. Preveja o estado observado pelo chamador.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-wrappers-autoboxing-e-unboxing"></a>

## Aula 01.06 — Wrappers, Autoboxing e Unboxing

**Conceito e fundamento**

Wrappers como `Integer` representam primitivos como objetos. Conversões automáticas facilitam APIs genéricas, mas podem gerar alocações e `NullPointerException` ao desempacotar `null`; comparo valores de wrappers com `equals`, não com `==`.

**Aplicação prática e aprofundamento**

Compare `Integer a = 127, b = 127` com `Integer x = 1000, y = 1000`; não dependa da identidade de wrappers. Teste o unboxing de `Integer n = null`.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-vs-equals"></a>

## Aula 01.07 — == vs equals

**Conceito e fundamento**

Para primitivos, `==` compara valores; para referências, compara identidade do objeto. `equals` pode expressar igualdade lógica, mas sua implementação herdada de `Object` também compara identidade. O método `equals` não precisa chamar `hashCode`.

**Aplicação prática e aprofundamento**

Compare `new String("java")` e `"java"` por `==` e `equals`. Explique quando `Objects.equals(a,b)` evita uma falha por referência nula.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-string-imutabilidade-e-string-pool"></a>

## Aula 01.08 — String, Imutabilidade e String Pool

**Conceito e fundamento**

`String` é imutável: operações produzem outro resultado sem alterar o conteúdo original. Literais podem compartilhar instâncias no pool, mas isso não torna `==` adequado para comparar texto; uso `equals`.

**Aplicação prática e aprofundamento**

Execute `String s = "java"; s.toUpperCase();` e observe o valor original. Discuta por que compartilhar texto imutável é útil e por que `intern()` não é solução geral de memória.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-stringbuilder-vs-stringbuffer"></a>

## Aula 01.09 — StringBuilder vs StringBuffer

**Conceito e fundamento**

`StringBuilder` é adequado para construir texto mutável dentro de um mesmo fluxo. `StringBuffer` sincroniza suas operações e tem custo adicional; uma sequência de várias chamadas ainda pode exigir coordenação para ser atômica.

**Aplicação prática e aprofundamento**

Construa uma mensagem em um laço com `StringBuilder.append`. Compare com concatenação repetida e explique por que sincronizar chamadas isoladas não torna uma operação composta atômica.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-final-finally-e-finalize"></a>

## Aula 01.10 — final, finally e finalize

**Conceito e fundamento**

`final` impede reatribuição, sobrescrita ou herança conforme o uso, mas não torna um objeto profundamente imutável. `finally` executa a limpeza ao sair de um `try`, salvo encerramentos abruptos. `finalize` é um mecanismo legado desaconselhado; uso `AutoCloseable` para recursos.

**Aplicação prática e aprofundamento**

Declare `final List<String> nomes = new ArrayList<>()` e adicione um elemento. Explique a diferença entre referência final, limpeza determinística e finalização legada.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-excecoes-checked-e-unchecked"></a>

## Aula 01.11 — Exceções Checked e Unchecked

**Conceito e fundamento**

Checked exceptions exigem tratamento ou declaração em `throws`. Unchecked exceptions derivam de `RuntimeException` e não têm essa exigência; a escolha deve refletir o contrato da API. `Error` geralmente representa problemas graves e não deve ser capturado indiscriminadamente.

**Aplicação prática e aprofundamento**

Compare `IOException` e `IllegalArgumentException` numa API de importação. Decida quais falhas o chamador pode tratar e quais indicam violação de contrato.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-throw-throws-e-preservacao-da-causa"></a>

## Aula 01.12 — throw, throws e Preservação da Causa

**Conceito e fundamento**

`throw` lança uma exceção; `throws` declara exceções que podem escapar do método. Ao traduzir uma falha, preservo sua causa e acrescento contexto útil, evitando capturar e ignorar erros ou registrar a mesma falha em todas as camadas.

**Aplicação prática e aprofundamento**

Capture `SQLException` e relance `new PedidoRepositoryException("Falha ao salvar pedido", e)` (exceção própria). Explique por que preservar `e` facilita o diagnóstico.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-try-with-resources-e-autocloseable"></a>

## Aula 01.13 — try-with-resources e AutoCloseable

**Conceito e fundamento**

`try-with-resources` fecha recursos `AutoCloseable`, como arquivos e conexões JDBC, inclusive quando ocorre exceção. Os recursos são fechados na ordem inversa de abertura; o GC não substitui esse controle de liberação.

**Aplicação prática e aprofundamento**

Abra um `BufferedReader` e um recurso auxiliar em try-with-resources. Investigue `getSuppressed()` quando o corpo e o fechamento falham.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-generics-e-seguranca-de-tipos"></a>

## Aula 01.14 — Generics e Segurança de Tipos

**Conceito e fundamento**

Generics permitem reutilizar código com tipos verificados pelo compilador, como `List<Pedido>`. Evitam casts desnecessários, mas `List<Integer>` não é subtipo de `List<Number>`; a invariância impede inserções incompatíveis.

**Aplicação prática e aprofundamento**

Modele `Repositorio<T, ID>` e tente adicionar um `String` a `List<Integer>`. Explique por que a invariância impede tratar a lista como `List<Number>`.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-wildcards-e-pecs"></a>

## Aula 01.15 — Wildcards e PECS

**Conceito e fundamento**

`? extends T` é útil quando uma estrutura fornece valores como `T`; `? super T`, quando recebe valores `T`. PECS significa Producer Extends, Consumer Super e orienta assinaturas flexíveis sem perder segurança de tipos.

**Aplicação prática e aprofundamento**

Implemente `copiar(List<? extends T> origem, List<? super T> destino)`. Identifique quais operações de leitura e escrita são permitidas em cada parâmetro.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-type-erasure"></a>

## Aula 01.16 — Type Erasure

**Conceito e fundamento**

Na implementação usual de Generics, o compilador apaga parâmetros de tipo e insere casts quando necessários. Por isso não posso escrever `new T()` ou testar `instanceof List<String>`; certas informações genéricas ainda existem nos metadados para reflexão.

**Aplicação prática e aprofundamento**

Tente sobrecarregar métodos `processar(List<String>)` e `processar(List<Integer>)`. Explique a colisão de assinaturas após erasure e a alternativa com nomes distintos.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-bigdecimal-e-valores-monetarios"></a>

## Aula 01.17 — BigDecimal e Valores Monetários

**Conceito e fundamento**

`BigDecimal` permite aritmética decimal com escala e arredondamento explícitos. Para dinheiro, evito construir a partir de `double` e defino a regra de arredondamento; `equals` considera a escala, enquanto `compareTo` compara o valor numérico.

**Aplicação prática e aprofundamento**

Calcule um desconto usando `new BigDecimal("19.90")` e `RoundingMode.HALF_EVEN` quando exigido pelo negócio. Compare `2.0` e `2.00` com `equals` e `compareTo`.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-java-time-e-fusos-horarios"></a>

## Aula 01.18 — java.time e Fusos Horários

**Conceito e fundamento**

`Instant` representa um instante na linha do tempo; `LocalDate` uma data sem horário; `LocalDateTime` não inclui fuso. Uso `ZonedDateTime` quando regras de fuso importam e `Clock` injetável para testes previsíveis.

**Aplicação prática e aprofundamento**

Registre um pagamento como `Instant`, converta para `ZoneId.of("America/Sao_Paulo")` e teste uma regra com `Clock.fixed`. Diferencie instante e data comercial.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-annotations-e-reflection"></a>

## Aula 01.19 — Annotations e Reflection

**Conceito e fundamento**

Annotations carregam metadados usados por compiladores, ferramentas ou frameworks. Reflection inspeciona tipos e membros em execução, mas reduz verificações estáticas e pode esbarrar em encapsulamento; evito usá-la onde uma API explícita resolve.

**Aplicação prática e aprofundamento**

Crie uma anotação com `@Retention(RetentionPolicy.RUNTIME)` e inspecione-a por reflexão. Compare essa solução com uma chamada explícita e considere custo e encapsulamento.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-fundamentos-resumo-de-entrevista"></a>

## Aula 01.20 — Resumo de Entrevista

**Conceito e fundamento**

Java exige entender valores, referências, igualdade, exceções e tipos antes dos frameworks. Uso Generics para segurança, objetos imutáveis quando possível, `try-with-resources` para recursos externos e APIs adequadas para datas e valores monetários.

**Aplicação prática e aprofundamento**

Explique em dois minutos como passaria uma lista para um método, compararia chaves e fecharia um recurso JDBC. Mostre um exemplo e uma armadilha de cada assunto.

[↑ Sumário do tópico](#java-fundamentos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-sumario"></a>

# 02. Programação Orientada a Objetos em Java

**20 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [02.01 — Visão Geral](#java-programacao-orientada-a-objetos-em-java-visao-geral)
- [02.02 — Classe e Objeto](#java-programacao-orientada-a-objetos-em-java-exemplo)
- [02.03 — Construtores e Inicialização Válida](#java-programacao-orientada-a-objetos-em-java-construtores-e-inicializacao-valida)
- [02.04 — Modificadores de Acesso e static](#java-programacao-orientada-a-objetos-em-java-modificadores-de-acesso-e-static)
- [02.05 — Encapsulamento e Invariantes](#java-programacao-orientada-a-objetos-em-java-trade-off)
- [02.06 — Abstração, Interface e Classe Abstrata](#java-programacao-orientada-a-objetos-em-java-regra-pratica)
- [02.07 — Herança e Relação IS-A](#java-programacao-orientada-a-objetos-em-java-regra-pratica-2)
- [02.08 — Polimorfismo e Sobrescrita](#java-programacao-orientada-a-objetos-em-java-overriding-sobrescrita)
- [02.09 — Overloading vs Overriding](#java-programacao-orientada-a-objetos-em-java-overloading-vs-overriding)
- [02.10 — Interface: Métodos Abstratos, default e static](#java-programacao-orientada-a-objetos-em-java-interface-metodos-abstratos-default-e-static)
- [02.11 — Composição e Delegação](#java-programacao-orientada-a-objetos-em-java-3-delegacao)
- [02.12 — Associação, Agregação e Composição](#java-programacao-orientada-a-objetos-em-java-observacao-pratica)
- [02.13 — Acoplamento e Coesão](#java-programacao-orientada-a-objetos-em-java-objetivo)
- [02.14 — equals, hashCode e toString](#java-programacao-orientada-a-objetos-em-java-cuidado)
- [02.15 — Records, Sealed Classes e Enums](#java-programacao-orientada-a-objetos-em-java-3-enums)
- [02.16 — Imutabilidade e Cópia Defensiva](#java-programacao-orientada-a-objetos-em-java-imutabilidade-e-copia-defensiva)
- [02.17 — Modelagem de Objetos Válidos](#java-programacao-orientada-a-objetos-em-java-4-encapsular-invariantes)
- [02.18 — Refatoração de Modelos OO](#java-programacao-orientada-a-objetos-em-java-correlacao-com-concorrencia)
- [02.19 — Resumo de Entrevista](#java-programacao-orientada-a-objetos-em-java-resposta-completa-de-entrevista)
- [02.20 — Resposta de 30 segundos](#java-programacao-orientada-a-objetos-em-java-resposta-de-30-segundos)

---

<a id="java-programacao-orientada-a-objetos-em-java-visao-geral"></a>

## Aula 02.01 — Visão Geral

**Conceito e fundamento**

Programação Orientada a Objetos é um paradigma que organiza o sistema em objetos com estado e comportamento. Em Java, os principais conceitos são encapsulamento, abstração, herança e polimorfismo. Na prática, eu uso POO para modelar responsabilidades, proteger invariantes e reduzir acoplamento, normalmente favorecendo abstrações e composição quando isso melhora a flexibilidade.

**Aplicação prática e aprofundamento**

Modele um pedido com itens e operações `confirmar` e `cancelar`. Identifique estado, comportamento, contratos e invariantes sem começar por getters e setters.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-exemplo"></a>

## Aula 02.02 — Classe e Objeto

**Conceito e fundamento**

Uma classe define estrutura e comportamento; o objeto é uma instância concreta dessa classe. Eu procuro criar objetos já em estado válido e colocar comportamento próximo do estado que ele controla, evitando expor atributos sem necessidade.

**Aplicação prática e aprofundamento**

Crie dois objetos `Pedido` da mesma classe com identificadores distintos. Separe atributos de instância e operações que pertencem ao modelo.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-construtores-e-inicializacao-valida"></a>

## Aula 02.03 — Construtores e Inicialização Válida

**Conceito e fundamento**

O construtor estabelece o estado inicial do objeto e pode validar invariantes. Evito publicar `this` durante a construção, pois outro código pode observar um objeto parcialmente inicializado.

**Aplicação prática e aprofundamento**

Faça um construtor rejeitar quantidade menor ou igual a zero. Explique por que publicar `this` em um listener durante a construção é perigoso.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-modificadores-de-acesso-e-static"></a>

## Aula 02.04 — Modificadores de Acesso e static

**Conceito e fundamento**

`private`, acesso de pacote, `protected` e `public` controlam exposição. `static` associa um membro à classe, não a uma instância; estado estático mutável pode criar dependência global e problemas de concorrência.

**Aplicação prática e aprofundamento**

Organize um pacote de domínio com construtores de acesso restrito. Compare uma constante `static final` com um contador `static` mutável compartilhado.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-trade-off"></a>

## Aula 02.05 — Encapsulamento e Invariantes

**Conceito e fundamento**

Encapsulamento não é apenas colocar atributos como private. É controlar como o estado pode mudar e proteger invariantes. Eu prefiro expor operações de negócio em vez de setters genéricos, porque isso reduz estados inválidos e acoplamento com a implementação interna.

**Aplicação prática e aprofundamento**

Troque `setSaldo` por `depositar` e `sacar`, validando valores e limite. Mostre como preservar o saldo válido por todos os caminhos públicos.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-regra-pratica"></a>

## Aula 02.06 — Abstração, Interface e Classe Abstrata

**Conceito e fundamento**

Abstração significa expor a capacidade essencial e esconder detalhes de implementação. Em Java, interfaces são ótimas para contratos e desacoplamento. Classes abstratas fazem sentido quando subclasses compartilham estado ou comportamento base e existe uma relação de especialização clara.

**Aplicação prática e aprofundamento**

Modele `PagamentoGateway` como interface e avalie se uma classe abstrata é necessária para implementações com estado compartilhado. Justifique sem depender de frameworks.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-regra-pratica-2"></a>

## Aula 02.07 — Herança e Relação IS-A

**Conceito e fundamento**

Herança modela uma relação IS-A. Eu uso quando existe uma especialização real e a subclasse pode substituir a superclasse preservando seu contrato. Evito usar herança apenas para reaproveitar código, porque ela aumenta o acoplamento entre pai e filhos.

**Aplicação prática e aprofundamento**

Avalie uma conta que não permite saque como subtipo de `ContaSacavel`. Explique a substituição contratual e quando separar capacidades em interfaces.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-overriding-sobrescrita"></a>

## Aula 02.08 — Polimorfismo e Sobrescrita

**Conceito e fundamento**

Polimorfismo permite tratar diferentes implementações através de um mesmo contrato. Em Java, quando uma referência da interface aponta para uma implementação concreta, o método sobrescrito é resolvido em runtime através de dynamic dispatch.

**Aplicação prática e aprofundamento**

Crie `List<CalculadoraFrete>` com implementações diferentes e invoque `calcular`. Diferencie o tipo estático da referência e o método executado em runtime.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-overloading-vs-overriding"></a>

## Aula 02.09 — Overloading vs Overriding

**Conceito e fundamento**

Overloading cria métodos com mesmo nome e parâmetros diferentes, resolvidos conforme tipos conhecidos na compilação. Overriding redefine um método de instância herdado e participa do despacho dinâmico; mudar apenas o retorno não cria uma sobrecarga válida.

**Aplicação prática e aprofundamento**

Crie `enviar(String)` e `enviar(byte[])`, depois sobrescreva um método herdado. Explique a resolução de cada chamada e por que retorno isolado não distingue sobrecargas.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-interface-metodos-abstratos-default-e-static"></a>

## Aula 02.10 — Interface: Métodos Abstratos, default e static

**Conceito e fundamento**

Interfaces podem declarar métodos abstratos e oferecer métodos `default`, `static` e auxiliares privados. A classe implementadora precisa cumprir os métodos abstratos aplicáveis, mas uma interface não se limita a métodos sem implementação.

**Aplicação prática e aprofundamento**

Declare uma interface com método abstrato, default e static. Simule duas interfaces com defaults conflitantes e resolva explicitamente na classe.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-3-delegacao"></a>

## Aula 02.11 — Composição e Delegação

**Conceito e fundamento**

Composição representa relação HAS-A e permite montar comportamentos através de dependências. Eu normalmente prefiro composição quando quero reutilizar comportamento ou trocar implementações, porque ela reduz o acoplamento estrutural criado pela herança.

**Aplicação prática e aprofundamento**

Faça `CheckoutService` receber `CalculadoraFrete` e delegar o cálculo. Compare com uma hierarquia de checkout para cada transportadora.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-observacao-pratica"></a>

## Aula 02.12 — Associação, Agregação e Composição

**Conceito e fundamento**

Associação representa relacionamento geral entre objetos. Agregação é uma relação todo-parte mais fraca, em que a parte pode existir sozinha. Composição é mais forte e normalmente implica que a parte pertence ao ciclo de vida do todo.

**Aplicação prática e aprofundamento**

Desenhe Cliente–Pedido, Time–Jogador e Pedido–Item; discuta propriedade e ciclo de vida. Não presuma que uma referência Java impõe automaticamente a semântica UML.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-objetivo"></a>

## Aula 02.13 — Acoplamento e Coesão

**Conceito e fundamento**

Eu procuro baixa dependência entre componentes e alta coesão dentro de cada classe. Baixo acoplamento facilita substituição e evolução; alta coesão mantém responsabilidades relacionadas no mesmo lugar.

**Aplicação prática e aprofundamento**

Divida uma classe que calcula preço, envia e-mail e persiste dados. Identifique dependências, razões de mudança e responsabilidades coesas.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-cuidado"></a>

## Aula 02.14 — equals, hashCode e toString

**Conceito e fundamento**

equals define igualdade lógica, hashCode precisa respeitar essa igualdade para estruturas hash e toString fornece uma representação textual útil para diagnóstico. Em entidades mutáveis, também tomo cuidado para não alterar campos usados em hashCode enquanto o objeto está dentro de HashMap ou HashSet.

**Aplicação prática e aprofundamento**

Implemente igualdade de um identificador de pedido, use-o em `HashSet` e confirme que objetos iguais têm hashes iguais. Evite dados confidenciais em `toString`.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-3-enums"></a>

## Aula 02.15 — Records, Sealed Classes e Enums

**Conceito e fundamento**

Records sintetizam componentes, acessores e métodos como `equals` e `hashCode`, mas sua imutabilidade é rasa. Sealed classes e interfaces restringem subtipos permitidos. Enums representam um conjunto fechado de constantes que também podem ter estado e comportamento.

**Aplicação prática e aprofundamento**

Use um `record` para DTO, um `enum` para status e uma interface `sealed` para resultados. Escolha cada tipo pelo conjunto de estados e extensões permitidos.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-imutabilidade-e-copia-defensiva"></a>

## Aula 02.16 — Imutabilidade e Cópia Defensiva

**Conceito e fundamento**

Um objeto imutável não muda seu estado observável após a construção. Uso campos finais, validação e controle de referências mutáveis; uma lista dentro de um record ainda exige cópia e atenção aos seus elementos para evitar alterações externas.

**Aplicação prática e aprofundamento**

Crie `record PedidoDTO(List<String> itens)` com `List.copyOf` no construtor. Verifique o efeito de modificar a lista de origem; depois discuta elementos mutáveis.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-4-encapsular-invariantes"></a>

## Aula 02.17 — Modelagem de Objetos Válidos

**Conceito e fundamento**

Em modelagem OO eu procuro programar para abstrações, favorecer composição quando não existe uma relação IS-A legítima e manter invariantes dentro dos próprios objetos. Isso reduz acoplamento e evita que regras de negócio fiquem espalhadas.

**Aplicação prática e aprofundamento**

Substitua um modelo que permite pedido vazio confirmado por operações que validam transições. Defina quais regras são locais e quais precisam de colaboração externa.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-correlacao-com-concorrencia"></a>

## Aula 02.18 — Refatoração de Modelos OO

**Conceito e fundamento**

Em produção eu uso POO para concentrar regras e responsabilidades, não apenas para criar hierarquias. Se encontro muitos condicionais por tipo, avalio polimorfismo. Se há setters permitindo estados inválidos, reforço encapsulamento. Se a hierarquia ficou profunda, normalmente considero composição e delegação.

**Aplicação prática e aprofundamento**

Refatore um `switch` por tipo de pagamento em estratégias apenas se houver variação real. Escreva testes de caracterização antes e compare a complexidade depois.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-resposta-completa-de-entrevista"></a>

## Aula 02.19 — Resumo de Entrevista

**Conceito e fundamento**

Uso POO para organizar estado e comportamento, proteger invariantes e manter responsabilidades coesas. Prefiro contratos claros e composição; adoto herança quando há substituição válida do tipo base. Records e tipos imutáveis ajudam na representação de dados sem dispensar validação.

**Aplicação prática e aprofundamento**

Explique como encapsulamento, abstração, polimorfismo e composição colaboram num checkout. Dê um exemplo de herança indevida e seu impacto no LSP.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-programacao-orientada-a-objetos-em-java-resposta-de-30-segundos"></a>

## Aula 02.20 — Resposta de 30 segundos

**Conceito e fundamento**

POO em Java organiza o software em objetos com estado e comportamento. Os pilares principais são encapsulamento, abstração, herança e polimorfismo. Eu uso encapsulamento para proteger invariantes, abstrações para desacoplar implementações e polimorfismo para permitir comportamentos diferentes através do mesmo contrato. Herança eu reservo para relações IS-A reais; quando quero flexibilidade e reutilização de comportamento, geralmente prefiro composição.

**Aplicação prática e aprofundamento**

Responda em 30 segundos e depois defenda por que composição não é uma proibição absoluta da herança. Use uma situação concreta, não só os nomes dos pilares.

[↑ Sumário do tópico](#java-programacao-orientada-a-objetos-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-sumario"></a>

# 03. Java Collections

**24 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [03.01 — Visão Geral](#java-java-collections-visao-geral)
- [03.02 — Complexidade de Tempo e Espaço](#java-java-collections-complexidade-de-tempo-e-espaco)
- [03.03 — List, Set, Queue, Deque e Map](#java-java-collections-6-map)
- [03.04 — ArrayList e Complexidade](#java-java-collections-complexidade-tipica)
- [03.05 — LinkedList e Trade-offs](#java-java-collections-trade-off)
- [03.06 — Contrato de equals e hashCode](#java-java-collections-problema-classico)
- [03.07 — Chaves Mutáveis em HashMap e HashSet](#java-java-collections-chaves-mutaveis-em-hashmap-e-hashset)
- [03.08 — HashSet](#java-java-collections-1-hashset)
- [03.09 — LinkedHashSet](#java-java-collections-linkedhashset)
- [03.10 — TreeSet](#java-java-collections-3-treeset)
- [03.11 — HashMap](#java-java-collections-1-hashmap)
- [03.12 — Buckets e Colisões no HashMap](#java-java-collections-detalhe-de-entrevista)
- [03.13 — LinkedHashMap](#java-java-collections-linkedhashmap)
- [03.14 — TreeMap](#java-java-collections-3-treemap)
- [03.15 — Comparable vs Comparator](#java-java-collections-comparable-vs-comparator)
- [03.16 — PriorityQueue](#java-java-collections-complexidade-tipica-2)
- [03.17 — ArrayDeque](#java-java-collections-2-arraydeque)
- [03.18 — Iteradores Fail-fast e Remoção Segura](#java-java-collections-3-remocao-segura)
- [03.19 — Coleções Não Modificáveis e de Tamanho Fixo](#java-java-collections-armadilha-classica)
- [03.20 — CopyOnWriteArrayList](#java-java-collections-uso-comum)
- [03.21 — BlockingQueue](#java-java-collections-3-blockingqueue)
- [03.22 — Como escolher a Collection](#java-java-collections-como-escolher-a-collection)
- [03.23 — Diagnóstico de Latência em Collections](#java-java-collections-cenario-7-latencia-degradando-com-collection-grande)
- [03.24 — Resumo de Entrevista](#java-java-collections-resposta-completa-de-entrevista)

---

<a id="java-java-collections-visao-geral"></a>

## Aula 03.01 — Visão Geral

**Conceito e fundamento**

O Java Collections Framework fornece estruturas de dados padronizadas para armazenar e manipular objetos. As principais abstrações são List, Set, Queue, Deque e Map. A escolha entre elas depende de requisitos como ordem, duplicidade, acesso por índice, busca por chave, ordenação e concorrência.

**Aplicação prática e aprofundamento**

Modele uma sequência de pedidos, IDs únicos e busca por ID. Escolha contratos de coleção distintos e explique as garantias de ordem e duplicidade.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-complexidade-de-tempo-e-espaco"></a>

## Aula 03.02 — Complexidade de Tempo e Espaço

**Conceito e fundamento**

Big O descreve como custo cresce com o tamanho da entrada, não o tempo exato em segundos. Distingo caso médio, pior caso e custo amortizado; localidade de memória e tamanho dos objetos também afetam desempenho real.

**Aplicação prática e aprofundamento**

Compare uma busca linear repetida com um mapa pré-construído para N pedidos. Estime tempo e memória; diferencie custo amortizado de pior caso.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-6-map"></a>

## Aula 03.03 — List, Set, Queue, Deque e Map

**Conceito e fundamento**

List representa uma sequência e permite duplicados. Set representa elementos únicos. Queue e Deque são voltadas ao processamento ordenado de elementos. Map representa associações chave-valor e não herda de Collection.

**Aplicação prática e aprofundamento**

Implemente uma lista de itens, conjunto de IDs, fila de tarefas, deque de histórico e mapa de estoque. Observe por que Map não implementa Collection.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-complexidade-tipica"></a>

## Aula 03.04 — ArrayList e Complexidade

**Conceito e fundamento**

ArrayList é baseada em array dinâmico. Possui acesso por índice em O(1) e inserção no final em O(1) amortizado. Inserções e remoções no meio são O(n) porque podem exigir deslocamento dos elementos.

**Aplicação prática e aprofundamento**

Insira dados no final e no início de uma ArrayList e acesse por índice. Discuta redimensionamento, deslocamentos e localidade de memória.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-trade-off"></a>

## Aula 03.05 — LinkedList e Trade-offs

**Conceito e fundamento**

LinkedList é uma lista duplamente encadeada. É eficiente para operações nas extremidades, mas acesso por índice é O(n). Na prática, ArrayList costuma ser preferível para listas gerais por ter melhor localidade de memória e menor overhead.

**Aplicação prática e aprofundamento**

Compare acesso a `get(n/2)` em LinkedList e ArrayList. Diferencie remover por índice de remover por um iterador já posicionado.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-problema-classico"></a>

## Aula 03.06 — Contrato de equals e hashCode

**Conceito e fundamento**

equals define igualdade lógica e hashCode determina a distribuição em estruturas baseadas em hashing. Se dois objetos são iguais segundo equals, obrigatoriamente devem produzir o mesmo hashCode.

**Aplicação prática e aprofundamento**

Crie duas chaves de negócio iguais com hashes iguais e insira em HashSet. Explique por que a implicação inversa não vale e como colisões são resolvidas.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-chaves-mutaveis-em-hashmap-e-hashset"></a>

## Aula 03.07 — Chaves Mutáveis em HashMap e HashSet

**Conceito e fundamento**

Alterar campos usados em `equals` ou `hashCode` depois da inserção pode impedir que o objeto seja encontrado no bucket esperado. Prefiro chaves estáveis e imutáveis; igualdade e hashing precisam permanecer coerentes durante a permanência na estrutura.

**Aplicação prática e aprofundamento**

Insira uma chave cujo hash depende de campo mutável, altere o campo e tente buscar. Corrija com um identificador imutável; não dependa de uma falha específica em todas as implementações.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-1-hashset"></a>

## Aula 03.08 — HashSet

**Conceito e fundamento**

HashSet é indicado quando preciso garantir unicidade e não preciso de ordenação. Em condições normais, add, contains e remove possuem custo próximo de O(1).

**Aplicação prática e aprofundamento**

Remova IDs duplicados usando `new HashSet<>(ids)`. Compare com a busca repetida por `List.contains` e não assuma ordem de iteração.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-linkedhashset"></a>

## Aula 03.09 — LinkedHashSet

**Conceito e fundamento**

LinkedHashSet combina unicidade com ordem de inserção previsível. Costuma manter operações de hash em O(1) médio, com memória adicional para registrar a ordem.

**Aplicação prática e aprofundamento**

Remova duplicatas preservando a primeira ocorrência com LinkedHashSet. Compare o custo adicional de encadeamento com HashSet.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-3-treeset"></a>

## Aula 03.10 — TreeSet

**Conceito e fundamento**

TreeSet mantém os elementos ordenados e oferece operações em O(log n). Eu usaria quando preciso simultaneamente de unicidade e ordenação.

**Aplicação prática e aprofundamento**

Crie TreeSet de pedidos ordenados por data e ID. Observe que comparação igual a zero determina unicidade no conjunto ordenado.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-1-hashmap"></a>

## Aula 03.11 — HashMap

**Conceito e fundamento**

HashMap é uma estrutura chave-valor baseada em hashing. Em condições normais, get e put são O(1) em média. A qualidade de hashCode e o contrato com equals são fundamentais para funcionamento correto e desempenho.

**Aplicação prática e aprofundamento**

Indexe pedidos por ID usando `Map<Long, Pedido>` e `putIfAbsent`. Avalie duplicatas, valores nulos e o custo de buscar repetidamente numa lista.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-detalhe-de-entrevista"></a>

## Aula 03.12 — Buckets e Colisões no HashMap

**Conceito e fundamento**

HashMap distribui entradas em buckets utilizando hashCode. Quando existem colisões, equals é usado para distinguir as chaves. Em implementações modernas, buckets excessivamente congestionados podem ser convertidos em árvores para evitar degradação severa.

**Aplicação prática e aprofundamento**

Crie chaves com hash constante para observar colisões. Explique capacidade, load factor e redimensionamento; detalhes de treeificação dependem da implementação.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-linkedhashmap"></a>

## Aula 03.13 — LinkedHashMap

**Conceito e fundamento**

LinkedHashMap mantém ordem previsível de inserção ou, quando configurado, de acesso. Pode apoiar políticas simples de LRU, mas não é thread-safe nem substitui automaticamente um cache com expiração e controle de concorrência.

**Aplicação prática e aprofundamento**

Construa LinkedHashMap em ordem de acesso e simule remoção da entrada mais antiga. Identifique limites quanto a concorrência, expiração e capacidade.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-3-treemap"></a>

## Aula 03.14 — TreeMap

**Conceito e fundamento**

TreeMap é indicado quando preciso de um mapa cujas chaves permaneçam ordenadas e quando operações de navegação por intervalo são importantes.

**Aplicação prática e aprofundamento**

Use `NavigableMap` e `subMap` para consultar valores em intervalo. Compare com HashMap seguido de ordenação a cada consulta.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-comparable-vs-comparator"></a>

## Aula 03.15 — Comparable vs Comparator

**Conceito e fundamento**

Comparable define a ordenação natural do tipo. Comparator define estratégias externas e permite múltiplas formas de ordenação sem modificar a classe.

**Aplicação prática e aprofundamento**

Ordene pedidos por total e depois por ID usando `Comparator.comparing(...).thenComparing(...)`. Diferencie ordem natural de ordens de apresentação.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-complexidade-tipica-2"></a>

## Aula 03.16 — PriorityQueue

**Conceito e fundamento**

PriorityQueue mantém o menor elemento segundo a ordenação configurada na cabeça. `peek` custa O(1), enquanto inserção e retirada da cabeça custam O(log n); sua iteração não é totalmente ordenada. Uso quando preciso processar repetidamente o próximo item prioritário.

**Aplicação prática e aprofundamento**

Insira prioridades 3, 1 e 2 numa PriorityQueue e retire com `poll()`. Compare resultado da retirada com a iteração da coleção.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-2-arraydeque"></a>

## Aula 03.17 — ArrayDeque

**Conceito e fundamento**

ArrayDeque é uma estrutura eficiente para fila ou pilha. Para implementar uma stack moderna em Java, geralmente prefiro ArrayDeque em vez da classe legada Stack.

**Aplicação prática e aprofundamento**

Use `Deque<String> d = new ArrayDeque<>()` com `push/pop` e `offer/poll`. Compare tratamento de fila vazia e ausência de suporte a null.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-3-remocao-segura"></a>

## Aula 03.18 — Iteradores Fail-fast e Remoção Segura

**Conceito e fundamento**

Iteradores fail-fast podem detectar alterações estruturais indevidas e lançar `ConcurrentModificationException`, inclusive em uma única thread. Essa detecção não é garantia de segurança concorrente. Quando suportado, uso `Iterator.remove` ou operações como `removeIf`, respeitando o contrato da coleção.

**Aplicação prática e aprofundamento**

Remova elementos de ArrayList com `removeIf`. Demonstre por que alterar estruturalmente a coleção durante for-each é incorreto mesmo sem outras threads.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-armadilha-classica"></a>

## Aula 03.19 — Coleções Não Modificáveis e de Tamanho Fixo

**Conceito e fundamento**

`Collections.unmodifiableList` cria uma visão não modificável, mas alterações na lista original continuam visíveis. `List.of` impede mudanças estruturais e rejeita elementos nulos; os objetos contidos ainda podem ser mutáveis. `Arrays.asList` tem tamanho fixo e compartilha o array original.

**Aplicação prática e aprofundamento**

Compare `List.of`, `List.copyOf`, `Collections.unmodifiableList` e `Arrays.asList` alterando a origem. Diferencie tamanho fixo, visão e cópia estrutural.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-uso-comum"></a>

## Aula 03.20 — CopyOnWriteArrayList

**Conceito e fundamento**

CopyOnWriteArrayList favorece workloads com muitas leituras e poucas escritas. Leituras são simples, mas cada modificação exige copiar a estrutura interna, então não é adequada para alta taxa de escrita.

**Aplicação prática e aprofundamento**

Simule uma lista de listeners consultada muitas vezes e alterada raramente. Explique o snapshot do iterador e o custo de copiar a estrutura em cada escrita.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-3-blockingqueue"></a>

## Aula 03.21 — BlockingQueue

**Conceito e fundamento**

BlockingQueue é útil para coordenação entre produtores e consumidores, porque fornece operações que podem bloquear quando a fila está vazia ou cheia, ajudando também no controle de backpressure local.

**Aplicação prática e aprofundamento**

Use `ArrayBlockingQueue` de capacidade pequena com produtor e consumidor. Compare `put`, `offer` e `take`; planeje interrupção e encerramento.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-como-escolher-a-collection"></a>

## Aula 03.22 — Como escolher a Collection

**Conceito e fundamento**

Eu escolho a Collection a partir do padrão de acesso e das garantias necessárias. Para lookup por chave geralmente começo com HashMap, para sequência com ArrayList, para unicidade com HashSet, para ordenação com TreeMap ou TreeSet e para fila ou pilha com ArrayDeque. Depois considero concorrência e requisitos específicos.

**Aplicação prática e aprofundamento**

Escolha estruturas para busca por ID, ordenação por data, deduplicação e fila concorrente. Justifique por padrão de acesso, memória e garantias.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-cenario-7-latencia-degradando-com-collection-grande"></a>

## Aula 03.23 — Diagnóstico de Latência em Collections

**Conceito e fundamento**

Em produção eu não escolho Collection apenas pelo tipo de dado, mas pelo padrão de acesso. Se há lookup frequente por chave, por exemplo, uma List pode gerar O(n) repetidamente enquanto um HashMap oferece O(1) médio. Também considero memória, ordenação, taxa de escrita, concorrência e volume.

**Aplicação prática e aprofundamento**

Uma API busca cada item de mil pedidos em uma lista grande. Proponha medir com profiler ou benchmark controlado e substituir o lookup quando o perfil confirmar o gargalo.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-java-collections-resposta-completa-de-entrevista"></a>

## Aula 03.24 — Resumo de Entrevista

**Conceito e fundamento**

Escolho a coleção pelo acesso e pelas garantias necessárias: sequência com ArrayList, chave-valor com HashMap, unicidade com Set e fila com Deque. Considero ordem, custo de operações, memória e concorrência, mantendo o contrato entre equals e hashCode.

**Aplicação prática e aprofundamento**

Defenda a escolha entre ArrayList, HashMap, TreeSet, ArrayDeque e ConcurrentHashMap para cinco cenários. Inclua complexidade e segurança concorrente.

[↑ Sumário do tópico](#java-java-collections-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-sumario"></a>

# 04. Java Funcional e APIs Modernas

**13 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [04.01 — Visão Geral](#java-funcional-visao-geral)
- [04.02 — Interfaces Funcionais](#java-funcional-interfaces-funcionais)
- [04.03 — Lambdas e Method References](#java-funcional-lambdas-e-method-references)
- [04.04 — Predicate, Function, Consumer e Supplier](#java-funcional-predicate-function-consumer-e-supplier)
- [04.05 — Stream vs Collection](#java-funcional-stream-vs-collection)
- [04.06 — Operações Intermediárias e Terminais](#java-funcional-operacoes-intermediarias-e-terminais)
- [04.07 — map vs flatMap](#java-funcional-map-vs-flatmap)
- [04.08 — reduce vs collect](#java-funcional-reduce-vs-collect)
- [04.09 — Collectors, groupingBy e toMap](#java-funcional-collectors-groupingby-e-tomap)
- [04.10 — Stream.toList e Mutabilidade](#java-funcional-stream-tolist-e-mutabilidade)
- [04.11 — Optional](#java-funcional-optional)
- [04.12 — Streams Paralelas](#java-funcional-streams-paralelas)
- [04.13 — Resumo de Entrevista](#java-funcional-resumo-de-entrevista)

---

<a id="java-funcional-visao-geral"></a>

## Aula 04.01 — Visão Geral

**Conceito e fundamento**

Java permite combinar objetos com funções para transformar dados de forma declarativa. Lambdas, interfaces funcionais, Streams e Optional ajudam a expressar intenção, desde que eu controle efeitos colaterais e não esconda operações caras.

**Aplicação prática e aprofundamento**

Transforme pedidos em totais usando um pipeline declarativo. Separe transformação pura de gravação em banco e explique onde efeitos colaterais são aceitáveis.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-interfaces-funcionais"></a>

## Aula 04.02 — Interfaces Funcionais

**Conceito e fundamento**

Uma interface funcional possui um único método abstrato relevante para seu contrato e pode receber uma lambda. Métodos `default` e `static` não impedem isso; `@FunctionalInterface` pede ao compilador que verifique a regra.

**Aplicação prática e aprofundamento**

Declare `@FunctionalInterface interface Regra { boolean aceita(Pedido p); }` e forneça duas lambdas. Adicione um default sem perder o contrato funcional.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-lambdas-e-method-references"></a>

## Aula 04.03 — Lambdas e Method References

**Conceito e fundamento**

Lambdas implementam comportamentos curtos; method references reutilizam métodos compatíveis, como `Pedido::getId`. Variáveis locais capturadas precisam ser finais ou efetivamente finais, mas o objeto referenciado ainda pode ser mutável.

**Aplicação prática e aprofundamento**

Compare `p -> p.getId()` e `Pedido::getId`. Capture uma variável local efetivamente final e explique por que isso não torna seu objeto imutável.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-predicate-function-consumer-e-supplier"></a>

## Aula 04.04 — Predicate, Function, Consumer e Supplier

**Conceito e fundamento**

`Predicate<T>` testa uma condição, `Function<T,R>` transforma um valor, `Consumer<T>` executa uma ação e `Supplier<T>` fornece um valor. São contratos comuns para composição de comportamento sem criar interfaces para cada caso.

**Aplicação prática e aprofundamento**

Componha um Predicate para pedidos pagos, uma Function para extrair total, um Consumer para registrar e um Supplier para criar valor sob demanda. Identifique entrada e saída.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-stream-vs-collection"></a>

## Aula 04.05 — Stream vs Collection

**Conceito e fundamento**

Collection armazena dados; Stream descreve um pipeline de processamento sobre uma fonte. Streams normalmente são consumidas uma única vez e não alteram a fonte por si mesmas; efeitos colaterais dentro de lambdas podem comprometer o resultado.

**Aplicação prática e aprofundamento**

Crie uma Stream a partir de uma List e tente reutilizá-la depois de uma operação terminal. Explique por que a coleção permanece reutilizável e a Stream não.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-operacoes-intermediarias-e-terminais"></a>

## Aula 04.06 — Operações Intermediárias e Terminais

**Conceito e fundamento**

Operações intermediárias, como `filter` e `map`, constroem o pipeline de forma preguiçosa. Operações terminais, como `collect`, `count` e `findFirst`, iniciam o processamento; algumas podem encerrar antes de percorrer todos os elementos.

**Aplicação prática e aprofundamento**

Monte `stream.filter(...).map(...)` e execute `findFirst()`. Explique lazy evaluation, short-circuit e por que não usar efeitos em etapas intermediárias para lógica obrigatória.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-map-vs-flatmap"></a>

## Aula 04.07 — map vs flatMap

**Conceito e fundamento**

`map` transforma cada elemento em outro valor. `flatMap` transforma cada elemento em um fluxo e combina os resultados, como converter uma lista de pedidos em um fluxo único de seus itens.

**Aplicação prática e aprofundamento**

Converta pedidos em IDs por map e listas de itens em fluxo único por flatMap. Compare `Stream<List<Item>>` e `Stream<Item>`.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-reduce-vs-collect"></a>

## Aula 04.08 — reduce vs collect

**Conceito e fundamento**

`reduce` combina valores em um resultado, como uma soma, usando uma operação associativa. `collect` acumula em estruturas ou resultados especializados; para coleções mutáveis, prefiro collectors em vez de modificar um acumulador compartilhado em `reduce`.

**Aplicação prática e aprofundamento**

Some valores com `reduce(BigDecimal.ZERO, BigDecimal::add)` e agrupe itens com collect. Explique identidade, associatividade e acumulador mutável.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-collectors-groupingby-e-tomap"></a>

## Aula 04.09 — Collectors, groupingBy e toMap

**Conceito e fundamento**

Collectors permitem agrupar, particionar e construir mapas. Em `toMap`, defino como resolver chaves duplicadas quando elas são possíveis; em grandes agrupamentos, considero memória e volume antes de carregar tudo na aplicação.

**Aplicação prática e aprofundamento**

Agrupe pedidos por status e transforme em mapa por ID. Forneça uma função de merge para duplicidade e justifique quando rejeitar duplicatas.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-stream-tolist-e-mutabilidade"></a>

## Aula 04.10 — Stream.toList e Mutabilidade

**Conceito e fundamento**

`Stream.toList()` retorna uma lista não modificável. `Collectors.toList()` não garante uma implementação nem mutabilidade específicas; quando preciso de uma lista mutável, uso uma construção explícita como `toCollection(ArrayList::new)`.

**Aplicação prática e aprofundamento**

Produza `stream.toList()` e tente `add`. Crie alternativa com `Collectors.toCollection(ArrayList::new)` quando mutabilidade fizer parte do contrato.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-optional"></a>

## Aula 04.11 — Optional

**Conceito e fundamento**

`Optional` representa a possibilidade de ausência, principalmente em retornos. Uso `map`, `flatMap` e `orElseThrow` para expressar o fluxo; `orElseGet` calcula o fallback sob demanda, enquanto o argumento de `orElse` é avaliado mesmo se houver valor.

**Aplicação prática e aprofundamento**

Use `Optional.ofNullable`, `map` e `orElseGet` para localizar cliente. Compare fallback que consulta o banco em `orElse` e `orElseGet`; evite `get()` sem garantia.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-streams-paralelas"></a>

## Aula 04.12 — Streams Paralelas

**Conceito e fundamento**

Streams paralelas dividem trabalho, mas introduzem custo de coordenação e podem disputar o pool compartilhado. Avalio volume, associatividade, ausência de estado compartilhado e medições reais; paralelizar chamadas bloqueantes sem controle pode saturar dependências.

**Aplicação prática e aprofundamento**

Compare processamento CPU-bound sequencial e paralelo em dados suficientes, sem estado compartilhado. Meça e discuta interferência do pool comum em aplicações servidoras.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-funcional-resumo-de-entrevista"></a>

## Aula 04.13 — Resumo de Entrevista

**Conceito e fundamento**

Uso lambdas e Streams para transformações claras, com operações sem efeitos colaterais quando possível. Distingo avaliação preguiçosa, redução, coleta e ausência de valor; só adoto paralelismo quando os ganhos foram medidos e os recursos estão controlados.

**Aplicação prática e aprofundamento**

Implemente um pipeline que filtra, achata itens e agrupa por categoria. Explique lazy evaluation, mutabilidade do retorno e quando não usar paralelismo.

[↑ Sumário do tópico](#java-funcional-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-sumario"></a>

# 05. SOLID e Princípios de Design

**11 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [05.01 — Visão Geral](#design-solid-visao-geral)
- [05.02 — S — Single Responsibility Principle (SRP)](#design-solid-s-single-responsibility-principle-srp)
- [05.03 — O — Open/Closed Principle (OCP)](#design-solid-o-open-closed-principle-ocp)
- [05.04 — L — Liskov Substitution Principle (LSP)](#design-solid-l-liskov-substitution-principle-lsp)
- [05.05 — I — Interface Segregation Principle (ISP)](#design-solid-i-interface-segregation-principle-isp)
- [05.06 — D — Dependency Inversion Principle (DIP)](#design-solid-d-dependency-inversion-principle-dip)
- [05.07 — DIP vs Dependency Injection vs IoC](#design-solid-dip-vs-dependency-injection-vs-ioc)
- [05.08 — SOLID na Prática](#design-solid-solid-na-pratica)
- [05.09 — DRY, KISS e YAGNI](#design-solid-dry-kiss-e-yagni)
- [05.10 — Code Smells e Refatoração](#design-solid-code-smells-e-refatoracao)
- [05.11 — Resumo de Entrevista](#design-solid-resumo-de-entrevista)

---

<a id="design-solid-visao-geral"></a>

## Aula 05.01 — Visão Geral

**Conceito e fundamento**

SOLID reúne cinco princípios para organizar responsabilidades e dependências. Uso esses princípios para facilitar mudanças e testes, sem criar interfaces e camadas que não resolvam uma necessidade concreta.

**Aplicação prática e aprofundamento**

Avalie um checkout que concentra cálculo, persistência, integração e notificações. Identifique problemas de mudança e teste, sem contar interfaces como indicador de qualidade.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-s-single-responsibility-principle-srp"></a>

## Aula 05.02 — S — Single Responsibility Principle (SRP)

**Conceito e fundamento**

Uma classe deve concentrar responsabilidades que mudam pelo mesmo motivo, associadas ao mesmo grupo de interessados. Por exemplo, separo cálculo de cobrança da geração de relatórios. SRP não significa que toda classe deve ter apenas um método. [Referência](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)

**Aplicação prática e aprofundamento**

Separe regra tributária, persistência e exportação de relatório por atores e motivos de mudança. Explique por que uma classe coesa pode ter vários métodos.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-o-open-closed-principle-ocp"></a>

## Aula 05.03 — O — Open/Closed Principle (OCP)

**Conceito e fundamento**

Um componente deve permitir extensões sem exigir mudanças recorrentes na lógica estável. Por exemplo, adiciono uma estratégia de desconto por uma nova implementação. Isso não proíbe corrigir código existente nem exige prever toda variação futura. [Referência](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)

**Aplicação prática e aprofundamento**

Implemente `Desconto` com estratégias substituíveis e adicione nova campanha sem editar o cálculo estável. Compare com um switch pequeno e estável.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-l-liskov-substitution-principle-lsp"></a>

## Aula 05.04 — L — Liskov Substitution Principle (LSP)

**Conceito e fundamento**

Uma implementação deve poder substituir seu tipo base preservando o contrato esperado. Não deve exigir precondições mais fortes nem prometer resultados mais fracos; se uma conta não permite saque, não deve implementar um contrato que garante essa operação. [Referência](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)

**Aplicação prática e aprofundamento**

Teste duas implementações de `PagamentoGateway` com o mesmo contrato de retorno e erro. Identifique violações por precondição mais forte ou comportamento inesperado.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-i-interface-segregation-principle-isp"></a>

## Aula 05.05 — I — Interface Segregation Principle (ISP)

**Conceito e fundamento**

Um cliente deve depender de contratos focados no que utiliza. Separar consulta e escrita pode evitar implementações obrigadas a oferecer operações sem sentido; o objetivo é coesão do contrato, não multiplicar interfaces artificialmente. [Referência](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)

**Aplicação prática e aprofundamento**

Divida uma interface de repositório que obriga consumidores somente de leitura a implementar escrita. Identifique os contratos exigidos por cada cliente.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-d-dependency-inversion-principle-dip"></a>

## Aula 05.06 — D — Dependency Inversion Principle (DIP)

**Conceito e fundamento**

Regras de alto nível e detalhes devem depender de abstrações estáveis, cujos contratos não dependem da infraestrutura. Um caso de uso pode depender de `PagamentoGateway`, enquanto o adaptador HTTP implementa esse contrato. [Referência](https://blog.cleancoder.com/uncle-bob/2020/10/18/Solid-Relevance.html)

**Aplicação prática e aprofundamento**

Crie uma porta de pagamento no módulo de aplicação e um adaptador HTTP na infraestrutura. Verifique a direção das dependências de compilação.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-dip-vs-dependency-injection-vs-ioc"></a>

## Aula 05.07 — DIP vs Dependency Injection vs IoC

**Conceito e fundamento**

DIP orienta a direção das dependências no código. Dependency Injection fornece dependências de fora do objeto. IoC é a inversão mais ampla do controle; usar injeção com uma classe concreta não garante, sozinho, o cumprimento de DIP.

**Aplicação prática e aprofundamento**

Compare `new ClienteHttp()` dentro do serviço, injeção de classe concreta e injeção de uma porta. Classifique IoC, DI e DIP sem tratá-los como sinônimos.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-solid-na-pratica"></a>

## Aula 05.08 — SOLID na Prática

**Conceito e fundamento**

Em um checkout, separo cálculo, persistência e pagamento por responsabilidade, uso estratégias para variações e contratos coerentes para integrações. Avalio o resultado pela facilidade de testar e alterar regras, não pela quantidade de classes criadas.

**Aplicação prática e aprofundamento**

Refatore checkout em componentes apenas onde há razões de mudança e fronteiras. Mostre como testes independentes e adicionar um meio de pagamento evidenciam ganho.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-dry-kiss-e-yagni"></a>

## Aula 05.09 — DRY, KISS e YAGNI

**Conceito e fundamento**

DRY evita duplicar conhecimento de negócio; KISS favorece soluções compreensíveis; YAGNI evita construir funcionalidades apenas imaginadas. Código parecido nem sempre representa a mesma regra: abstrair cedo demais também pode aumentar acoplamento.

**Aplicação prática e aprofundamento**

Compare duplicação textual entre duas regras distintas e duplicação da mesma regra em dois serviços. Justifique quando extrair e quando manter simples.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-code-smells-e-refatoracao"></a>

## Aula 05.10 — Code Smells e Refatoração

**Conceito e fundamento**

Code smells são sinais de possível problema, como classes com muitas responsabilidades, métodos longos e regras duplicadas. Refatoração melhora a estrutura preservando comportamento observável; uso testes e mudanças pequenas para reduzir o risco.

**Aplicação prática e aprofundamento**

Encontre uma God Class e um método com longas condicionais; crie testes e faça refatoração incremental. Avalie comportamento preservado antes de generalizar.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-solid-resumo-de-entrevista"></a>

## Aula 05.11 — Resumo de Entrevista

**Conceito e fundamento**

Aplico SOLID para tornar responsabilidades e contratos claros e reduzir o impacto das mudanças. Combino esses princípios com simplicidade e testes, criando abstrações onde existem variações reais ou fronteiras relevantes.

**Aplicação prática e aprofundamento**

Defenda uma decisão de design em que aplicou SOLID e outra em que preferiu simplicidade. Explique o custo de indireção e como verificou o benefício.

[↑ Sumário do tópico](#design-solid-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-sumario"></a>

# 06. Design Patterns — Padrões de Projeto

**31 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [06.01 — Visão Geral](#design-patterns-visao-geral)
- [06.02 — Categorias GoF](#design-patterns-categorias-gof)
- [06.03 — Factory Method — Criacional](#design-patterns-factory-method-criacional)
- [06.04 — Abstract Factory — Criacional](#design-patterns-abstract-factory-criacional)
- [06.05 — Builder — Criacional](#design-patterns-builder-criacional)
- [06.06 — Prototype — Criacional](#design-patterns-prototype-criacional)
- [06.07 — Singleton — Criacional](#design-patterns-singleton-criacional)
- [06.08 — Adapter — Estrutural](#design-patterns-adapter-estrutural)
- [06.09 — Bridge — Estrutural](#design-patterns-bridge-estrutural)
- [06.10 — Composite — Estrutural](#design-patterns-composite-estrutural)
- [06.11 — Decorator — Estrutural](#design-patterns-decorator-estrutural)
- [06.12 — Facade — Estrutural](#design-patterns-facade-estrutural)
- [06.13 — Flyweight — Estrutural](#design-patterns-flyweight-estrutural)
- [06.14 — Proxy — Estrutural](#design-patterns-proxy-estrutural)
- [06.15 — Chain of Responsibility — Comportamental](#design-patterns-chain-of-responsibility-comportamental)
- [06.16 — Command — Comportamental](#design-patterns-command-comportamental)
- [06.17 — Interpreter — Comportamental](#design-patterns-interpreter-comportamental)
- [06.18 — Iterator — Comportamental](#design-patterns-iterator-comportamental)
- [06.19 — Mediator — Comportamental](#design-patterns-mediator-comportamental)
- [06.20 — Memento — Comportamental](#design-patterns-memento-comportamental)
- [06.21 — Observer — Comportamental](#design-patterns-observer-comportamental)
- [06.22 — State — Comportamental](#design-patterns-state-comportamental)
- [06.23 — Strategy — Comportamental](#design-patterns-strategy-comportamental)
- [06.24 — Template Method — Comportamental](#design-patterns-template-method-comportamental)
- [06.25 — Visitor — Comportamental](#design-patterns-visitor-comportamental)
- [06.26 — Strategy vs State vs Template Method](#design-patterns-strategy-vs-state-vs-template-method)
- [06.27 — Adapter vs Decorator vs Proxy vs Facade](#design-patterns-adapter-vs-decorator-vs-proxy-vs-facade)
- [06.28 — Repository, DTO e Mapper](#design-patterns-repository-dto-e-mapper)
- [06.29 — Padrão de Projeto vs Padrão Arquitetural](#design-patterns-padrao-de-projeto-vs-padrao-arquitetural)
- [06.30 — Quando Não Aplicar um Padrão](#design-patterns-quando-nao-aplicar-um-padrao)
- [06.31 — Resumo de Entrevista](#design-patterns-resumo-de-entrevista)

---

<a id="design-patterns-visao-geral"></a>

## Aula 06.01 — Visão Geral

**Conceito e fundamento**

Design Patterns descrevem soluções recorrentes para problemas de design, com contexto e consequências. Não são código pronto nem obrigações: primeiro identifico o problema e depois avalio se o padrão simplifica a solução.

**Aplicação prática e aprofundamento**

Identifique um problema recorrente de criação, composição ou colaboração em checkout. Descreva forças e alternativas antes de nomear o padrão.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-categorias-gof"></a>

## Aula 06.02 — Categorias GoF

**Conceito e fundamento**

Os 23 padrões GoF dividem-se em criacionais, estruturais e comportamentais. Os primeiros organizam criação de objetos; os estruturais, sua composição; os comportamentais, a distribuição de responsabilidades e a colaboração entre objetos.

**Aplicação prática e aprofundamento**

Classifique Builder, Adapter e Strategy pelas intenções GoF. Explique por que categorias ajudam na escolha, não são regras de implementação.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-factory-method-criacional"></a>

## Aula 06.03 — Factory Method — Criacional

**Conceito e fundamento**

Define um método de criação que subclasses podem especializar para escolher o produto concreto. Separo a lógica que usa o objeto da escolha de sua implementação; uma função estática que instancia objetos não é, por isso só, o padrão GoF.

**Aplicação prática e aprofundamento**

Modele uma classe abstrata de importação que chama `criarParser()` e subclasses que escolhem CSV ou JSON. Compare com uma fábrica estática simples.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-abstract-factory-criacional"></a>

## Aula 06.04 — Abstract Factory — Criacional

**Conceito e fundamento**

Cria famílias de objetos relacionados por meio de contratos comuns. É útil quando componentes precisam variar juntos e permanecer compatíveis, mas adicionar um novo tipo de produto exige alterar as fábricas da família.

**Aplicação prática e aprofundamento**

Modele `GatewayFactory` que cria cliente de pagamentos e verificador de assinatura compatíveis com cada provedor. Discuta o custo de introduzir outro tipo de produto.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-builder-criacional"></a>

## Aula 06.05 — Builder — Criacional

**Conceito e fundamento**

Separa a construção de um objeto complexo de sua representação. Ajuda com muitos parâmetros e etapas, mantendo a validação no resultado final; para objetos simples, um construtor claro pode bastar.

**Aplicação prática e aprofundamento**

Construa um objeto `Pedido` com parâmetros opcionais por builder e valide dados em `build()`. Compare com record ou construtor simples.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-prototype-criacional"></a>

## Aula 06.06 — Prototype — Criacional

**Conceito e fundamento**

Cria objetos a partir de cópias de um modelo existente. É útil quando a configuração inicial é cara ou complexa; preciso distinguir cópia rasa e profunda para não compartilhar estado mutável por acidente.

**Aplicação prática e aprofundamento**

Copie uma configuração de relatório e personalize filtros. Teste se a cópia compartilha uma lista mutável e implemente cópia defensiva onde necessário.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-singleton-criacional"></a>

## Aula 06.07 — Singleton — Criacional

**Conceito e fundamento**

Controla a criação para disponibilizar uma única instância em determinado escopo de execução. Pode introduzir estado global e dificultar testes; singleton do Spring é por bean e container, não uma garantia de instância única no sistema distribuído.

**Aplicação prática e aprofundamento**

Compare enum singleton, bean singleton Spring e objeto criado por construtor. Explique escopo, testes e estado compartilhado entre threads ou réplicas.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-adapter-estrutural"></a>

## Aula 06.08 — Adapter — Estrutural

**Conceito e fundamento**

Traduz uma interface existente para o contrato esperado pelo cliente. Uso, por exemplo, para integrar um provedor externo a uma porta da aplicação, mantendo detalhes de tradução fora das regras de negócio.

**Aplicação prática e aprofundamento**

Adapte o SDK de um adquirente para `PagamentoGateway`. Traduza DTOs e erros sem permitir que o domínio conheça a biblioteca externa.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-bridge-estrutural"></a>

## Aula 06.09 — Bridge — Estrutural

**Conceito e fundamento**

Separa uma abstração de sua implementação para que ambas possam variar independentemente. É útil quando duas dimensões gerariam muitas subclasses combinadas; o custo é introduzir uma camada adicional de delegação.

**Aplicação prática e aprofundamento**

Separe abstração de notificação e canal de envio para variar tipo de mensagem e transporte independentemente. Compare com subclasses para cada combinação.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-composite-estrutural"></a>

## Aula 06.10 — Composite — Estrutural

**Conceito e fundamento**

Representa estruturas em árvore e permite tratar folhas e conjuntos pelo mesmo contrato. Serve para hierarquias como pastas e arquivos, desde que as operações comuns façam sentido para os dois tipos.

**Aplicação prática e aprofundamento**

Represente categorias e subcategorias de produtos sob contrato comum de cálculo. Avalie se folhas devem oferecer operações de gerenciamento de filhos.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-decorator-estrutural"></a>

## Aula 06.11 — Decorator — Estrutural

**Conceito e fundamento**

Acrescenta comportamento envolvendo um objeto com outro do mesmo contrato. Permite combinar recursos como compressão e criptografia sem muitas subclasses, mas cadeias extensas podem dificultar depuração e entendimento da ordem.

**Aplicação prática e aprofundamento**

Envolva `InputStream` com buffers ou um gateway com métricas, preservando o contrato. Teste a ordem dos decoradores e seu impacto.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-facade-estrutural"></a>

## Aula 06.12 — Facade — Estrutural

**Conceito e fundamento**

Oferece uma interface simples para um subsistema mais complexo. Reduz o conhecimento exigido dos clientes, mas deve permanecer focada para não concentrar regras e virar uma classe responsável por tudo.

**Aplicação prática e aprofundamento**

Crie fachada de checkout para coordenar interfaces de estoque e pagamento. Mantenha invariantes nos componentes e não transforme a fachada em God Class.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-flyweight-estrutural"></a>

## Aula 06.13 — Flyweight — Estrutural

**Conceito e fundamento**

Compartilha estado intrínseco entre muitos objetos para economizar memória, mantendo o estado variável fora do objeto compartilhado. Só compensa quando a quantidade de instâncias e a economia justificam a complexidade.

**Aplicação prática e aprofundamento**

Compartilhe configuração imutável de milhares de produtos com a mesma categoria. Separe estado intrínseco de quantidade específica e estime economia real.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-proxy-estrutural"></a>

## Aula 06.14 — Proxy — Estrutural

**Conceito e fundamento**

Representa outro objeto e controla seu acesso, podendo aplicar segurança, carregamento tardio ou interceptação. Spring AOP usa proxies em diversos recursos; chamadas que não atravessam o proxy podem escapar desse comportamento.

**Aplicação prática e aprofundamento**

Envolva um serviço com proxy de autorização ou tempo de execução. Compare controle de acesso com adição de comportamento e chamadas internas em Spring.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-chain-of-responsibility-comportamental"></a>

## Aula 06.15 — Chain of Responsibility — Comportamental

**Conceito e fundamento**

Encadeia handlers que processam ou encaminham uma solicitação. É útil para filtros e validações; a ordem e a regra de interrupção devem ficar explícitas para evitar caminhos inesperados.

**Aplicação prática e aprofundamento**

Encadeie validações de pedido com ordem explícita e interrupção no primeiro erro. Teste ordem, propagação e ausência de handler aplicável.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-command-comportamental"></a>

## Aula 06.16 — Command — Comportamental

**Conceito e fundamento**

Encapsula uma solicitação como objeto, separando quem pede de quem executa. Facilita filas, histórico e agendamento; suporte a desfazer exige lógica própria e não aparece automaticamente ao adotar o padrão.

**Aplicação prática e aprofundamento**

Modele `CancelarPedidoCommand` com parâmetros e handler. Discuta persistência e idempotência se o comando for executado de forma assíncrona.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-interpreter-comportamental"></a>

## Aula 06.17 — Interpreter — Comportamental

**Conceito e fundamento**

Representa regras de uma linguagem e interpreta expressões dessa gramática. Pode servir para linguagens simples de regras, mas gramáticas grandes normalmente exigem ferramentas de parsing mais apropriadas.

**Aplicação prática e aprofundamento**

Implemente expressões simples de filtro por categoria e preço. Compare árvore de interpretação própria com uso de parser para gramática mais complexa.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-iterator-comportamental"></a>

## Aula 06.18 — Iterator — Comportamental

**Conceito e fundamento**

Permite percorrer uma estrutura sem expor sua representação interna. Em Java, `Iterator` oferece esse contrato; suporte a remoção e comportamento diante de modificações dependem da implementação.

**Aplicação prática e aprofundamento**

Percorra uma coleção por Iterator sem conhecer a estrutura interna. Discuta `hasNext`, `next` e suporte opcional a `remove`.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-mediator-comportamental"></a>

## Aula 06.19 — Mediator — Comportamental

**Conceito e fundamento**

Centraliza a coordenação entre objetos que interagiriam diretamente de forma complexa. Reduz dependências entre participantes, mas o mediador precisa de limites claros para não acumular toda a lógica.

**Aplicação prática e aprofundamento**

Centralize a coordenação de estoque e faturamento em um mediador de fluxo. Discuta diferença entre reduzir dependências e concentrar todas as regras.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-memento-comportamental"></a>

## Aula 06.20 — Memento — Comportamental

**Conceito e fundamento**

Captura um estado para permitir restauração sem expor detalhes internos ao cliente. É útil em histórico ou desfazer, mas snapshots grandes têm custo de memória e não revertem automaticamente efeitos externos.

**Aplicação prática e aprofundamento**

Capture snapshot imutável de uma configuração de pedido para desfazer edição local. Explique por que não desfaz um pagamento já enviado ao provedor.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-observer-comportamental"></a>

## Aula 06.21 — Observer — Comportamental

**Conceito e fundamento**

Permite notificar interessados quando um objeto muda ou emite um evento. Reduz dependência direta dos observadores, mas exige tratar falhas e ciclo de vida; não garante assincronia, persistência nem entrega distribuída.

**Aplicação prática e aprofundamento**

Notifique listeners locais quando pedido for criado. Simule falha de um observador e explique quando eventos persistentes e broker são necessários.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-state-comportamental"></a>

## Aula 06.22 — State — Comportamental

**Conceito e fundamento**

Encapsula comportamentos que variam conforme o estado do objeto. Ajuda em fluxos como pedido pendente, pago e cancelado, tornando transições explícitas e reduzindo condicionais espalhados.

**Aplicação prática e aprofundamento**

Modele `Pendente`, `Pago` e `Cancelado` com operações válidas por estado. Teste transições proibidas e compare com enum e switch simples.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-strategy-comportamental"></a>

## Aula 06.23 — Strategy — Comportamental

**Conceito e fundamento**

Encapsula algoritmos intercambiáveis sob um mesmo contrato, como cálculo de frete ou desconto. Favorece composição e OCP; o cliente ou uma política escolhe qual estratégia usar.

**Aplicação prática e aprofundamento**

Implemente estratégias de frete normal e expresso com mesma interface. Defina seleção da estratégia separadamente do algoritmo de cálculo.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-template-method-comportamental"></a>

## Aula 06.24 — Template Method — Comportamental

**Conceito e fundamento**

Define o esqueleto de um algoritmo em uma classe base e permite especializar etapas. Reutiliza o fluxo por herança, mas cria acoplamento com a superclasse; Strategy oferece variação por composição.

**Aplicação prática e aprofundamento**

Crie fluxo de importação que valida, lê, transforma e grava, especializando apenas leitura. Compare hooks por herança com composição por funções.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-visitor-comportamental"></a>

## Aula 06.25 — Visitor — Comportamental

**Conceito e fundamento**

Separa operações de uma estrutura estável de tipos, como uma árvore sintática. Facilita adicionar operações, mas novos tipos de elemento normalmente exigem atualizar os visitantes; uso quando essa troca favorece o domínio.

**Aplicação prática e aprofundamento**

Use visitantes para calcular preço e exportar itens de tipos estáveis. Mostre impacto de adicionar operação versus adicionar novo tipo de item.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-strategy-vs-state-vs-template-method"></a>

## Aula 06.26 — Strategy vs State vs Template Method

**Conceito e fundamento**

Strategy varia o algoritmo escolhido; State varia o comportamento conforme o estado e suas transições; Template Method preserva um fluxo e permite especializar etapas por herança. Escolho pela natureza da variação, não pela semelhança das classes.

**Aplicação prática e aprofundamento**

Compare descontos variáveis, transições de pagamento e fluxo fixo de importação. Classifique Strategy, State e Template Method pela dimensão da mudança.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-adapter-vs-decorator-vs-proxy-vs-facade"></a>

## Aula 06.27 — Adapter vs Decorator vs Proxy vs Facade

**Conceito e fundamento**

Adapter traduz contratos; Decorator acrescenta comportamento; Proxy controla acesso; Facade simplifica um subsistema. Todos podem usar delegação, mas sua intenção é diferente.

**Aplicação prática e aprofundamento**

Integre SDK, acrescente métricas, proteja acesso e simplifique subsistema. Escolha Adapter, Decorator, Proxy e Facade respectivamente, explicando a intenção.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-repository-dto-e-mapper"></a>

## Aula 06.28 — Repository, DTO e Mapper

**Conceito e fundamento**

Repository oferece acesso orientado ao domínio à persistência; DTO transporta dados entre fronteiras; Mapper converte representações. São padrões frequentes em aplicações Java, mas não pertencem ao catálogo GoF e não devem duplicar camadas sem benefício.

**Aplicação prática e aprofundamento**

Defina porta `PedidoRepository`, DTO de resposta e mapper. Explique por que expor entidade JPA diretamente acopla contrato e persistência.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-padrao-de-projeto-vs-padrao-arquitetural"></a>

## Aula 06.29 — Padrão de Projeto vs Padrão Arquitetural

**Conceito e fundamento**

Padrões de projeto tratam colaborações entre componentes e objetos. Padrões arquiteturais tratam organização e propriedades mais amplas; Saga e Outbox resolvem coordenação e consistência distribuída e são estudados nos capítulos de arquitetura e microsserviços.

**Aplicação prática e aprofundamento**

Compare Strategy no domínio com Outbox para consistência de integração. Identifique escopo, propriedades e modos de falha de cada solução.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-quando-nao-aplicar-um-padrao"></a>

## Aula 06.30 — Quando Não Aplicar um Padrão

**Conceito e fundamento**

Evito um padrão quando ele cria mais indireção do que resolve ou antecipa variações sem evidência. A solução deve continuar fácil de explicar, testar e modificar; conhecer o nome não substitui avaliar o custo.

**Aplicação prática e aprofundamento**

Revise um serviço simples com uma só implementação e avalie se múltiplas fábricas agregam valor. Justifique remover abstração quando não há ganho.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="design-patterns-resumo-de-entrevista"></a>

## Aula 06.31 — Resumo de Entrevista

**Conceito e fundamento**

Escolho padrões pelo problema: Strategy para algoritmos variáveis, Builder para construção complexa, Adapter para integração e Proxy para interceptação. Explico sempre o ganho, o custo e por que uma solução mais simples seria ou não suficiente.

**Aplicação prática e aprofundamento**

Apresente três padrões aplicados em Java com problema, estrutura, alternativa simples e custo. Explique como comprovar o benefício com testes.

[↑ Sumário do tópico](#design-patterns-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-sumario"></a>

# 07. JVM Memory & Garbage Collection

**19 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [07.01 — Visão Geral](#java-jvm-memory-garbage-collection-visao-geral)
- [07.02 — Heap](#java-jvm-memory-garbage-collection-1-heap)
- [07.03 — Stack e Variáveis Locais](#java-jvm-memory-garbage-collection-2-stack)
- [07.04 — Metaspace e Memória Nativa](#java-jvm-memory-garbage-collection-metaspace-e-memoria-nativa)
- [07.05 — Memória Fora da Heap](#java-jvm-memory-garbage-collection-memoria-fora-da-heap)
- [07.06 — Class Loading e JIT](#java-jvm-memory-garbage-collection-class-loading-e-jit)
- [07.07 — Alcançabilidade e GC Roots](#java-jvm-memory-garbage-collection-2-regra-de-alcancabilidade)
- [07.08 — Garbage Collector](#java-jvm-memory-garbage-collection-garbage-collector)
- [07.09 — Fluxo Geracional](#java-jvm-memory-garbage-collection-1-fluxo-geracional)
- [07.10 — Stop-the-World, Throughput e Latência](#java-jvm-memory-garbage-collection-stop-the-world-throughput-e-latencia)
- [07.11 — G1: Young, Mixed e Full GC](#java-jvm-memory-garbage-collection-3-full-gc)
- [07.12 — G1 vs ZGC](#java-jvm-memory-garbage-collection-2-zgc)
- [07.13 — Memory Leak em Java](#java-jvm-memory-garbage-collection-memory-leak-em-java)
- [07.14 — OutOfMemoryError vs StackOverflowError](#java-jvm-memory-garbage-collection-outofmemoryerror-vs-stackoverflowerror)
- [07.15 — Heap Dump](#java-jvm-memory-garbage-collection-1-heap-dump)
- [07.16 — Thread Dump](#java-jvm-memory-garbage-collection-2-thread-dump)
- [07.17 — JFR, JMC e GC Logs](#java-jvm-memory-garbage-collection-jfr-jmc-e-gc-logs)
- [07.18 — Tuning de Heap e Escolha do Coletor](#java-jvm-memory-garbage-collection-zgc)
- [07.19 — Resumo de Entrevista](#java-jvm-memory-garbage-collection-resposta-completa-de-entrevista)

---

<a id="java-jvm-memory-garbage-collection-visao-geral"></a>

## Aula 07.01 — Visão Geral

**Conceito e fundamento**

A JVM possui diferentes áreas de memória. A Heap armazena objetos e é gerenciada pelo Garbage Collector, enquanto cada thread possui sua própria Stack para execução dos métodos. Em produção, começo investigando métricas e GC logs e, quando necessário, uso Heap Dump e Thread Dump para chegar à causa.

**Aplicação prática e aprofundamento**

Desenhe heap, stacks, metaspace e memória nativa de uma API Spring. Relacione cada área às métricas de processo e JVM.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-1-heap"></a>

## Aula 07.02 — Heap

**Conceito e fundamento**

A Heap é a área compartilhada entre as threads onde ficam objetos e arrays. Ela é gerenciada pelo Garbage Collector. Se não houver espaço suficiente para novas alocações e o GC não conseguir recuperar memória suficiente, pode ocorrer `OutOfMemoryError: Java heap space`.

**Aplicação prática e aprofundamento**

Crie muitos objetos retidos em lista; compare heap usada após GC com `-Xmx`. Explique por que heap reservada e usada são diferentes.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-2-stack"></a>

## Aula 07.03 — Stack e Variáveis Locais

**Conceito e fundamento**

Cada thread possui uma pilha lógica de execução com frames de métodos, variáveis locais e operandos. Referências locais podem apontar para objetos na heap; não são metadados de classe no Metaspace. Uma profundidade excessiva de chamadas pode provocar `StackOverflowError`.

**Aplicação prática e aprofundamento**

Faça um método recursivo sem caso-base em ambiente de teste. Identifique frames e explique por que uma referência local pode apontar para a heap.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-metaspace-e-memoria-nativa"></a>

## Aula 07.04 — Metaspace e Memória Nativa

**Conceito e fundamento**

No HotSpot, Metaspace guarda metadados de classes em memória nativa. Variáveis locais pertencem aos frames, não ao Metaspace; muitos class loaders retidos podem provocar crescimento dessa área e falhas de memória.

**Aplicação prática e aprofundamento**

Observe classes carregadas com JFR ou `jcmd <pid> VM.classloader_stats`. Investigue retenção de class loaders em recargas.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-memoria-fora-da-heap"></a>

## Aula 07.05 — Memória Fora da Heap

**Conceito e fundamento**

Eu não atribuiria automaticamente um aumento de memória do processo à Heap. Se a Heap permanece estável, investigaria Metaspace, Direct Buffers, stacks das threads, quantidade de threads e outras áreas nativas da JVM.

**Aplicação prática e aprofundamento**

Compare RSS, heap e quantidade de threads; habilite Native Memory Tracking em ambiente controlado para investigar consumo nativo.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-class-loading-e-jit"></a>

## Aula 07.06 — Class Loading e JIT

**Conceito e fundamento**

Class loaders carregam classes; a JVM verifica, prepara e inicializa tipos conforme necessário. O JIT compila trechos frequentes para código nativo, então warm-up e perfil de execução influenciam medições de performance.

**Aplicação prática e aprofundamento**

Use `javap` e JFR para acompanhar execução e compilação JIT. Explique por que medir uma única execução fria produz resultados enganosos.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-2-regra-de-alcancabilidade"></a>

## Aula 07.07 — Alcançabilidade e GC Roots

**Conceito e fundamento**

O Garbage Collector determina a vida de um objeto através de reachability. Se existe um caminho de referências fortes partindo de algum GC Root até o objeto, ele continua vivo. Quando esse caminho deixa de existir, o objeto fica elegível para coleta.

**Aplicação prática e aprofundamento**

Desenhe raiz estática → cache → pedido; remova a entrada. Explique por que ciclos sem caminho forte de uma raiz podem ser coletados.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-garbage-collector"></a>

## Aula 07.08 — Garbage Collector

**Conceito e fundamento**

O Garbage Collector gerencia a memória da Heap. Ele identifica objetos que deixaram de ser alcançáveis a partir dos GC Roots e recupera essa memória. Coletores como G1 e ZGC utilizam estratégias diferentes para equilibrar throughput, latência e consumo de recursos.

**Aplicação prática e aprofundamento**

Gere objetos temporários em um teste de carga e observe GC logs. Distinga elegibilidade para coleta de momento efetivo de recuperação.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-1-fluxo-geracional"></a>

## Aula 07.09 — Fluxo Geracional

**Conceito e fundamento**

Em coletores como G1, Eden e Survivor pertencem à Young Generation. Objetos normalmente nascem no Eden; sobreviventes podem passar por Survivor e ser promovidos à Old. Esse é um modelo de estudo, não uma sequência obrigatória para todos os objetos e coletores.

**Aplicação prática e aprofundamento**

Observe alocações curtas e objetos retidos em G1. Identifique promoção, sobrevivência e objetos grandes como exceções ao fluxo didático.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-stop-the-world-throughput-e-latencia"></a>

## Aula 07.10 — Stop-the-World, Throughput e Latência

**Conceito e fundamento**

Em uma pausa stop-the-world, threads da aplicação param para uma etapa coordenada da JVM. Throughput mede trabalho realizado por tempo; latência mede duração de operações. A escolha do coletor depende do equilíbrio desses objetivos e dos recursos disponíveis.

**Aplicação prática e aprofundamento**

Compare duas execuções com mesma vazão mas diferentes P99. Relacione pausas, trabalho concorrente do GC e custo de CPU.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-3-full-gc"></a>

## Aula 07.11 — G1: Young, Mixed e Full GC

**Conceito e fundamento**

O G1 divide a Heap em regiões e tenta controlar as pausas escolhendo quais regiões coletar. Ele possui Young Collections e Mixed Collections, que também podem recuperar regiões selecionadas da Old. Full GC é diferente: envolve a Heap inteira e tende a produzir uma pausa muito mais relevante.

**Aplicação prática e aprofundamento**

Identifique eventos Young, Mixed e Full nos logs G1. Investigue frequência, duração e ocupação antes e depois da coleta.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-2-zgc"></a>

## Aula 07.12 — G1 vs ZGC

**Conceito e fundamento**

O G1 procura equilibrar throughput e metas de pausa. Já o ZGC prioriza baixa latência e realiza uma parcela maior do trabalho concorrentemente. O trade-off deve ser medido na carga real, observando CPU, memória, throughput e os SLOs de latência.

**Aplicação prática e aprofundamento**

Defina um SLO de latência e compare G1 e ZGC na mesma carga e limite de memória. Avalie pausas, CPU e throughput.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-memory-leak-em-java"></a>

## Aula 07.13 — Memory Leak em Java

**Conceito e fundamento**

Um leak pode ocorrer quando referências mantêm objetos vivos além do necessário, mesmo com GC. Exemplos incluem caches sem limite, listeners esquecidos e uso incorreto de ThreadLocal; investigaria retenção e caminhos até GC Roots.

**Aplicação prática e aprofundamento**

Simule cache sem limite em teste. Inspecione retained size e caminho até GC roots; defina expiração e limite de entradas.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-outofmemoryerror-vs-stackoverflowerror"></a>

## Aula 07.14 — OutOfMemoryError vs StackOverflowError

**Conceito e fundamento**

`OutOfMemoryError` pode indicar esgotamento da heap ou de outros recursos, como Metaspace e criação de threads. `StackOverflowError` geralmente indica profundidade excessiva de chamadas; a mensagem e as métricas determinam a investigação correta.

**Aplicação prática e aprofundamento**

Compare recursão infinita, heap esgotada e incapacidade de criar threads. Classifique erros e evidências de cada cenário.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-1-heap-dump"></a>

## Aula 07.15 — Heap Dump

**Conceito e fundamento**

Heap Dump mostra os objetos presentes na Heap e suas relações de referência. Eu o utilizaria para descobrir quais objetos estão retendo memória e qual caminho de referências até um GC Root impede que sejam coletados.

**Aplicação prática e aprofundamento**

Use `jcmd <pid> GC.heap_dump arquivo.hprof` em ambiente autorizado. Analise dominadores; considere pausa, disco e dados sensíveis.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-2-thread-dump"></a>

## Aula 07.16 — Thread Dump

**Conceito e fundamento**

Thread Dump mostra o estado das threads e suas stacks naquele instante. É útil para investigar bloqueios, deadlocks, contenção ou entender onde as threads estão gastando tempo.

**Aplicação prática e aprofundamento**

Colete várias amostras com `jcmd <pid> Thread.print`. Compare stacks repetidas, monitores e estados de espera.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-jfr-jmc-e-gc-logs"></a>

## Aula 07.17 — JFR, JMC e GC Logs

**Conceito e fundamento**

Java Flight Recorder coleta eventos de execução com configuração adequada ao diagnóstico, e Java Mission Control ajuda a analisá-los. GC logs mostram frequência, duração e ocupação das coletas; combino essas evidências antes de aplicar tuning.

**Aplicação prática e aprofundamento**

Execute JFR em teste de carga e correlacione eventos de alocação, locks e GC logs. Evite atribuir causalidade apenas por coincidência temporal.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-zgc"></a>

## Aula 07.18 — Tuning de Heap e Escolha do Coletor

**Conceito e fundamento**

Aumentar a Heap pode reduzir pressão de GC quando a aplicação realmente precisa de mais espaço, mas não resolve retenção indevida. Da mesma forma, mudar para ZGC não deve ser uma decisão automática: eu escolheria o coletor com base em metas de latência, throughput e medições da carga real.

**Aplicação prática e aprofundamento**

Determine orçamento de heap e memória nativa de um container; ajuste uma variável por vez e compare métricas com baseline.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-jvm-memory-garbage-collection-resposta-completa-de-entrevista"></a>

## Aula 07.19 — Resumo de Entrevista

**Conceito e fundamento**

A JVM mantém objetos na heap, pilhas de execução por thread e metadados em áreas próprias. O GC recupera objetos sem caminhos fortes a partir de GC Roots. Para diagnosticar problemas, observo GC, memória e latência; uso dumps e JFR antes de alterar heap ou coletor.

**Aplicação prática e aprofundamento**

Explique como investigaria OOM com heap estável e P99 crescente. Indique métricas, dumps, hipóteses e critério para validar correções.

[↑ Sumário do tópico](#java-jvm-memory-garbage-collection-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-sumario"></a>

# 08. Concorrência em Java

**31 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [08.01 — Visão Geral](#java-concorrencia-em-java-visao-geral)
- [08.02 — Concorrência vs Paralelismo](#java-concorrencia-em-java-concorrencia-vs-paralelismo)
- [08.03 — Thread: Platform vs Virtual](#java-concorrencia-em-java-1-thread)
- [08.04 — Estados da Thread](#java-concorrencia-em-java-estados-da-thread)
- [08.05 — Runnable](#java-concorrencia-em-java-2-runnable)
- [08.06 — Callable](#java-concorrencia-em-java-3-callable)
- [08.07 — ExecutorService e Thread Pools](#java-concorrencia-em-java-executorservice-e-thread-pools)
- [08.08 — Future](#java-concorrencia-em-java-4-future)
- [08.09 — CompletableFuture](#java-concorrencia-em-java-trade-off)
- [08.10 — Interrupção e Cancelamento](#java-concorrencia-em-java-interrupcao-e-cancelamento)
- [08.11 — Atomicidade, Visibilidade e Ordenação](#java-concorrencia-em-java-atomicidade-visibilidade-e-ordenacao)
- [08.12 — Java Memory Model](#java-concorrencia-em-java-java-memory-model)
- [08.13 — Happens-before](#java-concorrencia-em-java-2-happens-before)
- [08.14 — Race Condition](#java-concorrencia-em-java-race-condition)
- [08.15 — Deadlock](#java-concorrencia-em-java-deadlock)
- [08.16 — Livelock](#java-concorrencia-em-java-livelock)
- [08.17 — Starvation](#java-concorrencia-em-java-starvation)
- [08.18 — Contention](#java-concorrencia-em-java-contention)
- [08.19 — synchronized](#java-concorrencia-em-java-trade-off-2)
- [08.20 — volatile](#java-concorrencia-em-java-bom-para)
- [08.21 — ReentrantLock](#java-concorrencia-em-java-trade-off-3)
- [08.22 — Semaphore e CountDownLatch](#java-concorrencia-em-java-semaphore-e-countdownlatch)
- [08.23 — AtomicInteger](#java-concorrencia-em-java-trade-off-4)
- [08.24 — CAS e LongAdder](#java-concorrencia-em-java-cas-e-longadder)
- [08.25 — ConcurrentHashMap](#java-concorrencia-em-java-5-concurrenthashmap)
- [08.26 — ThreadLocal e Limpeza](#java-concorrencia-em-java-threadlocal-e-limpeza)
- [08.27 — Virtual Threads: Ganhos e Limites](#java-concorrencia-em-java-5-trade-offs)
- [08.28 — Virtual Threads: Pinning no Java 21 e 24+](#java-concorrencia-em-java-java-24)
- [08.29 — Virtual Threads e Controle de Concorrência](#java-concorrencia-em-java-virtual-threads-e-controle-de-concorrencia)
- [08.30 — Diagnóstico em Produção](#java-concorrencia-em-java-diagnostico-em-producao)
- [08.31 — Resumo de Entrevista](#java-concorrencia-em-java-resposta-completa-de-entrevista)

---

<a id="java-concorrencia-em-java-visao-geral"></a>

## Aula 08.01 — Visão Geral

**Conceito e fundamento**

Concorrência em Java é a execução coordenada de múltiplas tarefas durante o mesmo período. O Java fornece abstrações como Threads, ExecutorService, locks, atomics e coleções concorrentes. O principal desafio é coordenar acesso a estado compartilhado garantindo atomicidade, visibilidade e ordenação sem gerar contenção excessiva.

**Aplicação prática e aprofundamento**

Modele processamento simultâneo de pedidos e atualização de estoque. Identifique estado compartilhado e recursos que precisam de limite.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-concorrencia-vs-paralelismo"></a>

## Aula 08.02 — Concorrência vs Paralelismo

**Conceito e fundamento**

Concorrência permite avançar em várias tarefas durante o mesmo período; paralelismo executa trabalho simultaneamente em recursos distintos. Uma aplicação pode ser concorrente mesmo com apenas um núcleo disponível.

**Aplicação prática e aprofundamento**

Compare um núcleo alternando tarefas com quatro núcleos executando cálculos. Diferencie tempo de espera de trabalho CPU-bound.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-1-thread"></a>

## Aula 08.03 — Thread: Platform vs Virtual

**Conceito e fundamento**

Uma Thread representa um fluxo de execução. Platform Threads são relativamente caras porque dependem de threads do sistema operacional, enquanto Virtual Threads são muito mais leves e gerenciadas pela JVM.

**Aplicação prática e aprofundamento**

Execute tarefas com `Thread.ofPlatform()` e `Thread.ofVirtual()` no Java 21+. Explique carriers, escalabilidade I/O e custo por thread.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-estados-da-thread"></a>

## Aula 08.04 — Estados da Thread

**Conceito e fundamento**

Os estados Java incluem NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING e TERMINATED. RUNNABLE não significa uso contínuo de CPU; BLOCKED está ligado à aquisição de monitor, enquanto outras esperas podem aparecer em estados diferentes.

**Aplicação prática e aprofundamento**

Observe thread criada, bloqueada por monitor e dormindo. Relacione estados Java a thread dump sem confundir RUNNABLE com CPU ativa.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-2-runnable"></a>

## Aula 08.05 — Runnable

**Conceito e fundamento**

Runnable representa uma tarefa sem retorno. É adequada quando eu quero executar uma ação concorrentemente, mas não preciso receber um resultado da operação.

**Aplicação prática e aprofundamento**

Declare `Runnable tarefa = () -> System.out.println("processando")`. Compare `run()` diretamente com `start()` numa Thread.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-3-callable"></a>

## Aula 08.06 — Callable

**Conceito e fundamento**

Callable é semelhante ao Runnable, mas permite retornar um resultado e lançar exceptions. Quando submetido a um ExecutorService, normalmente recebo um Future representando o resultado futuro.

**Aplicação prática e aprofundamento**

Submeta `Callable<Integer>` a executor e trate exceção do resultado. Compare retorno e checked exceptions com Runnable.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-executorservice-e-thread-pools"></a>

## Aula 08.07 — ExecutorService e Thread Pools

**Conceito e fundamento**

ExecutorService separa submissão de tarefas de sua execução e permite gerenciar resultados e encerramento. Em pools de platform threads, dimensiono capacidade, fila e política de rejeição; filas sem limite podem transformar sobrecarga em consumo crescente de memória.

**Aplicação prática e aprofundamento**

Configure ThreadPoolExecutor com fila limitada e política de rejeição. Simule chegada acima da capacidade e observe fila e latência.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-4-future"></a>

## Aula 08.08 — Future

**Conceito e fundamento**

Future representa o resultado de uma operação assíncrona. O principal cuidado é que `get()` pode bloquear até a operação terminar.

**Aplicação prática e aprofundamento**

Chame `get(timeout, unit)` em Future e trate TimeoutException. Explique por que timeout de espera não cancela automaticamente a tarefa.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-trade-off"></a>

## Aula 08.09 — CompletableFuture

**Conceito e fundamento**

CompletableFuture permite compor operações assíncronas sem bloquear explicitamente a cada etapa. É útil para combinar tarefas independentes, mas fluxos excessivamente complexos podem prejudicar legibilidade e observabilidade.

**Aplicação prática e aprofundamento**

Combine duas consultas independentes com `thenCombine` e configure executor explícito. Compare `thenCompose` e tratamento de exceções.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-interrupcao-e-cancelamento"></a>

## Aula 08.10 — Interrupção e Cancelamento

**Conceito e fundamento**

Interrupção é um pedido cooperativo, não uma parada forçada. Trato `InterruptedException` propagando-a ou restaurando o sinal quando apropriado; cancelar um Future não garante que todo trabalho ou efeito externo tenha sido interrompido.

**Aplicação prática e aprofundamento**

Interrompa uma tarefa bloqueada em `sleep` ou fila. Defina como propagar ou restaurar sinal e como evitar deixar recursos abertos.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-atomicidade-visibilidade-e-ordenacao"></a>

## Aula 08.11 — Atomicidade, Visibilidade e Ordenação

**Conceito e fundamento**

Atomicidade impede observar uma operação parcialmente concluída; visibilidade garante que atualizações sejam percebidas; ordenação define restrições sobre a observação das operações. São propriedades diferentes: enxergar um contador não torna seu incremento atômico.

**Aplicação prática e aprofundamento**

Demonstre que `volatile int contador; contador++` não é incremento atômico. Separe visibilidade de leitura-modificação-escrita.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-java-memory-model"></a>

## Aula 08.12 — Java Memory Model

**Conceito e fundamento**

O JMM define quais efeitos de memória podem ser observados entre threads e quais sincronizações estabelecem garantias. Sem uma relação adequada de happens-before, acesso compartilhado pode apresentar resultados que não seguem a intuição da ordem escrita no código.

**Aplicação prática e aprofundamento**

Compare publicação de objeto por campo comum, volatile e sincronização. Explique garantias da JVM sem pressupor ordem física de CPU.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-2-happens-before"></a>

## Aula 08.13 — Happens-before

**Conceito e fundamento**

Happens-before define quando os efeitos de uma operação são garantidamente visíveis para outra. Por exemplo, liberar um monitor acontece antes de uma aquisição posterior do mesmo monitor, e uma escrita volatile acontece antes de uma leitura posterior da mesma variável.

**Aplicação prática e aprofundamento**

Use `Thread.start`, `join` e um monitor comum para construir relações happens-before. Explique transitividade e publicação segura.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-race-condition"></a>

## Aula 08.14 — Race Condition

**Conceito e fundamento**

O resultado depende de uma intercalação incorreta entre tarefas, como duas threads lerem o mesmo saldo e gravarem atualizações conflitantes. Protejo a operação composta e suas invariantes com sincronização ou desenho que evite estado compartilhado.

**Aplicação prática e aprofundamento**

Simule dois incrementos concorrentes com leitura e escrita separadas. Corrija usando AtomicInteger ou monitor e teste repetidamente.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-deadlock"></a>

## Aula 08.15 — Deadlock

**Conceito e fundamento**

Deadlock ocorre quando tarefas esperam circularmente por recursos e nenhuma progride. Uso ordem consistente de aquisição, regiões críticas pequenas e, quando adequado, tentativas com timeout; thread dumps ajudam a localizar o ciclo.

**Aplicação prática e aprofundamento**

Desenhe duas threads adquirindo A e B em ordem inversa. Corrija com ordem global e verifique stacks em teste controlado.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-livelock"></a>

## Aula 08.16 — Livelock

**Conceito e fundamento**

No livelock, tarefas continuam agindo, mas suas reações impedem progresso útil. Reduzo tentativas simétricas com backoff, jitter ou uma regra de coordenação que permita a uma delas avançar.

**Aplicação prática e aprofundamento**

Simule duas tarefas cedendo sempre uma à outra em retries. Proponha regra de prioridade ou jitter para assegurar progresso.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-starvation"></a>

## Aula 08.17 — Starvation

**Conceito e fundamento**

Starvation ocorre quando uma tarefa espera indefinidamente porque outras monopolizam os recursos. Investigo justiça, prioridades, tamanho das regiões críticas e filas; políticas justas podem reduzir esse risco, com possível perda de throughput.

**Aplicação prática e aprofundamento**

Considere uma tarefa sempre preterida em lock ou fila. Compare política justa, seções críticas menores e custo de throughput.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-contention"></a>

## Aula 08.18 — Contention

**Conceito e fundamento**

Contention é a disputa pelo mesmo recurso, como lock, conexão ou fila. Reduzo a seção crítica, particiono estado ou limito concorrência, medindo o gargalo antes de adicionar threads.

**Aplicação prática e aprofundamento**

Uma fila de conexão está saturada apesar de CPU baixa. Meça tempos de espera e diferencie contenção de falta de threads.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-trade-off-2"></a>

## Aula 08.19 — synchronized

**Conceito e fundamento**

synchronized fornece exclusão mútua e garantia de visibilidade através do monitor. É simples para proteger regiões críticas, mas alta contenção sobre o mesmo monitor pode reduzir paralelismo e throughput.

**Aplicação prática e aprofundamento**

Proteja uma atualização composta com o mesmo monitor em todos os caminhos. Compare método sincronizado de instância e static.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-bom-para"></a>

## Aula 08.20 — volatile

**Conceito e fundamento**

volatile garante visibilidade e ordenação de memória para uma variável, mas não transforma operações compostas em atômicas. Funciona bem para flags e estados simples, mas não substitui locks ou atomics em read-modify-write.

**Aplicação prática e aprofundamento**

Implemente flag de parada `volatile boolean`; explique por que ela não interrompe automaticamente I/O bloqueante e não protege invariantes compostas.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-trade-off-3"></a>

## Aula 08.21 — ReentrantLock

**Conceito e fundamento**

ReentrantLock fornece exclusão mútua e opções como `tryLock`, espera com timeout, interrupção e Conditions. Após adquirir o lock, libero-o em `finally`; seu controle adicional tem custo de complexidade e não torna uma região concorrida automaticamente mais rápida.

**Aplicação prática e aprofundamento**

Use `lock.lock(); try {...} finally {lock.unlock();}` e depois `tryLock`. Discuta justiça, interrupção e ordem dos locks.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-semaphore-e-countdownlatch"></a>

## Aula 08.22 — Semaphore e CountDownLatch

**Conceito e fundamento**

Semaphore limita acessos simultâneos por permissões, sendo útil para proteger uma dependência. CountDownLatch permite esperar até um conjunto de tarefas sinalizar conclusão; seu contador não é reutilizável após chegar a zero.

**Aplicação prática e aprofundamento**

Limite dez chamadas simultâneas com Semaphore e aguarde N tarefas com CountDownLatch. Garanta `release` e `countDown` nos caminhos corretos.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-trade-off-4"></a>

## Aula 08.23 — AtomicInteger

**Conceito e fundamento**

AtomicInteger é adequado para operações atômicas simples sobre um inteiro compartilhado. Evita locking explícito em muitos casos, mas não substitui locks quando preciso manter invariantes envolvendo múltiplos estados.

**Aplicação prática e aprofundamento**

Use `incrementAndGet` e `compareAndSet` para contador e transição simples. Explique por que dois AtomicInteger não formam uma transação.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-cas-e-longadder"></a>

## Aula 08.24 — CAS e LongAdder

**Conceito e fundamento**

Compare-and-set atualiza um valor apenas se o estado esperado ainda for válido, podendo repetir sob disputa. LongAdder distribui atualizações para reduzir contenção em contadores, mas sua soma durante atualizações não é uma leitura atômica global adequada para invariantes.

**Aplicação prática e aprofundamento**

Compare contador AtomicLong e LongAdder sob alta disputa. Use LongAdder para métricas, não para verificar saldo global exato durante concorrência.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-5-concurrenthashmap"></a>

## Aula 08.25 — ConcurrentHashMap

**Conceito e fundamento**

ConcurrentHashMap é um Map thread-safe otimizado para concorrência e fornece operações compostas atômicas como putIfAbsent, compute e merge.

**Aplicação prática e aprofundamento**

Troque `containsKey` + `put` por `putIfAbsent` ou `computeIfAbsent`. Evite computações bloqueantes longas dentro da função.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-threadlocal-e-limpeza"></a>

## Aula 08.26 — ThreadLocal e Limpeza

**Conceito e fundamento**

ThreadLocal associa um valor a cada thread, sem torná-lo automaticamente compartilhável ou seguro. Em pools, faço limpeza com `remove` ao fim do uso para evitar retenção e vazamento de contexto; muitas Virtual Threads também podem multiplicar o custo por thread.

**Aplicação prática e aprofundamento**

Simule duas tarefas no mesmo pool com contexto por ThreadLocal. Limpe em finally e verifique ausência de dados de requisição anterior.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-5-trade-offs"></a>

## Aula 08.27 — Virtual Threads: Ganhos e Limites

**Conceito e fundamento**

Virtual Threads aumentam principalmente a escalabilidade de workloads I/O-bound. Elas não tornam CPU-bound mais rápido e não removem limites externos. Se meu banco possui 30 conexões, criar milhares de Virtual Threads não aumenta esse limite.

**Aplicação prática e aprofundamento**

Crie várias tarefas I/O-bound com virtual threads e limite dependência externa. Compare CPU-bound e quantidade de conexões úteis.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-java-24"></a>

## Aula 08.28 — Virtual Threads: Pinning no Java 21 e 24+

**Conceito e fundamento**

No Java 21, uma Virtual Thread podia ficar presa à carrier ao bloquear dentro de synchronized. A partir do JDK 24 esse caso foi resolvido. No Java 25, synchronized normalmente não causa mais esse pinning, embora ele ainda possa ocorrer em chamadas native ou foreign. [Java 21](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html) · [Java 25](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html)

**Aplicação prática e aprofundamento**

Compare o cenário de bloqueio dentro de synchronized no JDK 21 e 24+. Consulte a versão usada e separe pinning de contenção de monitor.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-virtual-threads-e-controle-de-concorrencia"></a>

## Aula 08.29 — Virtual Threads e Controle de Concorrência

**Conceito e fundamento**

Virtual Threads são apropriadas para muitas tarefas bloqueantes de I/O e normalmente são criadas por tarefa, sem pool para reutilização. Limito acesso a recursos escassos com semáforos ou pools das dependências, em vez de assumir concorrência ilimitada.

**Aplicação prática e aprofundamento**

Use `Executors.newVirtualThreadPerTaskExecutor()` e um Semaphore para proteger API limitada. Explique por que não reutilizar virtual threads em pool fixo.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-diagnostico-em-producao"></a>

## Aula 08.30 — Diagnóstico em Produção

**Conceito e fundamento**

Em produção eu começo observando o sintoma e as métricas. Para suspeita de bloqueio ou contenção, utilizo Thread Dumps ou JFR para identificar estados das threads, locks e stacks. Também verifico pools e dependências externas antes de atribuir o problema simplesmente ao número de threads.

**Aplicação prática e aprofundamento**

Investigue aumento de latência com CPU baixa: colete dumps, métricas de executor, pool JDBC e traces. Confirme o gargalo antes de escalar threads.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="java-concorrencia-em-java-resposta-completa-de-entrevista"></a>

## Aula 08.31 — Resumo de Entrevista

**Conceito e fundamento**

Coordeno tarefas com executores e protejo estado compartilhado conforme as garantias de atomicidade, visibilidade e ordenação. Escolho locks, atomics e coleções concorrentes pelas invariantes envolvidas. Virtual Threads ajudam cargas bloqueantes de I/O, mas não removem limites de CPU ou das dependências.

**Aplicação prática e aprofundamento**

Explique como trataria race condition de estoque na JVM e por que o mesmo lock não protege réplicas diferentes. Discuta cancelamento e backpressure.

[↑ Sumário do tópico](#java-concorrencia-em-java-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-sumario"></a>

# 09. Build e Dependências — Maven e Gradle

**12 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [09.01 — Visão Geral](#build-dependencias-visao-geral)
- [09.02 — Maven e pom.xml](#build-dependencias-maven-e-pom-xml)
- [09.03 — Ciclo de Vida do Maven](#build-dependencias-ciclo-de-vida-do-maven)
- [09.04 — Scopes compile, runtime, provided e test](#build-dependencias-scopes-compile-runtime-provided-e-test)
- [09.05 — Dependências Transitivas e Conflitos](#build-dependencias-dependencias-transitivas-e-conflitos)
- [09.06 — dependencies vs dependencyManagement](#build-dependencias-dependencies-vs-dependencymanagement)
- [09.07 — BOM e Parent POM](#build-dependencias-bom-e-parent-pom)
- [09.08 — Plugins e Surefire vs Failsafe](#build-dependencias-plugins-e-surefire-vs-failsafe)
- [09.09 — Gradle e Tasks](#build-dependencias-gradle-e-tasks)
- [09.10 — Wrappers, Versões e Toolchains](#build-dependencias-wrappers-versoes-e-toolchains)
- [09.11 — JAR, Executable JAR e WAR](#build-dependencias-jar-executable-jar-e-war)
- [09.12 — Resumo de Entrevista](#build-dependencias-resumo-de-entrevista)

---

<a id="build-dependencias-visao-geral"></a>

## Aula 09.01 — Visão Geral

**Conceito e fundamento**

Ferramentas de build automatizam compilação, testes, empacotamento e resolução de dependências. Em Java, entender o processo ajuda a diagnosticar diferenças entre ambiente local, pipeline e produção.

**Aplicação prática e aprofundamento**

Execute build limpo em dois ambientes com mesmo JDK e wrapper. Identifique dependências, plugins, testes e artefato resultante.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-maven-e-pom-xml"></a>

## Aula 09.02 — Maven e pom.xml

**Conceito e fundamento**

O `pom.xml` descreve o projeto, dependências, plugins e configurações de build. Maven usa convenções e fases de ciclo de vida; plugins executam tarefas ligadas a essas fases.

**Aplicação prática e aprofundamento**

Leia um POM e identifique GAV, dependências, plugins e packaging. Diferencie configuração de uma execução de plugin.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-ciclo-de-vida-do-maven"></a>

## Aula 09.03 — Ciclo de Vida do Maven

**Conceito e fundamento**

`compile` compila, `test` executa testes configurados nessa fase, `package` empacota e `verify` executa verificações posteriores. `install` publica no repositório local; `deploy`, no remoto. Executar uma fase inclui as anteriores do mesmo ciclo de vida.

**Aplicação prática e aprofundamento**

Compare `mvn test`, `mvn package`, `mvn verify` e `mvn deploy`. Verifique quais testes e verificações estão ligados a cada fase.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-scopes-compile-runtime-provided-e-test"></a>

## Aula 09.04 — Scopes compile, runtime, provided e test

**Conceito e fundamento**

`compile` disponibiliza a dependência na compilação e execução; `runtime`, na execução e testes, sem colocá-la na compilação principal. `provided` é esperada no ambiente de execução; `test` fica restrita à compilação e execução dos testes. [Referência](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)

**Aplicação prática e aprofundamento**

Classifique driver JDBC, JUnit e API fornecida por container. Confira classpaths de compilação e execução e dependências transitivas.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-dependencias-transitivas-e-conflitos"></a>

## Aula 09.05 — Dependências Transitivas e Conflitos

**Conceito e fundamento**

Uma biblioteca pode trazer outras dependências transitivamente. Maven normalmente resolve conflitos pela definição mais próxima e, em empate, pela primeira declaração; uso `dependency:tree`, exclusões e versões gerenciadas para tornar o resultado explícito.

**Aplicação prática e aprofundamento**

Investigue `NoSuchMethodError` com `mvn dependency:tree`. Fixe versão compatível, use exclusão somente com justificativa e execute testes.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-dependencies-vs-dependencymanagement"></a>

## Aula 09.06 — dependencies vs dependencyManagement

**Conceito e fundamento**

`dependencies` declara o que o módulo usa. `dependencyManagement` centraliza versões e configurações para quando essas dependências forem usadas, sem adicioná-las automaticamente ao classpath.

**Aplicação prática e aprofundamento**

Crie POM pai que gerencia versão e módulo que declara uso efetivo. Mostre que dependencyManagement não inclui biblioteca por si só.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-bom-e-parent-pom"></a>

## Aula 09.07 — BOM e Parent POM

**Conceito e fundamento**

BOM reúne versões compatíveis de dependências e pode ser importado em `dependencyManagement`. Parent POM também permite herdar configuração de build e plugins; importar um BOM não equivale a herdar todo um parent.

**Aplicação prática e aprofundamento**

Importe um BOM Spring e compare com herança de parent. Identifique gerenciamento de plugins e propriedades que o BOM não traz automaticamente.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-plugins-e-surefire-vs-failsafe"></a>

## Aula 09.08 — Plugins e Surefire vs Failsafe

**Conceito e fundamento**

Plugins executam tarefas do build. Surefire normalmente cuida de testes unitários; Failsafe organiza testes de integração e sua verificação, quando configurado. O nome da fase não garante sozinho que todos os testes existentes serão executados.

**Aplicação prática e aprofundamento**

Separe `*Test` e `*IT` e configure Surefire e Failsafe. Execute verify e confirme relatórios; não presuma que apenas a convenção de nome basta.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-gradle-e-tasks"></a>

## Aula 09.09 — Gradle e Tasks

**Conceito e fundamento**

Gradle modela o build como um grafo de tasks e oferece scripts Kotlin ou Groovy. Os conceitos de dependências, versões, isolamento e reprodutibilidade continuam importantes, mesmo com uma configuração mais programável.

**Aplicação prática e aprofundamento**

Inspecione `./gradlew tasks` e `dependencies`; identifique grafo, cache e configurações de dependência sem executar tarefas desnecessárias.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-wrappers-versoes-e-toolchains"></a>

## Aula 09.10 — Wrappers, Versões e Toolchains

**Conceito e fundamento**

Wrappers fixam a versão da ferramenta; toolchains selecionam o JDK usado no build. Também alinho a versão alvo, por exemplo com `--release`, porque a versão do Java instalado não garante compatibilidade do artefato produzido.

**Aplicação prática e aprofundamento**

Fixe versão do Maven ou Gradle pelo wrapper e JDK por toolchain. Use `--release` para garantir APIs e bytecode da versão alvo.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-jar-executable-jar-e-war"></a>

## Aula 09.11 — JAR, Executable JAR e WAR

**Conceito e fundamento**

JAR empacota classes e recursos; um JAR executável pode incluir inicialização e dependências conforme a ferramenta. WAR é voltado ao modelo de aplicação web em container Servlet. A forma de empacotar deve corresponder ao ambiente de deploy.

**Aplicação prática e aprofundamento**

Inspecione `jar tf app.jar`, manifesto e layout de um JAR Boot. Compare executar com `java -jar` e publicar WAR em container.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="build-dependencias-resumo-de-entrevista"></a>

## Aula 09.12 — Resumo de Entrevista

**Conceito e fundamento**

Trato build e dependências como parte do comportamento da aplicação. Controlo versões, scopes, plugins e JDK, verifico conflitos transitivos e produzo um artefato reproduzível antes de promovê-lo entre ambientes.

**Aplicação prática e aprofundamento**

Explique como resolveria dependência incompatível apenas na produção. Apresente comandos, versões, artefato e evidência de build reproduzível.

[↑ Sumário do tópico](#build-dependencias-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-sumario"></a>

# 10. SQL & Bancos Relacionais

**40 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [10.01 — Visão Geral — SQL](#sql-visao-geral-sql)
- [10.02 — SELECT, INSERT, UPDATE e DELETE](#sql-sql-bancos-relacionais-select-insert-update-e-delete)
- [10.03 — Primary Key, Unique e Foreign Key](#sql-primary-key-unique-e-foreign-key)
- [10.04 — NOT NULL, CHECK e Integridade](#sql-sql-bancos-relacionais-not-null-check-e-integridade)
- [10.05 — Normalização vs Desnormalização](#sql-normalizacao-vs-desnormalizacao)
- [10.06 — NULL](#sql-null)
- [10.07 — Ordem Lógica de uma Consulta](#sql-sql-bancos-relacionais-ordem-logica-de-uma-consulta)
- [10.08 — INNER JOIN, LEFT JOIN, RIGHT JOIN e FULL JOIN](#sql-inner-join-left-join-right-join-e-full-join)
- [10.09 — WHERE vs HAVING](#sql-where-vs-having)
- [10.10 — GROUP BY](#sql-group-by)
- [10.11 — CTE vs Subquery](#sql-cte-vs-subquery)
- [10.12 — Window Functions](#sql-window-functions)
- [10.13 — EXISTS vs IN vs JOIN](#sql-exists-vs-in-vs-join)
- [10.14 — NOT IN e NULL](#sql-sql-bancos-relacionais-not-in-e-null)
- [10.15 — UNION vs UNION ALL](#sql-union-vs-union-all)
- [10.16 — DELETE vs TRUNCATE vs DROP](#sql-delete-vs-truncate-vs-drop)
- [10.17 — Prepared Statements e SQL Injection](#sql-prepared-statements-e-sql-injection)
- [10.18 — Índices](#sql-indices)
- [10.19 — Índice Composto e Ordem das Colunas](#sql-indice-composto-e-ordem-das-colunas)
- [10.20 — Índice de Cobertura, Parcial e Funcional](#sql-sql-bancos-relacionais-indice-de-cobertura-parcial-e-funcional)
- [10.21 — Seletividade e Cardinalidade](#sql-seletividade-e-cardinalidade)
- [10.22 — Sargabilidade](#sql-sargabilidade)
- [10.23 — Quando um índice pode não ser usado](#sql-quando-um-indice-pode-nao-ser-usado)
- [10.24 — Execution Plan](#sql-execution-plan)
- [10.25 — Otimização de Query em Produção](#sql-otimizacao-de-query-em-producao)
- [10.26 — Paginação OFFSET vs Keyset](#sql-paginacao-offset-vs-keyset)
- [10.27 — N+1 Queries](#sql-n-1-queries)
- [10.28 — ACID](#sql-acid)
- [10.29 — Isolation Levels](#sql-isolation-levels)
- [10.30 — Dirty Read, Non-repeatable Read e Phantom Read](#sql-sql-bancos-relacionais-dirty-read-non-repeatable-read-e-phantom-read)
- [10.31 — Lost Update e Write Skew](#sql-sql-bancos-relacionais-lost-update-e-write-skew)
- [10.32 — MVCC](#sql-mvcc)
- [10.33 — PostgreSQL vs Oracle: Isolamento](#sql-sql-bancos-relacionais-postgresql-vs-oracle-isolamento)
- [10.34 — Locks](#sql-locks)
- [10.35 — Optimistic vs Pessimistic Concurrency](#sql-optimistic-vs-pessimistic-concurrency)
- [10.36 — Atualização Condicional Atômica](#sql-sql-bancos-relacionais-atualizacao-condicional-atomica)
- [10.37 — Deadlock no Banco](#sql-deadlock-no-banco)
- [10.38 — Transação Longa](#sql-transacao-longa)
- [10.39 — Connection Pool e Saturação](#sql-sql-bancos-relacionais-connection-pool-e-saturacao)
- [10.40 — Resumo de Entrevista](#sql-resposta-completa-de-entrevista-sql)

---

<a id="sql-visao-geral-sql"></a>

## Aula 10.01 — Visão Geral — SQL

**Conceito e fundamento**

SQL é a linguagem usada para consultar e manipular dados em bancos relacionais. Em uma entrevista, eu separo o tema em modelagem, consultas, índices, transações e concorrência. Para performance, não olho apenas a query: considero cardinalidade, seletividade, índices, volume de dados e o plano de execução.

**Aplicação prática e aprofundamento**

Modele tabelas pedido, item e cliente. Relacione consultas JDBC/JPA, constraints, transações e plano de execução.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-select-insert-update-e-delete"></a>

## Aula 10.02 — SELECT, INSERT, UPDATE e DELETE

**Conceito e fundamento**

`SELECT` consulta dados; `INSERT` adiciona linhas; `UPDATE` altera; `DELETE` remove. Defino filtros e limites transacionais antes de executar mudanças, considerando constraints, índices e quantas linhas realmente serão afetadas.

**Aplicação prática e aprofundamento**

Escreva CRUD parametrizado para pedidos; verifique linhas afetadas e rollback. Evite UPDATE ou DELETE sem filtro não intencional.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-primary-key-unique-e-foreign-key"></a>

## Aula 10.03 — Primary Key, Unique e Foreign Key

**Conceito e fundamento**

Primary Key identifica unicamente cada linha e não permite `NULL`. Uma constraint `UNIQUE` também garante unicidade, mas sua semântica de `NULL` pode variar entre bancos. Foreign Key garante integridade referencial entre tabelas. Eu uso constraints no banco porque consistência não deve depender apenas da aplicação.

**Aplicação prática e aprofundamento**

Defina PK de pedido, UNIQUE de chave idempotente e FK de itens. Teste duplicidade e referência inexistente também por SQL direto.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-not-null-check-e-integridade"></a>

## Aula 10.04 — NOT NULL, CHECK e Integridade

**Conceito e fundamento**

`NOT NULL` exige preenchimento; `CHECK` restringe valores conforme uma expressão; chaves e unicidade completam a integridade. Regras que o banco consegue garantir devem permanecer protegidas contra acessos concorrentes e outros clientes além da aplicação.

**Aplicação prática e aprofundamento**

Crie `NOT NULL` e `CHECK (quantidade > 0)`; observe que CHECK sozinho pode aceitar NULL conforme a lógica ternária.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-normalizacao-vs-desnormalizacao"></a>

## Aula 10.05 — Normalização vs Desnormalização

**Conceito e fundamento**

Normalização reduz redundância e anomalias de atualização, normalmente separando entidades e relacionamentos em tabelas coerentes. Desnormalização duplica ou pré-calcula dados para reduzir joins ou acelerar leitura. Eu começo normalizado e desnormalizo apenas quando existe um requisito de performance comprovado, aceitando o custo adicional de consistência.

**Aplicação prática e aprofundamento**

Normalize cliente e endereço; avalie snapshot de endereço de entrega no pedido como desnormalização intencional e historicamente correta.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-null"></a>

## Aula 10.06 — NULL

**Conceito e fundamento**

`NULL` representa ausência ou valor desconhecido e não deve ser comparado com `=`. Uso `IS NULL` e `IS NOT NULL`. Também lembro que lógica com `NULL` é ternária — true, false e unknown — e isso afeta filtros, joins e agregações.

**Aplicação prática e aprofundamento**

Compare `COUNT(*)` e `COUNT(coluna)` com valores nulos e filtros `IS NULL`. Teste a lógica UNKNOWN.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-ordem-logica-de-uma-consulta"></a>

## Aula 10.07 — Ordem Lógica de uma Consulta

**Conceito e fundamento**

Como modelo de raciocínio, considero FROM/JOIN, WHERE, GROUP BY, HAVING, SELECT e ORDER BY, seguidos da limitação do resultado. O otimizador pode escolher outra ordem física, preservando a semântica da consulta.

**Aplicação prática e aprofundamento**

Leia consulta com joins, agregação e ordenação. Explique por que alias do SELECT pode não estar disponível no WHERE.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-inner-join-left-join-right-join-e-full-join"></a>

## Aula 10.08 — INNER JOIN, LEFT JOIN, RIGHT JOIN e FULL JOIN

**Conceito e fundamento**

`INNER JOIN` retorna somente linhas com correspondência entre os lados. `LEFT JOIN` preserva todas as linhas da tabela à esquerda e retorna `NULL` quando não existe correspondência à direita. `RIGHT JOIN` faz o inverso e `FULL JOIN` preserva linhas dos dois lados. Na prática, escolho o JOIN de acordo com a semântica do relacionamento, não por performance presumida.

**Aplicação prática e aprofundamento**

Consulte clientes com e sem pedido via LEFT JOIN. Observe multiplicação de linhas e o efeito de filtrar lado direito no WHERE versus ON.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-where-vs-having"></a>

## Aula 10.09 — WHERE vs HAVING

**Conceito e fundamento**

`WHERE` filtra linhas antes da agregação. `HAVING` filtra grupos depois do `GROUP BY`. Sempre que o filtro não depende de uma função agregadora, prefiro colocá-lo no `WHERE` para reduzir o conjunto de dados antes da agregação.

**Aplicação prática e aprofundamento**

Some vendas por cliente filtrando status antes e total agregado depois. Explique por que não são filtros intercambiáveis.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-group-by"></a>

## Aula 10.10 — GROUP BY

**Conceito e fundamento**

`GROUP BY` agrupa linhas para aplicar funções agregadoras como `COUNT`, `SUM`, `AVG`, `MIN` e `MAX`. Um cuidado importante é que colunas selecionadas fora de agregações precisam respeitar as regras de agrupamento do banco. Em produção também observo o custo de ordenar ou agregar grandes volumes.

**Aplicação prática e aprofundamento**

Agrupe pedidos por status e calcule COUNT e SUM. Teste grupos com NULL e coluna selecionada sem agregação válida.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-cte-vs-subquery"></a>

## Aula 10.11 — CTE vs Subquery

**Conceito e fundamento**

CTE melhora legibilidade e permite estruturar consultas complexas, além de suportar recursão em bancos que oferecem CTE recursiva. Subquery pode ser suficiente para casos pequenos. Não assumo que CTE é automaticamente mais rápida ou mais lenta: o otimizador pode tratá-las de maneiras diferentes, então performance deve ser validada no plano.

**Aplicação prática e aprofundamento**

Reescreva subquery como CTE legível e compare planos reais. Não assuma materialização obrigatória em todos os bancos.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-window-functions"></a>

## Aula 10.12 — Window Functions

**Conceito e fundamento**

Window Functions calculam valores sobre um conjunto relacionado de linhas sem colapsar o resultado como um `GROUP BY`. Exemplos são `ROW_NUMBER`, `RANK`, `LAG`, `LEAD` e agregações com `OVER`. São muito úteis para ranking, comparação com linha anterior e acumulados sem recorrer a várias subqueries.

**Aplicação prática e aprofundamento**

Calcule ranking por cliente com `ROW_NUMBER() OVER (PARTITION BY cliente_id ORDER BY data DESC,id DESC)`. Compare com GROUP BY.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-exists-vs-in-vs-join"></a>

## Aula 10.13 — EXISTS vs IN vs JOIN

**Conceito e fundamento**

`EXISTS`, `IN` e `JOIN` expressam necessidades diferentes e otimizadores modernos podem gerar planos equivalentes em alguns casos. Uso `EXISTS` quando quero testar existência, `JOIN` quando preciso combinar dados e `IN` quando a semântica de pertencimento é clara. Para performance, comparo os planos em vez de aplicar uma regra universal.

**Aplicação prática e aprofundamento**

Busque clientes com ao menos um pedido via EXISTS, IN e JOIN. Observe duplicação no JOIN e compare planos.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-not-in-e-null"></a>

## Aula 10.14 — NOT IN e NULL

**Conceito e fundamento**

Se o conjunto de `NOT IN` contiver `NULL`, comparações podem resultar em unknown e excluir linhas inesperadamente. Para testar ausência, `NOT EXISTS` costuma expressar melhor a intenção, desde que a correlação e a regra para valores nulos estejam corretas.

**Aplicação prática e aprofundamento**

Teste `WHERE id NOT IN (1,NULL)` e reescreva como NOT EXISTS correlacionado. Defina a regra para chaves nulas.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-union-vs-union-all"></a>

## Aula 10.15 — UNION vs UNION ALL

**Conceito e fundamento**

`UNION` combina resultados removendo duplicados; `UNION ALL` apenas concatena os conjuntos. Como remover duplicados exige trabalho adicional, prefiro `UNION ALL` quando duplicidade é aceitável ou impossível pela lógica do domínio.

**Aplicação prática e aprofundamento**

Combine resultados de dois períodos com UNION ALL; use UNION somente se remover duplicatas fizer parte da semântica.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-delete-vs-truncate-vs-drop"></a>

## Aula 10.16 — DELETE vs TRUNCATE vs DROP

**Conceito e fundamento**

`DELETE` remove linhas e permite filtro com `WHERE`. `TRUNCATE` remove os dados da tabela de forma mais ampla e costuma ter comportamento e logging diferentes conforme o banco. `DROP` remove o próprio objeto da estrutura. Detalhes de transação, identidade e rollback variam entre SGBDs, então evito generalizar além disso.

**Aplicação prática e aprofundamento**

Compare comandos em tabela descartável e verifique rollback no SGBD escolhido. Não use tabela real para experimentar TRUNCATE ou DROP.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-prepared-statements-e-sql-injection"></a>

## Aula 10.17 — Prepared Statements e SQL Injection

**Conceito e fundamento**

Para evitar SQL Injection, não concateno entrada do usuário na query. Uso parâmetros através de prepared statements ou APIs que façam binding corretamente. Isso separa dado de código SQL; validação de entrada continua importante, mas não substitui parametrização.

**Aplicação prática e aprofundamento**

Use `PreparedStatement` com `?` e binding de ID. Para nomes de colunas de ordenação, use allowlist, pois identificadores não são parâmetros comuns.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-indices"></a>

## Aula 10.18 — Índices

**Conceito e fundamento**

Índice é uma estrutura auxiliar que reduz o custo de localizar dados, normalmente evitando varrer toda a tabela. O trade-off é que índices ocupam espaço e aumentam o custo de `INSERT`, `UPDATE` e `DELETE`, porque também precisam ser mantidos. Portanto, não considero 'mais índices' automaticamente melhor.

**Aplicação prática e aprofundamento**

Crie índice em `cliente_id`; compare leituras e custo de inserção. Meça o plano com dados e estatísticas representativos.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-indice-composto-e-ordem-das-colunas"></a>

## Aula 10.19 — Índice Composto e Ordem das Colunas

**Conceito e fundamento**

Em um índice composto, a ordem das colunas é importante. Eu defino a ordem com base nos padrões reais de filtro, join e ordenação. Em índices B-tree, consultas tendem a aproveitar melhor os prefixos iniciais do índice; por isso um índice em `(cliente_id, status, data)` não equivale a um índice em `(status, cliente_id, data)`.

**Aplicação prática e aprofundamento**

Compare índices `(cliente_id, data)` e `(data, cliente_id)` para filtros e ordenação. Considere igualdade, intervalo e distribuição.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-indice-de-cobertura-parcial-e-funcional"></a>

## Aula 10.20 — Índice de Cobertura, Parcial e Funcional

**Conceito e fundamento**

Um índice pode incluir dados suficientes para reduzir acesso à tabela, cobrir apenas parte das linhas ou indexar expressões, quando o banco permite. A utilidade depende da consulta e do SGBD; validação por plano real é indispensável.

**Aplicação prática e aprofundamento**

Avalie um índice para pedidos abertos e outro sobre `lower(email)` no PostgreSQL. Identifique compatibilidade e custo de manutenção.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-seletividade-e-cardinalidade"></a>

## Aula 10.21 — Seletividade e Cardinalidade

**Conceito e fundamento**

Cardinalidade descreve quantos valores distintos existem em uma coluna e seletividade indica o quanto um predicado reduz o conjunto de linhas. Índices tendem a ser mais úteis quando a consulta elimina uma parcela relevante dos dados. Para colunas com poucos valores distintos, o otimizador pode preferir um scan dependendo da distribuição e do volume.

**Aplicação prática e aprofundamento**

Compare status pouco distinto e ID único; investigue distribuição desigual. Observe cardinalidade estimada de cada operador no plano.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sargabilidade"></a>

## Aula 10.22 — Sargabilidade

**Conceito e fundamento**

Uma condição sargable permite que o banco use um índice de forma eficiente para localizar o intervalo de dados. Por exemplo, aplicar uma função diretamente sobre a coluna filtrada pode impedir ou reduzir o uso do índice. Eu tento escrever o predicado de forma que a coluna indexada permaneça pesquisável e valido o resultado no execution plan.

**Aplicação prática e aprofundamento**

Reescreva `DATE(data)=?` como intervalo de timestamps com limites coerentes de fuso. Compare planos e resultados.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-quando-um-indice-pode-nao-ser-usado"></a>

## Aula 10.23 — Quando um índice pode não ser usado

**Conceito e fundamento**

Um índice pode não ser escolhido quando o filtro retorna grande parte da tabela, quando existe conversão ou função sobre a coluna indexada, quando a estatística está ruim ou quando outro plano é estimado como mais barato. Por isso eu confirmo com o plano de execução em vez de assumir que criar um índice garante seu uso.

**Aplicação prática e aprofundamento**

Execute consulta que retorna grande parte da tabela e observe escolha de scan. Explique por que não forçar índice sem evidência.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-execution-plan"></a>

## Aula 10.24 — Execution Plan

**Conceito e fundamento**

O execution plan mostra como o otimizador pretende executar uma consulta: scans, seeks, joins, ordenações, estimativas de linhas e custos relativos. Para investigar query lenta, eu comparo estimativa com quantidade real de linhas, verifico scans inesperados, joins caros, sorts, índices ausentes e estatísticas. O objetivo é encontrar a causa, não apenas 'forçar índice'.

**Aplicação prática e aprofundamento**

Use EXPLAIN e, em ambiente seguro, EXPLAIN ANALYZE. Compare rows estimadas e reais, loops, buffers e sorts; lembre que ANALYZE executa a consulta.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-otimizacao-de-query-em-producao"></a>

## Aula 10.25 — Otimização de Query em Produção

**Conceito e fundamento**

Eu começo pela evidência: latência, frequência, volume retornado e execution plan. Depois verifico filtros, joins, índices, cardinalidade, estatísticas, quantidade de linhas lidas versus retornadas e possíveis operações O(n) desnecessárias. Só então considero reescrever a query, criar ou alterar índice, paginar ou remodelar o acesso.

**Aplicação prática e aprofundamento**

Uma listagem ficou lenta com crescimento de dados. Capture SQL, parâmetros, volume, plano e tempo de pool antes de modificar índices.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-paginacao-offset-vs-keyset"></a>

## Aula 10.26 — Paginação OFFSET vs Keyset

**Conceito e fundamento**

Paginação com `OFFSET/LIMIT` é simples, mas offsets altos podem exigir que o banco percorra e descarte muitas linhas e podem gerar inconsistência visual quando os dados mudam entre páginas. Keyset pagination usa a última chave ordenada como cursor e costuma escalar melhor para grandes volumes, desde que exista ordenação estável e índice adequado.

**Aplicação prática e aprofundamento**

Compare páginas altas com OFFSET e cursor `(data,id)` em ordenação estável. Avalie navegação aleatória e mudanças concorrentes.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-n-1-queries"></a>

## Aula 10.27 — N+1 Queries

**Conceito e fundamento**

N+1 acontece quando uma consulta inicial carrega uma coleção de registros e depois são executadas consultas adicionais para cada item. O efeito é aumento de round-trips e latência. Eu detecto por logs ou APM e resolvo alterando a estratégia de carregamento, usando joins, batch ou queries específicas conforme o caso.

**Aplicação prática e aprofundamento**

Carregue 100 pedidos e acesse cliente individualmente; conte statements. Compare JOIN FETCH, batch e projection com paginação.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-acid"></a>

## Aula 10.28 — ACID

**Conceito e fundamento**

ACID significa Atomicidade, Consistência, Isolamento e Durabilidade. Atomicidade garante que a transação seja aplicada por inteiro ou revertida; consistência preserva regras e constraints; isolamento controla interferência entre transações concorrentes; durabilidade garante que um commit confirmado sobreviva a falhas conforme as garantias do banco.

**Aplicação prática e aprofundamento**

Modele transferência de saldo em uma transação. Identifique rollback, constraints, concorrência e durabilidade do commit.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-isolation-levels"></a>

## Aula 10.29 — Isolation Levels

**Conceito e fundamento**

Os níveis clássicos são `READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ` e `SERIALIZABLE`. Quanto maior o isolamento, menor a possibilidade de fenômenos como dirty read, non-repeatable read e phantom read, mas potencialmente maior o custo de concorrência. O comportamento exato depende do banco e do uso de locks ou MVCC.

**Aplicação prática e aprofundamento**

Abra duas sessões SQL e repita leituras em níveis diferentes. Registre fenômenos e diferenças do SGBD em vez de decorar tabela universal.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-dirty-read-non-repeatable-read-e-phantom-read"></a>

## Aula 10.30 — Dirty Read, Non-repeatable Read e Phantom Read

**Conceito e fundamento**

Dirty read lê alterações ainda não confirmadas. Non-repeatable read observa mudança na mesma linha entre leituras; phantom read observa mudança no conjunto de linhas que satisfaz um filtro. A prevenção depende do isolamento e da implementação do banco.

**Aplicação prática e aprofundamento**

Demonstre em duas sessões alteração não confirmada, mudança da mesma linha e entrada nova em intervalo. Classifique cada fenômeno observado.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-lost-update-e-write-skew"></a>

## Aula 10.31 — Lost Update e Write Skew

**Conceito e fundamento**

Lost update ocorre quando uma escrita sobrescreve indevidamente outra. Write skew pode ocorrer quando transações alteram linhas diferentes após ler uma condição comum, violando uma regra conjunta; versão em uma única linha não resolve toda invariante entre várias linhas.

**Aplicação prática e aprofundamento**

Simule atualização perdida de saldo e regra de dois médicos de plantão em linhas distintas. Compare versão por linha e proteção de invariante global.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-mvcc"></a>

## Aula 10.32 — MVCC

**Conceito e fundamento**

MVCC, Multi-Version Concurrency Control, mantém versões de linhas para permitir que leituras e escritas concorram com menos bloqueio em determinados níveis de isolamento. Isso melhora concorrência, mas não elimina conflitos, locks ou necessidade de entender o isolamento específico do banco.

**Aplicação prática e aprofundamento**

Abra transação de leitura enquanto outra altera registros. Explique snapshots, manutenção de versões antigas e conflitos de escrita.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-postgresql-vs-oracle-isolamento"></a>

## Aula 10.33 — PostgreSQL vs Oracle: Isolamento

**Conceito e fundamento**

Ambos usam READ COMMITTED como padrão em configurações usuais, mas as garantias não são intercambiáveis. PostgreSQL trata READ UNCOMMITTED como READ COMMITTED e oferece REPEATABLE READ; Oracle não oferece todos os mesmos níveis. Verifico snapshots, conflitos e necessidade de retry na documentação do banco. [PostgreSQL](https://www.postgresql.org/docs/current/transaction-iso.html) · [Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/26/cncpt/data-concurrency-and-consistency.html)

**Aplicação prática e aprofundamento**

Compare a mesma sequência de transações em Oracle e PostgreSQL. Consulte documentação das versões e planeje retry em erros de serialização.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-locks"></a>

## Aula 10.34 — Locks

**Conceito e fundamento**

Locks coordenam acesso concorrente aos dados para preservar consistência. Podem existir locks de leitura e escrita em diferentes granularidades conforme o banco. O problema aparece quando transações seguram locks por tempo demais, aumentando espera, latência e risco de deadlock. Por isso mantenho transações curtas e acesso aos recursos em ordem previsível.

**Aplicação prática e aprofundamento**

Execute `SELECT ... FOR UPDATE` em duas sessões de teste. Identifique tempo de espera, ordem de aquisição e limite transacional.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-optimistic-vs-pessimistic-concurrency"></a>

## Aula 10.35 — Optimistic vs Pessimistic Concurrency

**Conceito e fundamento**

Concorrência otimista assume que conflitos são raros e detecta alteração concorrente, por exemplo usando uma coluna de versão. Concorrência pessimista bloqueia o recurso antes da alteração. Eu prefiro otimista quando conflitos são raros e pessimista quando o custo de conflito é alto e a contenção esperada justifica o bloqueio.

**Aplicação prática e aprofundamento**

Compare coluna `version` com `SELECT FOR UPDATE` para estoque disputado. Defina como tratar conflito e quanto tempo manter bloqueio.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-atualizacao-condicional-atomica"></a>

## Aula 10.36 — Atualização Condicional Atômica

**Conceito e fundamento**

Posso proteger uma regra com uma única atualização, como decrementar estoque apenas quando ele é suficiente. Verifico a quantidade de linhas afetadas e uso transação e constraints conforme necessário, evitando o intervalo vulnerável entre consultar e atualizar separadamente.

**Aplicação prática e aprofundamento**

Execute `UPDATE estoque SET quantidade=quantidade-? WHERE id=? AND quantidade>=?`. Valide quantidade positiva e linhas afetadas.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-deadlock-no-banco"></a>

## Aula 10.37 — Deadlock no Banco

**Conceito e fundamento**

Deadlock ocorre quando transações criam uma espera circular por locks. O banco normalmente detecta o ciclo e aborta uma das transações. Para reduzir a ocorrência, mantenho transações curtas, adquiro recursos em ordem consistente, garanto bons índices para evitar bloquear linhas desnecessárias e preparo a aplicação para retry da transação vítima quando apropriado.

**Aplicação prática e aprofundamento**

Em duas sessões de teste, atualize A e B em ordem inversa. Identifique vítima e implemente retry da transação inteira, não de statement isolado.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-transacao-longa"></a>

## Aula 10.38 — Transação Longa

**Conceito e fundamento**

Transações longas mantêm recursos, versões ou locks por mais tempo, aumentando contenção e consumo do banco. Em serviços backend, procuro manter o boundary transacional apenas ao redor do trabalho que realmente precisa ser atômico e evito chamadas remotas lentas dentro da transação sempre que possível.

**Aplicação prática e aprofundamento**

Simule chamada HTTP lenta dentro de uma transação. Observe conexão e locks retidos; redesenhe o boundary sem perder atomicidade local.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-sql-bancos-relacionais-connection-pool-e-saturacao"></a>

## Aula 10.39 — Connection Pool e Saturação

**Conceito e fundamento**

O pool reutiliza conexões e limita quantas operações acessam o banco simultaneamente. Observo espera por conexão, transações longas e capacidade do banco; aumentar o pool pode apenas transferir a sobrecarga para o servidor.

**Aplicação prática e aprofundamento**

Meça conexões ativas, pendentes e tempo de aquisição do HikariCP. Compare tamanho do pool com capacidade total do banco e número de réplicas.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="sql-resposta-completa-de-entrevista-sql"></a>

## Aula 10.40 — Resumo de Entrevista

**Conceito e fundamento**

Em bancos relacionais, combino modelagem e constraints com consultas, índices e transações. Escolho isolamento e controle de concorrência conforme as invariantes. Para performance, parto de queries reais e planos de execução, considerando volume, estatísticas, locks e custo de leitura e escrita.

**Aplicação prática e aprofundamento**

Defenda uma estratégia para consulta lenta e outra para estoque concorrente. Cite planos, constraints, isolamento, locks e trade-offs de retry.

[↑ Sumário do tópico](#sql-sql-bancos-relacionais-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-sumario"></a>

# 11. HTTP e APIs REST

**16 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [11.01 — Visão Geral](#http-rest-visao-geral)
- [11.02 — Recursos, URIs e Contratos](#http-rest-recursos-uris-e-contratos)
- [11.03 — GET, POST, PUT, PATCH e DELETE](#http-rest-get-post-put-patch-e-delete)
- [11.04 — Métodos Seguros e Idempotentes](#http-rest-metodos-seguros-e-idempotentes)
- [11.05 — Códigos de Status HTTP](#http-rest-codigos-de-status-http)
- [11.06 — Headers, Content-Type e Accept](#http-rest-headers-content-type-e-accept)
- [11.07 — REST Stateless](#http-rest-rest-stateless)
- [11.08 — Paginação, Filtros e Ordenação](#http-rest-paginacao-filtros-e-ordenacao)
- [11.09 — Erros e Problem Details](#http-rest-erros-e-problem-details)
- [11.10 — OpenAPI e Documentação de Contrato](#http-rest-openapi-e-documentacao-de-contrato)
- [11.11 — Idempotency Key em APIs](#http-rest-idempotency-key-em-apis)
- [11.12 — Cache HTTP, ETag e If-Match](#http-rest-cache-http-etag-e-if-match)
- [11.13 — TLS e Segurança de Transporte](#http-rest-tls-e-seguranca-de-transporte)
- [11.14 — DNS, Conexões e Timeouts](#http-rest-dns-conexoes-e-timeouts)
- [11.15 — REST, RPC e gRPC](#http-rest-rest-rpc-e-grpc)
- [11.16 — Resumo de Entrevista](#http-rest-resumo-de-entrevista)

---

<a id="http-rest-visao-geral"></a>

## Aula 11.01 — Visão Geral

**Conceito e fundamento**

HTTP define a troca de mensagens entre cliente e servidor; REST é um estilo arquitetural baseado em recursos e interface uniforme. Uma API JSON sobre HTTP não se torna REST apenas por usar URLs e controllers.

**Aplicação prática e aprofundamento**

Modele pedidos como recursos e separe semântica HTTP de REST. Identifique interface uniforme, stateless e cacheabilidade.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-recursos-uris-e-contratos"></a>

## Aula 11.02 — Recursos, URIs e Contratos

**Conceito e fundamento**

Modelo recursos com identificadores estáveis e contratos claros de entrada, saída e erro. Evito expor diretamente entidades de persistência, pois isso acopla a API ao schema e pode revelar dados indevidos.

**Aplicação prática e aprofundamento**

Defina URI `/pedidos/{id}`, DTO de criação e representação de resposta. Separe modelo JPA do contrato público.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-get-post-put-patch-e-delete"></a>

## Aula 11.03 — GET, POST, PUT, PATCH e DELETE

**Conceito e fundamento**

`GET` consulta; `POST` submete processamento ou criação; `PUT` cria ou substitui a representação do recurso alvo; `PATCH` aplica alterações parciais; `DELETE` solicita remoção. O significado deve seguir o contrato HTTP e a regra de negócio.

**Aplicação prática e aprofundamento**

Modele criação, consulta, substituição, alteração parcial e exclusão. Teste semântica de repetição de cada método.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-metodos-seguros-e-idempotentes"></a>

## Aula 11.04 — Métodos Seguros e Idempotentes

**Conceito e fundamento**

Métodos seguros, como `GET`, não solicitam mudança de estado de negócio. `PUT` e `DELETE` são idempotentes por semântica, embora respostas possam variar; `POST` e `PATCH` podem receber mecanismos de idempotência, mas ela não é garantida pelo método.

**Aplicação prática e aprofundamento**

Repita PUT e DELETE com mesma entrada; compare efeito pretendido e códigos retornados. Explique por que GET não deve efetuar cobrança.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-codigos-de-status-http"></a>

## Aula 11.05 — Códigos de Status HTTP

**Conceito e fundamento**

`200` indica sucesso, `201` criação e `204` sucesso sem corpo; `400` entrada inválida, `401` ausência de autenticação válida, `403` proibição e `404` recurso não encontrado. `409` sinaliza conflito, `429` excesso de requisições e `5xx` falhas do servidor.

**Aplicação prática e aprofundamento**

Escolha status para pedido criado, conflito de versão, ausência de autenticação e limite excedido. Diferencie erro de cliente e servidor.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-headers-content-type-e-accept"></a>

## Aula 11.06 — Headers, Content-Type e Accept

**Conceito e fundamento**

`Content-Type` informa o formato enviado; `Accept` indica formatos aceitos na resposta. Headers também transportam autenticação, cache e rastreamento; trato esses valores como parte do contrato e não como substitutos da autorização.

**Aplicação prática e aprofundamento**

Envie JSON com Content-Type e negocie formato via Accept. Teste 415 e 406 conforme configuração do endpoint.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-rest-stateless"></a>

## Aula 11.07 — REST Stateless

**Conceito e fundamento**

Uma requisição deve trazer o contexto necessário para ser entendida sem depender de uma sessão conversacional no servidor. Stateless não significa ausência de banco nem de estado de negócio; significa reduzir dependência de contexto de interação armazenado entre chamadas.

**Aplicação prática e aprofundamento**

Distribua chamadas entre duas réplicas sem sessão conversacional. Explique por que banco de pedidos continua necessário.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-paginacao-filtros-e-ordenacao"></a>

## Aula 11.08 — Paginação, Filtros e Ordenação

**Conceito e fundamento**

Defino limites de página, filtros permitidos e ordenação estável. Para grandes volumes, cursores podem ser mais eficientes que offsets; um desempate único, como `id`, evita ambiguidades quando vários registros compartilham a mesma data.

**Aplicação prática e aprofundamento**

Defina `limit`, filtros permitidos e cursor com ID de desempate. Imponha limites para proteger o banco.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-erros-e-problem-details"></a>

## Aula 11.09 — Erros e Problem Details

**Conceito e fundamento**

Padronizo respostas de erro com código, descrição útil e identificador de rastreamento. Problem Details oferece um formato comum para APIs HTTP; evito retornar stack traces, detalhes internos ou informações sensíveis.

**Aplicação prática e aprofundamento**

Modele Problem Details com `type`, `title`, `status`, `detail` e correlation ID. Evite stack trace e dados pessoais no corpo.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-openapi-e-documentacao-de-contrato"></a>

## Aula 11.10 — OpenAPI e Documentação de Contrato

**Conceito e fundamento**

OpenAPI descreve rotas, parâmetros, schemas, respostas e mecanismos de segurança. A documentação deve evoluir com a API e apoiar validações; um contrato publicado sem testes de compatibilidade pode ficar desatualizado.

**Aplicação prática e aprofundamento**

Descreva contrato OpenAPI de criação de pedido incluindo respostas de erro. Valide compatibilidade em testes de consumidor.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-idempotency-key-em-apis"></a>

## Aula 11.11 — Idempotency Key em APIs

**Conceito e fundamento**

Uma chave idempotente permite reconhecer tentativas da mesma operação. Registro chave, resultado e vínculo com a requisição de forma atômica, definindo expiração e tratamento de chamadas concorrentes; reutilizar a chave com outro conteúdo deve ser detectado.

**Aplicação prática e aprofundamento**

Simule perda de resposta após pagamento e reenvio da mesma chave. Defina escopo, fingerprint, resultado persistido e concorrência.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-cache-http-etag-e-if-match"></a>

## Aula 11.12 — Cache HTTP, ETag e If-Match

**Conceito e fundamento**

`Cache-Control` orienta reutilização de respostas e `ETag` identifica uma versão da representação. `If-None-Match` ajuda na revalidação; `If-Match` condiciona uma alteração à versão esperada e pode impedir atualizações perdidas.

**Aplicação prática e aprofundamento**

Use ETag para GET condicional e If-Match para atualização. Teste 304 e 412 nos cenários correspondentes.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-tls-e-seguranca-de-transporte"></a>

## Aula 11.13 — TLS e Segurança de Transporte

**Conceito e fundamento**

TLS protege confidencialidade e integridade em trânsito e autentica o servidor por certificados. Isso não substitui autorização, validação de entrada nem proteção dos dados depois que chegam à aplicação.

**Aplicação prática e aprofundamento**

Compare HTTP e HTTPS em integração autorizada; valide cadeia e hostname. Explique quando mTLS autentica também o cliente.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-dns-conexoes-e-timeouts"></a>

## Aula 11.14 — DNS, Conexões e Timeouts

**Conceito e fundamento**

Uma chamada remota pode gastar tempo em resolução DNS, conexão, TLS e leitura. Configuro limites adequados a cada cliente e um prazo total da operação, porque limitar só a leitura pode deixar outras etapas sem proteção.

**Aplicação prática e aprofundamento**

Distribua um deadline entre DNS, conexão, TLS e leitura, considerando pool HTTP. Defina retries dentro do orçamento.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-rest-rpc-e-grpc"></a>

## Aula 11.15 — REST, RPC e gRPC

**Conceito e fundamento**

REST enfatiza recursos e semântica HTTP; RPC expressa chamadas de operações. gRPC oferece contratos tipados e streaming com Protobuf em seu uso comum, mas exige avaliar suporte dos clientes, infraestrutura e estratégia de evolução do contrato.

**Aplicação prática e aprofundamento**

Compare API pública REST e chamada interna gRPC tipada. Discuta suporte a streaming, tooling, proxies e evolução de schemas.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="http-rest-resumo-de-entrevista"></a>

## Aula 11.16 — Resumo de Entrevista

**Conceito e fundamento**

Projeto APIs com recursos, contratos, status e erros consistentes. Considero autenticação, autorização, idempotência, paginação, compatibilidade e timeouts desde o início, porque uma chamada HTTP também é uma fronteira sujeita a falhas.

**Aplicação prática e aprofundamento**

Desenhe contrato de uma API de pagamento robusta e explique métodos, status, idempotência, autenticação, cache e deadlines.

[↑ Sumário do tópico](#http-rest-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-ecossistema-spring-visao-geral-sumario"></a>

# 12. Ecossistema Spring — Visão Geral

**1 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [12.01 — Resumo do Ecossistema Spring](#spring-ecossistema-spring-visao-geral-resposta-de-60-segundos-sobre-o-ecossistema)

---

<a id="spring-ecossistema-spring-visao-geral-resposta-de-60-segundos-sobre-o-ecossistema"></a>

## Aula 12.01 — Resumo do Ecossistema Spring

**Conceito e fundamento**

Spring Core oferece IoC e beans; Boot simplifica configuração e operação; MVC trata HTTP; Data integra persistência; Security controla acesso; Cloud integra padrões distribuídos. Estudo primeiro as bases de Java, HTTP e banco para compreender as garantias e os limites dessas abstrações.

**Aplicação prática e aprofundamento**

Desenhe uma requisição Spring Boot: filtros Security, DispatcherServlet, serviço injetado pelo Core, transação Data JPA e banco. Identifique o que cada projeto fornece e quais abstrações exigem configuração.

[↑ Sumário do tópico](#spring-ecossistema-spring-visao-geral-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-sumario"></a>

# 13. Spring Core

**14 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [13.01 — Visão Geral](#spring-spring-core-visao-geral)
- [13.02 — IoC e Dependency Injection](#spring-spring-core-regra-pratica)
- [13.03 — Injeção por Construtor vs Campo](#spring-spring-core-injecao-por-construtor-vs-campo)
- [13.04 — Bean, Container e Ciclo de Vida](#spring-spring-core-5-ciclo-de-vida)
- [13.05 — @Component, @Service, @Repository e @Bean](#spring-spring-core-component-service-repository-e-bean)
- [13.06 — @Configuration e Component Scan](#spring-spring-core-configuration-e-component-scan)
- [13.07 — Escopos singleton, prototype e request](#spring-spring-core-escopos-singleton-prototype-e-request)
- [13.08 — @Primary, @Qualifier e @Lazy](#spring-spring-core-trade-off)
- [13.09 — Proxies e Self-invocation](#spring-spring-core-trade-off-2)
- [13.10 — AOP, JDK Proxy e Proxy de Classe](#spring-spring-core-aop-jdk-proxy-e-proxy-de-classe)
- [13.11 — @Async e Contexto de Execução](#spring-spring-core-async-e-contexto-de-execucao)
- [13.12 — Dependência Circular](#spring-spring-core-dependencia-circular)
- [13.13 — Configuração e Eventos Locais](#spring-spring-core-atencao)
- [13.14 — Resumo de Entrevista](#spring-spring-core-resposta-completa-de-entrevista)

---

<a id="spring-spring-core-visao-geral"></a>

## Aula 13.01 — Visão Geral

**Conceito e fundamento**

Spring Core fornece o container de IoC e o mecanismo de Dependency Injection. Em vez de as classes criarem diretamente suas dependências, o container gerencia esses objetos como beans e injeta as dependências necessárias. Isso reduz acoplamento e facilita testes, configuração e substituição de implementações.

**Aplicação prática e aprofundamento**

Crie um serviço Java puro com dependência no construtor e depois registre ambos no container. Identifique o que o Spring acrescenta ao design.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-regra-pratica"></a>

## Aula 13.02 — IoC e Dependency Injection

**Conceito e fundamento**

IoC é a inversão do controle de criação e gerenciamento dos objetos para o container. Dependency Injection é a forma como o container fornece essas dependências. Prefiro constructor injection porque deixa o contrato explícito e facilita testes.

**Aplicação prática e aprofundamento**

Construa manualmente CheckoutService e depois deixe ApplicationContext montar o grafo. Diferencie inversão de controle, DI e DIP.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-injecao-por-construtor-vs-campo"></a>

## Aula 13.03 — Injeção por Construtor vs Campo

**Conceito e fundamento**

Injeção por construtor explicita dependências obrigatórias e permite campos finais e testes diretos. Injeção em campo esconde parte do contrato e depende de infraestrutura para preenchimento; uso setters quando a dependência for realmente opcional e fizer sentido.

**Aplicação prática e aprofundamento**

Compare service com campo @Autowired e construtor único. Instancie ambos em teste sem Spring e avalie dependências obrigatórias explícitas.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-5-ciclo-de-vida"></a>

## Aula 13.04 — Bean, Container e Ciclo de Vida

**Conceito e fundamento**

Bean é um objeto gerenciado pelo container Spring. Seu ciclo pode incluir instanciação, injeção, pós-processamento, inicialização e destruição. O escopo singleton é por definição de bean e container; não garante thread safety e não justifica guardar estado de requisição em services.

**Aplicação prática e aprofundamento**

Observe construtor, `@PostConstruct`, pós-processadores e `@PreDestroy`. Explique por que singleton mutável exige segurança concorrente.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-component-service-repository-e-bean"></a>

## Aula 13.05 — @Component, @Service, @Repository e @Bean

**Conceito e fundamento**

`@Component` marca um componente detectável por varredura; `@Service` e `@Repository` expressam papéis especializados. `@Bean` registra explicitamente o resultado de um método, sendo útil para bibliotecas externas e criação controlada.

**Aplicação prática e aprofundamento**

Registre um serviço por @Service e um cliente externo por @Bean. Discuta especialização semântica de @Repository e tradução de exceções configurada.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-configuration-e-component-scan"></a>

## Aula 13.06 — @Configuration e Component Scan

**Conceito e fundamento**

`@Configuration` organiza definições de beans. Component scan descobre componentes nos pacotes configurados; escaneamento excessivo ou incorreto pode carregar configurações indevidas ou deixar dependências sem registro.

**Aplicação prática e aprofundamento**

Organize pacotes sob a classe principal e declare @Configuration com @Bean. Investigue bean ausente por component scan inadequado.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-escopos-singleton-prototype-e-request"></a>

## Aula 13.07 — Escopos singleton, prototype e request

**Conceito e fundamento**

Singleton reutiliza um bean no container; prototype cria instâncias a cada solicitação ao container; request associa um bean à requisição web. Injetar um prototype diretamente em singleton não gera uma instância nova em cada chamada do método.

**Aplicação prática e aprofundamento**

Injete prototype em singleton e compare duas chamadas; use ObjectProvider se precisar de resolução a cada uso. Avalie escopo request fora de contexto web.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-trade-off"></a>

## Aula 13.08 — @Primary, @Qualifier e @Lazy

**Conceito e fundamento**

Quando existem múltiplos beans do mesmo tipo, uso `@Primary` para definir o padrão ou `@Qualifier` para selecionar explicitamente. `@Lazy` posterga inicialização, mas deve ser usado com critério.

**Aplicação prática e aprofundamento**

Registre dois gateways do mesmo tipo e resolva ambiguidade com @Qualifier. Compare @Primary e inicialização tardia de @Lazy.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-trade-off-2"></a>

## Aula 13.09 — Proxies e Self-invocation

**Conceito e fundamento**

Spring usa proxies em recursos como transações, cache e segurança. O proxy intercepta chamadas ao bean e aplica comportamento adicional. Um cuidado clássico é self-invocation, porque chamadas internas podem não passar pelo proxy.

**Aplicação prática e aprofundamento**

Crie um método transacional chamado externamente e outro via `this`. Identifique passagem pelo proxy e consequências para interceptação.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-aop-jdk-proxy-e-proxy-de-classe"></a>

## Aula 13.10 — AOP, JDK Proxy e Proxy de Classe

**Conceito e fundamento**

AOP separa preocupações transversais como transações e métricas. No modelo usual do Spring, proxies baseados em interfaces ou subclasses interceptam chamadas; métodos e classes finais podem limitar proxies por subclassificação, e chamadas internas não passam por um novo proxy.

**Aplicação prática e aprofundamento**

Compare proxy baseado em interface e proxy de classe. Teste método final no cenário de subclassificação e explique limites do modelo.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-async-e-contexto-de-execucao"></a>

## Aula 13.11 — @Async e Contexto de Execução

**Conceito e fundamento**

`@Async` delega execução a um executor quando a chamada atravessa o mecanismo configurado. A transação e os ThreadLocals do chamador não são propagados automaticamente para a outra thread; configuro erros, capacidade e contexto explicitamente.

**Aplicação prática e aprofundamento**

Execute método @Async em bean separado com executor limitado. Teste propagação de erro e ausência automática de contexto transacional e ThreadLocal.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-dependencia-circular"></a>

## Aula 13.12 — Dependência Circular

**Conceito e fundamento**

Uma dependência circular aparece quando componentes precisam uns dos outros para serem construídos ou usados. Em geral, reviso responsabilidades e extraio a colaboração adequada; usar inicialização tardia pode adiar o problema sem corrigir o acoplamento.

**Aplicação prática e aprofundamento**

Modele A que depende de B e B que depende de A. Refatore extraindo responsabilidade comum ou porta; evite apenas mascarar com @Lazy.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-atencao"></a>

## Aula 13.13 — Configuração e Eventos Locais

**Conceito e fundamento**

Spring permite externalizar configuração, ativar configurações por profiles e publicar eventos locais. Eu diferencio eventos dentro do processo de mensageria distribuída.

**Aplicação prática e aprofundamento**

Publique evento local e observe listener; compare síncrono padrão e configuração assíncrona. Discuta por que não há durabilidade distribuída implícita.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-core-resposta-completa-de-entrevista"></a>

## Aula 13.14 — Resumo de Entrevista

**Conceito e fundamento**

Spring Core fornece IoC, injeção de dependências e gerenciamento de beans. Prefiro injeção por construtor, entendo escopos e evito estado mutável compartilhado. Como transações e outros recursos podem depender de proxies, considero quais chamadas realmente passam pela interceptação.

**Aplicação prática e aprofundamento**

Explique como o container cria e injeta beans e como proxies afetam transações. Use um caso de self-invocation e escopo incorreto.

[↑ Sumário do tópico](#spring-spring-core-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-sumario"></a>

# 14. Spring Boot

**11 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [14.01 — Visão Geral](#spring-spring-boot-visao-geral)
- [14.02 — @SpringBootApplication](#spring-spring-boot-springbootapplication)
- [14.03 — Starters e Dependency Management](#spring-spring-boot-starters-e-dependency-management)
- [14.04 — Auto-configuration e Back-off](#spring-spring-boot-2-back-off)
- [14.05 — @ConfigurationProperties vs @Value](#spring-spring-boot-3-profiles)
- [14.06 — Profiles e Configuração Externa](#spring-spring-boot-profiles-e-configuracao-externa)
- [14.07 — DevTools](#spring-spring-boot-devtools)
- [14.08 — Servidor Embarcado](#spring-spring-boot-embedded-server)
- [14.09 — Actuator e Segurança dos Endpoints](#spring-spring-boot-3-seguranca-dos-endpoints)
- [14.10 — Startup e Diagnóstico](#spring-spring-boot-startup-e-diagnostico)
- [14.11 — Resumo de Entrevista](#spring-spring-boot-resposta-completa-de-entrevista)

---

<a id="spring-spring-boot-visao-geral"></a>

## Aula 14.01 — Visão Geral

**Conceito e fundamento**

Spring Boot não substitui o Spring Framework. Ele reduz configuração manual através de auto-configuration, starters, servidor embarcado, configuração externa e ferramentas operacionais como Actuator.

**Aplicação prática e aprofundamento**

Compare inicialização manual de Spring MVC com aplicação Boot. Identifique dependências, defaults condicionais, servidor e operação.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-springbootapplication"></a>

## Aula 14.02 — @SpringBootApplication

**Conceito e fundamento**

Combina a configuração do Boot, habilitação de auto-configuração e component scan. O pacote da classe principal influencia a varredura padrão; posicioná-la corretamente evita componentes não encontrados ou configuração inesperada.

**Aplicação prática e aprofundamento**

Inspecione as anotações que compõem @SpringBootApplication e mova um componente para fora do pacote de scan. Explique diagnóstico.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-starters-e-dependency-management"></a>

## Aula 14.03 — Starters e Dependency Management

**Conceito e fundamento**

Starters agrupam dependências para capacidades como web ou persistência; o gerenciamento de versões do Boot mantém um conjunto compatível. Um starter não implementa sozinho a funcionalidade, e sobrescrever versões exige verificar compatibilidade.

**Aplicação prática e aprofundamento**

Adicione starter web ou data e inspecione árvore de dependências. Diferencie agrupamento de bibliotecas, BOM e implementação.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-2-back-off"></a>

## Aula 14.04 — Auto-configuration e Back-off

**Conceito e fundamento**

Auto-configuration é condicional. O Boot observa classpath, propriedades e beans existentes e registra defaults quando fazem sentido. Se eu forneço uma configuração própria, muitas auto-configurações fazem back-off.

**Aplicação prática e aprofundamento**

Declare DataSource próprio em uma aplicação de teste e consulte condition report. Identifique qual configuração recuou e por qual condição.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-3-profiles"></a>

## Aula 14.05 — @ConfigurationProperties vs @Value

**Conceito e fundamento**

Para configuração externa, prefiro `@ConfigurationProperties` quando existe um grupo de propriedades. Isso melhora tipagem, validação e manutenção em comparação com espalhar `@Value`.

**Aplicação prática e aprofundamento**

Modele propriedades de integração com record ou classe e validação. Compare binding tipado de grupo com valores @Value dispersos.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-profiles-e-configuracao-externa"></a>

## Aula 14.06 — Profiles e Configuração Externa

**Conceito e fundamento**

Profiles selecionam configurações para condições específicas, como ambientes. Externalizo valores e entendo a precedência das fontes; segredos não devem entrar no repositório nem ser tratados como simples diferenças de arquivo entre profiles.

**Aplicação prática e aprofundamento**

Configure timeout por variável de ambiente e por arquivo de profile. Confira precedência e mantenha segredos fora do Git.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-devtools"></a>

## Aula 14.07 — DevTools

**Conceito e fundamento**

DevTools auxilia o desenvolvimento com recursos como reinicialização ao detectar mudanças relevantes. É uma ferramenta de produtividade local e não substitui build reproduzível, testes nem uma estratégia de atualização em produção.

**Aplicação prática e aprofundamento**

Teste restart local por DevTools e diferencie reinicialização de class loader de atualização de produção. Garanta exclusão no artefato conforme configuração.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-embedded-server"></a>

## Aula 14.08 — Servidor Embarcado

**Conceito e fundamento**

O servidor embarcado permite empacotar aplicação e servidor juntos, simplificando deploy e operação.

**Aplicação prática e aprofundamento**

Execute JAR com servidor embarcado em porta configurável. Relacione conexões, threads e graceful shutdown ao ambiente de deploy.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-3-seguranca-dos-endpoints"></a>

## Aula 14.09 — Actuator e Segurança dos Endpoints

**Conceito e fundamento**

Actuator fornece endpoints operacionais e integração com métricas. Em produção eu exponho somente o necessário, protejo endpoints sensíveis e uso health/readiness/liveness e métricas para observabilidade.

**Aplicação prática e aprofundamento**

Exponha apenas health e métricas necessários em ambiente de teste. Proteja endpoints de configuração e diferencie liveness de readiness.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-startup-e-diagnostico"></a>

## Aula 14.10 — Startup e Diagnóstico

**Conceito e fundamento**

Para diagnosticar auto-configuration eu verifico condições, classpath, propriedades e beans existentes. O comportamento normalmente deriva de uma condition satisfeita ou não satisfeita.

**Aplicação prática e aprofundamento**

Simule bean ausente ou propriedade inválida e leia failure analyzer e relatório de condições. Investigue causa raiz, não só última linha do log.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-boot-resposta-completa-de-entrevista"></a>

## Aula 14.11 — Resumo de Entrevista

**Conceito e fundamento**

Spring Boot simplifica a configuração com starters, auto-configuração condicional e gerenciamento de dependências. Externalizo propriedades, valido configurações e uso Actuator para operação. Para diagnosticar startup, verifico condições, beans, classpath e segurança dos endpoints expostos.

**Aplicação prática e aprofundamento**

Explique por que Boot cria determinados beans, como substituir defaults e como diagnosticar startup e exposição de Actuator.

[↑ Sumário do tópico](#spring-spring-boot-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-sumario"></a>

# 15. Spring MVC

**10 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [15.01 — Visão Geral](#spring-spring-mvc-visao-geral)
- [15.02 — DispatcherServlet e HttpMessageConverter](#spring-spring-mvc-4-httpmessageconverter)
- [15.03 — Responsabilidades do Controller](#spring-spring-mvc-regra-pratica)
- [15.04 — @Controller vs @RestController](#spring-spring-mvc-controller-vs-restcontroller)
- [15.05 — @PathVariable, @RequestParam e @RequestBody](#spring-spring-mvc-pathvariable-requestparam-e-requestbody)
- [15.06 — Bean Validation](#spring-spring-mvc-validacao)
- [15.07 — @RestControllerAdvice e Tratamento de Erros](#spring-spring-mvc-2-controlleradvice)
- [15.08 — Filter vs Interceptor](#spring-spring-mvc-interceptor)
- [15.09 — Spring MVC vs WebFlux](#spring-spring-mvc-regra-pratica-2)
- [15.10 — Resumo de Entrevista](#spring-spring-mvc-resposta-completa-de-entrevista)

---

<a id="spring-spring-mvc-visao-geral"></a>

## Aula 15.01 — Visão Geral

**Conceito e fundamento**

Spring MVC é o framework web baseado em Servlet do Spring. Ele usa o DispatcherServlet como front controller, resolve o handler, executa o controller e converte request e response através de message converters.

**Aplicação prática e aprofundamento**

Trace uma requisição JSON do container Servlet ao controller e à resposta. Identifique filtros, resolução de handler, binding e conversão.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-4-httpmessageconverter"></a>

## Aula 15.02 — DispatcherServlet e HttpMessageConverter

**Conceito e fundamento**

O DispatcherServlet recebe a requisição, usa HandlerMapping para encontrar o controller e HandlerAdapter para executá-lo. Os HttpMessageConverters fazem a conversão entre o corpo HTTP e objetos Java.

**Aplicação prática e aprofundamento**

Depure POST de pedido e acompanhe HandlerMapping, HandlerAdapter e converter JSON. Diferencie serialização de validação.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-regra-pratica"></a>

## Aula 15.03 — Responsabilidades do Controller

**Conceito e fundamento**

Controller deve lidar principalmente com rota, input, validação, status HTTP e output. Regra de negócio relevante fica em serviços ou no domínio.

**Aplicação prática e aprofundamento**

Refatore controller que contém cálculo de desconto e acesso direto ao banco. Delegue caso de uso e preserve contrato HTTP.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-controller-vs-restcontroller"></a>

## Aula 15.04 — @Controller vs @RestController

**Conceito e fundamento**

`@Controller` pode retornar nomes de views e também corpos com `@ResponseBody`. `@RestController` combina essas duas anotações e normalmente serializa o retorno diretamente no corpo HTTP, sendo comum em APIs.

**Aplicação prática e aprofundamento**

Compare método @Controller retornando nome de view e @RestController retornando DTO. Teste resposta com MockMvc.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-pathvariable-requestparam-e-requestbody"></a>

## Aula 15.05 — @PathVariable, @RequestParam e @RequestBody

**Conceito e fundamento**

`@PathVariable` lê partes da rota; `@RequestParam`, parâmetros da requisição; `@RequestBody`, o corpo convertido por message converters. Escolho cada origem conforme o contrato e valido entradas antes de executar regras de negócio.

**Aplicação prática e aprofundamento**

Modele `/pedidos/{id}?detalhes=true` e corpo de atualização. Identifique origem de cada parâmetro e validação de conteúdo.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-validacao"></a>

## Aula 15.06 — Bean Validation

**Conceito e fundamento**

Uso Bean Validation para regras estruturais do input. Regras de negócio permanecem na camada responsável pelo domínio.

**Aplicação prática e aprofundamento**

Use `@Valid` e constraints como @NotNull em DTO. Diferencie formato inválido de regra de negócio como estoque insuficiente.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-2-controlleradvice"></a>

## Aula 15.07 — @RestControllerAdvice e Tratamento de Erros

**Conceito e fundamento**

Centralizo tratamento HTTP de exceptions com `@RestControllerAdvice`, transformando exceptions de aplicação em respostas consistentes sem vazar detalhes internos.

**Aplicação prática e aprofundamento**

Implemente advice para exceção de pedido não encontrado e conflito. Padronize resposta sem expor causa interna ao cliente.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-interceptor"></a>

## Aula 15.08 — Filter vs Interceptor

**Conceito e fundamento**

Filter atua no nível Servlet e é adequado para preocupações HTTP gerais. Interceptor atua dentro do Spring MVC e consegue trabalhar com o handler selecionado.

**Aplicação prática e aprofundamento**

Implemente filter de correlation ID e interceptor para observar handler. Compare posição na cadeia e evite substituir Spring Security por interceptor.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-regra-pratica-2"></a>

## Aula 15.09 — Spring MVC vs WebFlux

**Conceito e fundamento**

Escolho MVC ou WebFlux com base no stack inteiro. Se minhas dependências são bloqueantes, MVC costuma ser mais simples e coerente. WebFlux faz mais sentido quando o fluxo é realmente não bloqueante de ponta a ponta.

**Aplicação prática e aprofundamento**

Compare MVC com JDBC e WebFlux com driver não bloqueante. Identifique event loop, backpressure e impacto de uma operação bloqueante.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-mvc-resposta-completa-de-entrevista"></a>

## Aula 15.10 — Resumo de Entrevista

**Conceito e fundamento**

Spring MVC processa HTTP com DispatcherServlet, controllers e conversores. Valido entradas, delego regras de negócio e padronizo erros. Distingo filtros de interceptadores e escolho MVC ou WebFlux considerando o comportamento bloqueante ou não bloqueante de toda a integração.

**Aplicação prática e aprofundamento**

Descreva fluxo de requisição MVC e escolha onde tratar validação, autorização e erros. Defenda MVC ou WebFlux conforme stack.

[↑ Sumário do tópico](#spring-spring-mvc-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-sumario"></a>

# 16. Spring Data

**21 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [16.01 — Visão Geral](#spring-spring-data-visao-geral)
- [16.02 — Spring Data vs JPA vs Hibernate](#spring-spring-data-spring-data-vs-jpa-vs-hibernate)
- [16.03 — Spring Data Commons](#spring-spring-data-spring-data-commons)
- [16.04 — Repositories, Derived Queries e @Query](#spring-spring-data-4-query)
- [16.05 — Persistence Context e Dirty Checking](#spring-spring-data-3-dirty-checking)
- [16.06 — Estados da Entidade](#spring-spring-data-estados-da-entidade)
- [16.07 — persist, merge e save](#spring-spring-data-persist-merge-e-save)
- [16.08 — Flush vs Commit](#spring-spring-data-flush-vs-commit)
- [16.09 — @Transactional e Limites da Transação](#spring-spring-data-4-rollback)
- [16.10 — REQUIRED, REQUIRES_NEW e NESTED](#spring-spring-data-required-requires-new-e-nested)
- [16.11 — Rollback: RuntimeException, Error e Checked Exception](#spring-spring-data-rollback-runtimeexception-error-e-checked-exception)
- [16.12 — Self-invocation e @Transactional](#spring-spring-data-self-invocation-e-transactional)
- [16.13 — readOnly e Transações Assíncronas](#spring-spring-data-readonly-e-transacoes-assincronas)
- [16.14 — N+1 e Estratégias de Fetching](#spring-spring-data-cuidado)
- [16.15 — LAZY, EAGER e LazyInitializationException](#spring-spring-data-lazy-eager-e-lazyinitializationexception)
- [16.16 — Cascade vs orphanRemoval](#spring-spring-data-cascade-vs-orphanremoval)
- [16.17 — Open Session in View](#spring-spring-data-open-session-in-view)
- [16.18 — Page vs Slice](#spring-spring-data-slice)
- [16.19 — Optimistic vs Pessimistic Locking](#spring-spring-data-2-pessimistic-lock)
- [16.20 — Projections, Specifications e Auditing](#spring-spring-data-auditing)
- [16.21 — Resumo de Entrevista](#spring-spring-data-resposta-completa-de-entrevista)

---

<a id="spring-spring-data-visao-geral"></a>

## Aula 16.01 — Visão Geral

**Conceito e fundamento**

Spring Data reúne abstrações de acesso a dados para diferentes tecnologias. Spring Data JPA adiciona repositories sobre JPA; JPA é uma especificação de persistência e Hibernate é uma implementação comum. O módulo escolhido determina as garantias disponíveis.

**Aplicação prática e aprofundamento**

Implemente consulta de pedido por repository e acompanhe chamada até SQL. Separe abstração Spring Data, especificação JPA e provider.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-spring-data-vs-jpa-vs-hibernate"></a>

## Aula 16.02 — Spring Data vs JPA vs Hibernate

**Conceito e fundamento**

JPA define o contrato de ORM, Hibernate implementa esse contrato e Spring Data JPA adiciona repositories e integração com Spring.

**Aplicação prática e aprofundamento**

Identifique `EntityManager`, Hibernate Session e JpaRepository em uma aplicação. Explique o impacto de substituir provider ou módulo de persistência.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-spring-data-commons"></a>

## Aula 16.03 — Spring Data Commons

**Conceito e fundamento**

Spring Data Commons fornece abstrações compartilhadas pelos módulos, como metadados de repositories, paginação, ordenação e componentes de auditoria. É a base comum; as operações específicas e suas garantias dependem do módulo usado.

**Aplicação prática e aprofundamento**

Use `Pageable`, `Sort` e repository comum; compare contratos disponíveis em JPA e outro módulo sem assumir transações idênticas.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-4-query"></a>

## Aula 16.04 — Repositories, Derived Queries e @Query

**Conceito e fundamento**

Repositories reduzem boilerplate. Derived queries funcionam bem para casos simples; para consultas mais complexas uso `@Query`, Specifications ou queries dedicadas.

**Aplicação prática e aprofundamento**

Crie `findByStatusAndClienteId` e query JPQL parametrizada. Compare clareza, plano SQL e projection de resultado.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-3-dirty-checking"></a>

## Aula 16.05 — Persistence Context e Dirty Checking

**Conceito e fundamento**

O persistence context gerencia entidades. Quando uma entidade está managed, o provider pode detectar alterações por dirty checking e sincronizá-las no flush ou commit.

**Aplicação prática e aprofundamento**

Carregue entidade em transação, altere campo e faça flush sem chamar save. Observe SQL e custo de rastrear entidades gerenciadas.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-estados-da-entidade"></a>

## Aula 16.06 — Estados da Entidade

**Conceito e fundamento**

Uma entidade pode estar transient, managed, detached ou removed. Dirty checking acompanha entidades gerenciadas; alterar uma entidade detached não garante atualização automática. Conhecer o estado evita usar `save` ou `merge` como soluções genéricas para qualquer situação.

**Aplicação prática e aprofundamento**

Percorra new, persist, detach, merge e remove em teste transacional. Observe quais instâncias são gerenciadas a cada passo.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-persist-merge-e-save"></a>

## Aula 16.07 — persist, merge e save

**Conceito e fundamento**

`persist` torna uma entidade nova gerenciada; `merge` copia estado para uma instância gerenciada e retorna essa instância. No Spring Data JPA, `save` decide conforme a identificação de entidade nova; o objeto recebido por `merge` não se torna automaticamente gerenciado.

**Aplicação prática e aprofundamento**

Chame merge em entidade detached e modifique a instância retornada. Compare com objeto original e lógica de isNew no repository.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-flush-vs-commit"></a>

## Aula 16.08 — Flush vs Commit

**Conceito e fundamento**

Flush sincroniza alterações do contexto de persistência com o banco, podendo executar SQL antes do commit. Commit conclui a transação; um flush bem-sucedido não significa que os dados estejam confirmados nem que um rollback posterior seja impossível.

**Aplicação prática e aprofundamento**

Execute flush, provoque erro e faça rollback. Verifique que SQL emitido não significa commit e que constraints podem falhar no flush.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-4-rollback"></a>

## Aula 16.09 — @Transactional e Limites da Transação

**Conceito e fundamento**

`@Transactional` define o boundary transacional e normalmente funciona via proxy. Também considero propagation, isolation e rollback. Evito `REQUIRES_NEW` sem necessidade porque cria transação independente e pode aumentar uso do pool.

**Aplicação prática e aprofundamento**

Defina transação no serviço que grava pedido e itens. Teste rollback de falha intermediária e evite HTTP lento dentro do boundary.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-required-requires-new-e-nested"></a>

## Aula 16.10 — REQUIRED, REQUIRES_NEW e NESTED

**Conceito e fundamento**

REQUIRED participa da transação existente ou cria uma; REQUIRES_NEW cria outra transação física independente. NESTED pode usar savepoints dentro da mesma transação quando suportado. Suporte depende do transaction manager e do banco; independência também aumenta demanda por conexões.

**Aplicação prática e aprofundamento**

Compare auditoria com REQUIRES_NEW, operação conjunta REQUIRED e savepoint NESTED quando suportado. Avalie conexões e rollback independente.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-rollback-runtimeexception-error-e-checked-exception"></a>

## Aula 16.11 — Rollback: RuntimeException, Error e Checked Exception

**Conceito e fundamento**

Na configuração padrão, Spring faz rollback para `RuntimeException` e `Error`, mas não para checked exceptions. Posso definir `rollbackFor` ou outras regras; capturar e ignorar a falha pode impedir que o interceptor perceba a necessidade de rollback. [Referência](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/rolling-back.html)

**Aplicação prática e aprofundamento**

Teste método que lança RuntimeException e outro que lança checked exception. Configure rollbackFor e verifique estado persistido.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-self-invocation-e-transactional"></a>

## Aula 16.12 — Self-invocation e @Transactional

**Conceito e fundamento**

No modo padrão por proxies, uma chamada interna com `this` não atravessa o interceptor transacional. Assim, anotar o método chamado não cria automaticamente a transação esperada; reorganizo a colaboração entre beans ou uso controle transacional explícito quando apropriado. [Referência](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)

**Aplicação prática e aprofundamento**

Simule self-invocation de método REQUIRES_NEW; refatore para outro bean e teste comportamento real via proxy.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-readonly-e-transacoes-assincronas"></a>

## Aula 16.13 — readOnly e Transações Assíncronas

**Conceito e fundamento**

`readOnly=true` é uma indicação de otimização, não uma proibição universal de escrita. Em transações vinculadas à thread, criar uma tarefa assíncrona não transfere a transação do chamador; defino o limite transacional no fluxo que realmente executa o trabalho.

**Aplicação prática e aprofundamento**

Execute leitura com readOnly e gravação em tarefa @Async separada. Não trate readOnly como controle de autorização nem propague EntityManager entre threads.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-cuidado"></a>

## Aula 16.14 — N+1 e Estratégias de Fetching

**Conceito e fundamento**

N+1 ocorre quando uma query principal dispara várias queries adicionais para relacionamentos. Detecto por logs/APM e resolvo conforme o caso com fetch join, EntityGraph, projection ou query dedicada.

**Aplicação prática e aprofundamento**

Conte consultas para 50 pedidos e itens; compare EntityGraph, fetch join e batch. Observe risco de multiplicação de linhas com coleções.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-lazy-eager-e-lazyinitializationexception"></a>

## Aula 16.15 — LAZY, EAGER e LazyInitializationException

**Conceito e fundamento**

LAZY posterga carregamento quando suportado; EAGER exige que o dado seja disponibilizado, mas não garante uma única query. Acessar uma associação não inicializada fora do contexto pode falhar; escolho o fetch pelo caso de uso, evitando resolver tudo com EAGER.

**Aplicação prática e aprofundamento**

Acesse relacionamento lazy após fechar contexto em teste; compare projection ou fetch explícito. Não corrija indiscriminadamente com EAGER.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-cascade-vs-orphanremoval"></a>

## Aula 16.16 — Cascade vs orphanRemoval

**Conceito e fundamento**

Cascade propaga operações de persistência entre entidades conforme o mapeamento. `orphanRemoval` remove dependentes quando deixam a associação prevista pelo contrato; nenhum dos dois equivale automaticamente a `ON DELETE CASCADE` no banco.

**Aplicação prática e aprofundamento**

Remova um item de agregado com orphanRemoval e compare com CascadeType.REMOVE ao excluir pedido. Evite cascade indevida para entidade compartilhada.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-open-session-in-view"></a>

## Aula 16.17 — Open Session in View

**Conceito e fundamento**

Manter o contexto de persistência durante a resposta permite carregamentos tardios, mas pode esconder N+1 e SQL fora do limite de serviço planejado. Prefiro preparar os dados necessários dentro de uma fronteira clara e medir o efeito dessa configuração.

**Aplicação prática e aprofundamento**

Compare SQL gerado durante serviço e serialização com OSIV habilitado e desabilitado. Prepare DTOs dentro da fronteira de leitura planejada.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-slice"></a>

## Aula 16.18 — Page vs Slice

**Conceito e fundamento**

Uso `Page` quando preciso do total e `Slice` quando basta saber se existe próxima página, evitando count caro em alguns cenários.

**Aplicação prática e aprofundamento**

Compare consulta Page com total e Slice com indicação de próxima página. Inspecione count e escolha conforme requisito de UI.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-2-pessimistic-lock"></a>

## Aula 16.19 — Optimistic vs Pessimistic Locking

**Conceito e fundamento**

Optimistic locking detecta conflito por versão e funciona bem quando conflitos são raros. Pessimistic locking bloqueia no banco e pode ser necessário quando o custo do conflito é alto, mas aumenta contenção.

**Aplicação prática e aprofundamento**

Use `@Version` e teste atualização concorrente com dois contextos. Compare `@Lock(PESSIMISTIC_WRITE)` e tempo de espera.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-auditing"></a>

## Aula 16.20 — Projections, Specifications e Auditing

**Conceito e fundamento**

Projections reduzem dados carregados, Specifications ajudam em filtros dinâmicos e auditing automatiza metadados de criação e alteração.

**Aplicação prática e aprofundamento**

Crie projection de resumo, Specification para filtros opcionais e metadados de auditoria. Avalie SQL, índices e configuração de auditor.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-data-resposta-completa-de-entrevista"></a>

## Aula 16.21 — Resumo de Entrevista

**Conceito e fundamento**

Spring Data JPA reduz código de acesso a dados sobre JPA e seu provider. Entendo entidades, contexto de persistência, fetching e transações, incluindo proxies e rollback. Investigo N+1, índices, pool e locks porque o ORM não elimina o custo do banco.

**Aplicação prática e aprofundamento**

Explique transação, dirty checking, flush, N+1 e versionamento de entidade em um cenário de pedido. Mostre o que o ORM não garante sozinho.

[↑ Sumário do tópico](#spring-spring-data-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-sumario"></a>

# 17. Spring Security

**12 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [17.01 — Visão Geral](#spring-spring-security-visao-geral)
- [17.02 — Authentication vs Authorization](#spring-spring-security-authentication-vs-authorization)
- [17.03 — SecurityFilterChain](#spring-spring-security-security-filter-chain)
- [17.04 — AuthenticationManager, Provider e UserDetailsService](#spring-spring-security-4-userdetailsservice)
- [17.05 — PasswordEncoder e Hash de Senhas](#spring-spring-security-passwords)
- [17.06 — CSRF vs CORS](#spring-spring-security-2-cors)
- [17.07 — JWT e OAuth2 Resource Server](#spring-spring-security-jwt-e-oauth2-resource-server)
- [17.08 — OAuth2 vs OpenID Connect](#spring-spring-security-oauth2-vs-openid-connect)
- [17.09 — JWT: Validação e Limites](#spring-spring-security-jwt-validacao-e-limites)
- [17.10 — Segurança de Método e de Recurso](#spring-spring-security-seguranca-de-metodo-e-de-recurso)
- [17.11 — Sessão vs Stateless com Bearer Token](#spring-spring-security-sessao-vs-stateless-com-bearer-token)
- [17.12 — Resumo de Entrevista](#spring-spring-security-resposta-completa-de-entrevista)

---

<a id="spring-spring-security-visao-geral"></a>

## Aula 17.01 — Visão Geral

**Conceito e fundamento**

Spring Security atua principalmente através de uma cadeia de filtros antes de a requisição chegar ao controller. Ele estabelece a identidade autenticada no SecurityContext e depois aplica regras de autorização.

**Aplicação prática e aprofundamento**

Trace requisição autenticada da cadeia de filtros ao controller. Identifique SecurityContext, autenticação, autorização e tratamento de falhas.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-authentication-vs-authorization"></a>

## Aula 17.02 — Authentication vs Authorization

**Conceito e fundamento**

Authentication valida identidade. Authorization decide se essa identidade pode acessar determinado recurso ou executar determinada operação.

**Aplicação prática e aprofundamento**

Teste usuário sem credencial, autenticado sem permissão e autorizado. Diferencie 401 e 403 e acesso por recurso.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-security-filter-chain"></a>

## Aula 17.03 — SecurityFilterChain

**Conceito e fundamento**

Spring Security é filter-based no stack Servlet. A `SecurityFilterChain` define mecanismos e regras aplicados antes de a requisição alcançar o MVC.

**Aplicação prática e aprofundamento**

Configure SecurityFilterChain com endpoint público e outro protegido. Teste ordem de matchers e múltiplas cadeias quando necessário.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-4-userdetailsservice"></a>

## Aula 17.04 — AuthenticationManager, Provider e UserDetailsService

**Conceito e fundamento**

O AuthenticationManager coordena o processo e delega a AuthenticationProviders. Em autenticação tradicional, o provider pode usar UserDetailsService para carregar o usuário e PasswordEncoder para validar a senha.

**Aplicação prática e aprofundamento**

Desenhe fluxo de autenticação por senha: manager, provider, UserDetailsService e encoder. Compare com provider de bearer token.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-passwords"></a>

## Aula 17.05 — PasswordEncoder e Hash de Senhas

**Conceito e fundamento**

Senhas devem ser armazenadas com password hashing apropriado, nunca reversível ou em texto puro. Spring abstrai isso com PasswordEncoder.

**Aplicação prática e aprofundamento**

Use PasswordEncoder adaptativo e `matches` em vez de comparar hashes diretamente. Discuta salt, custo e atualização de algoritmo.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-2-cors"></a>

## Aula 17.06 — CSRF vs CORS

**Conceito e fundamento**

CSRF protege contra requisições forjadas quando credenciais são enviadas automaticamente pelo browser. CORS é uma política de browser para acesso entre origens e não substitui autenticação ou autorização.

**Aplicação prática e aprofundamento**

Compare navegador com cookie automático e cliente que envia Authorization explicitamente. Defina CSRF e CORS separadamente e valide preflight.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-jwt-e-oauth2-resource-server"></a>

## Aula 17.07 — JWT e OAuth2 Resource Server

**Conceito e fundamento**

JWT é um formato de token, enquanto OAuth2 define fluxos de autorização. Em um Resource Server, Spring Security valida o bearer token, cria a Authentication e usa claims ou scopes para autorização.

**Aplicação prática e aprofundamento**

Configure Resource Server com emissor confiável e mapeie scopes para autoridades. Teste token inválido e scope insuficiente.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-oauth2-vs-openid-connect"></a>

## Aula 17.08 — OAuth2 vs OpenID Connect

**Conceito e fundamento**

OAuth2 trata autorização delegada; OpenID Connect acrescenta uma camada de identidade sobre OAuth2. Access token é destinado ao recurso protegido; ID token descreve autenticação para o cliente e não deve ser usado indistintamente como token da API.

**Aplicação prática e aprofundamento**

Distinga Authorization Server, cliente, Resource Server e usuário. Compare access token, ID token e refresh token e seus destinatários.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-jwt-validacao-e-limites"></a>

## Aula 17.09 — JWT: Validação e Limites

**Conceito e fundamento**

Decodificar um JWT não valida sua autenticidade. Verifico assinatura, algoritmo permitido, emissor, audiência e validade; um JWT assinado não é necessariamente criptografado, e revogação exige estratégia além de apenas conferir a assinatura.

**Aplicação prática e aprofundamento**

Teste JWT expirado, assinatura incorreta e audiência incompatível. Explique rotação de chaves, revogação e ausência de confidencialidade em token apenas assinado.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-seguranca-de-metodo-e-de-recurso"></a>

## Aula 17.10 — Segurança de Método e de Recurso

**Conceito e fundamento**

Regras como `@PreAuthorize` protegem operações quando a segurança de método está habilitada. Também valido propriedade e permissões sobre o recurso solicitado; estar autenticado ou possuir um papel não garante acesso a qualquer registro.

**Aplicação prática e aprofundamento**

Proteja `buscarPedido(id)` verificando proprietário além de papel. Teste tentativa de acessar pedido de outro usuário autenticado.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-sessao-vs-stateless-com-bearer-token"></a>

## Aula 17.11 — Sessão vs Stateless com Bearer Token

**Conceito e fundamento**

Sessões permitem manter e revogar estado no servidor; bearer tokens podem reduzir consultas ao servidor de sessão, com outras exigências de validade e revogação. O armazenamento e o envio das credenciais determinam riscos como CSRF; usar JWT não elimina esse risco por definição.

**Aplicação prática e aprofundamento**

Compare sessão revogável e bearer token curto com refresh. Avalie armazenamento, CSRF, roubo de token e escalabilidade.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-security-resposta-completa-de-entrevista"></a>

## Aula 17.12 — Resumo de Entrevista

**Conceito e fundamento**

Spring Security aplica autenticação e autorização por mecanismos adequados ao stack. Diferencio OAuth2, OIDC e JWT, valido tokens e protejo credenciais. Considero autorização por recurso, CSRF, CORS e menor privilégio, sem presumir que a proteção do gateway cobre todas as operações.

**Aplicação prática e aprofundamento**

Desenhe segurança para API Java com autenticação federada e acesso por recurso. Explique filtros, JWT, autorização e defesa em profundidade.

[↑ Sumário do tópico](#spring-spring-security-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-sumario"></a>

# 18. Testes Automatizados em Java e Spring

**21 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [18.01 — Visão Geral](#testes-java-spring-visao-geral)
- [18.02 — Teste Unitário](#testes-java-spring-teste-unitario)
- [18.03 — JUnit e Assertions](#testes-java-spring-junit-e-assertions)
- [18.04 — Arrange, Act, Assert](#testes-java-spring-arrange-act-assert)
- [18.05 — Mock, Stub, Fake e Spy](#testes-java-spring-mock-stub-fake-e-spy)
- [18.06 — Mockito](#testes-java-spring-mockito)
- [18.07 — Testes Parametrizados e Casos de Borda](#testes-java-spring-testes-parametrizados-e-casos-de-borda)
- [18.08 — TDD](#testes-java-spring-tdd)
- [18.09 — Teste de Integração](#testes-java-spring-teste-de-integracao)
- [18.10 — Testcontainers](#testes-java-spring-testcontainers)
- [18.11 — @SpringBootTest](#testes-java-spring-springboottest)
- [18.12 — @WebMvcTest e MockMvc](#testes-java-spring-webmvctest-e-mockmvc)
- [18.13 — @DataJpaTest](#testes-java-spring-datajpatest)
- [18.14 — Testes de Contrato](#testes-java-spring-testes-de-contrato)
- [18.15 — Testes End-to-End](#testes-java-spring-testes-end-to-end)
- [18.16 — Pirâmide de Testes](#testes-java-spring-piramide-de-testes)
- [18.17 — Testes Assíncronos e de Concorrência](#testes-java-spring-testes-assincronos-e-de-concorrencia)
- [18.18 — Cobertura e Mutation Testing](#testes-java-spring-cobertura-e-mutation-testing)
- [18.19 — Flakiness, Relógio e Estado Compartilhado](#testes-java-spring-flakiness-relogio-e-estado-compartilhado)
- [18.20 — Testes de Carga e Performance](#testes-java-spring-testes-de-carga-e-performance)
- [18.21 — Resumo de Entrevista](#testes-java-spring-resumo-de-entrevista)

---

<a id="testes-java-spring-visao-geral"></a>

## Aula 18.01 — Visão Geral

**Conceito e fundamento**

Testes automatizados verificam comportamento e reduzem o risco de regressões. Escolho o menor escopo que consegue revelar a falha relevante, combinando testes unitários, integração, contrato e jornadas completas.

**Aplicação prática e aprofundamento**

Mapeie riscos de checkout e escolha testes unitários, integração, contrato e E2E. Defina qual falha cada camada pode detectar.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-teste-unitario"></a>

## Aula 18.02 — Teste Unitário

**Conceito e fundamento**

Valida uma unidade de comportamento com execução rápida e dependências controladas. Para regras puras, instancio os objetos diretamente; subir todo o Spring para testar uma função simples aumenta o custo sem melhorar a evidência.

**Aplicação prática e aprofundamento**

Teste cálculo de desconto instanciando serviço sem contexto Spring. Verifique resultado, limites e erros de contrato.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-junit-e-assertions"></a>

## Aula 18.03 — JUnit e Assertions

**Conceito e fundamento**

JUnit organiza execução, ciclo de vida e parâmetros dos testes. As assertions devem verificar o resultado observável e casos relevantes, não reproduzir a implementação nem apenas confirmar que o método não lançou erro.

**Aplicação prática e aprofundamento**

Escreva testes JUnit com assertEquals, assertThrows e assertAll quando útil. Prefira asserções sobre estado observável.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-arrange-act-assert"></a>

## Aula 18.04 — Arrange, Act, Assert

**Conceito e fundamento**

Arrange prepara o cenário; Act executa o comportamento; Assert verifica o resultado. Essa organização deixa a intenção clara e facilita identificar se a falha está nos dados, na ação ou na expectativa.

**Aplicação prática e aprofundamento**

Organize teste de cancelamento em preparação, ação e verificação. Mantenha apenas uma operação central sob teste quando possível.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-mock-stub-fake-e-spy"></a>

## Aula 18.05 — Mock, Stub, Fake e Spy

**Conceito e fundamento**

Stub fornece respostas controladas; mock verifica interações; fake oferece uma implementação simplificada funcional; spy observa ou substitui parte de um objeto real. Escolho pelo que o teste precisa demonstrar, evitando simular todos os detalhes internos.

**Aplicação prática e aprofundamento**

Use fake de repositório, stub de gateway e mock de notificação. Explique o papel de cada dublê e quando spy aumenta fragilidade.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-mockito"></a>

## Aula 18.06 — Mockito

**Conceito e fundamento**

Mockito cria dublês e configura respostas para dependências. Uso verificações de interação quando o efeito importante é uma chamada externa; excesso de `verify` pode acoplar o teste à organização interna e tornar refatorações frágeis.

**Aplicação prática e aprofundamento**

Configure `when(...).thenReturn(...)` e verifique envio de notificação uma vez. Evite validar chamadas privadas ou getters sem relevância.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-testes-parametrizados-e-casos-de-borda"></a>

## Aula 18.07 — Testes Parametrizados e Casos de Borda

**Conceito e fundamento**

Testes parametrizados exercitam a mesma regra com diferentes entradas. Incluo limites, ausência, duplicidade e entradas inválidas quando fazem parte do contrato, em vez de testar apenas o caminho feliz.

**Aplicação prática e aprofundamento**

Parametrize descontos em zero, limite, acima do limite e valor inválido. Derive casos da especificação e não da implementação.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-tdd"></a>

## Aula 18.08 — TDD

**Conceito e fundamento**

TDD alterna um teste que falha, a implementação mínima para fazê-lo passar e refatoração com os testes verdes. Ajuda a explicitar comportamento e feedback rápido, mas não substitui análise de requisitos nem testes de integração.

**Aplicação prática e aprofundamento**

Implemente regra de frete em ciclos red-green-refactor. Registre primeira falha, solução mínima e melhoria de design.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-teste-de-integracao"></a>

## Aula 18.09 — Teste de Integração

**Conceito e fundamento**

Verifica a interação entre componentes reais, como aplicação e banco. É importante para transações, mapeamentos, SQL e serialização, que podem funcionar com mocks e falhar no ambiente real.

**Aplicação prática e aprofundamento**

Teste persistência de pedido e itens em banco real com commit e rollback. Inclua constraints que um mock não consegue revelar.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-testcontainers"></a>

## Aula 18.10 — Testcontainers

**Conceito e fundamento**

Testcontainers executa dependências reais em containers durante testes. Aproxima banco e broker do ambiente de produção; escolho versões adequadas, isolo dados e considero o tempo de inicialização e a disponibilidade do runtime de containers.

**Aplicação prática e aprofundamento**

Suba PostgreSQL de teste com Testcontainers e execute migrações reais. Fixe imagem compatível e isole dados entre casos.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-springboottest"></a>

## Aula 18.11 — @SpringBootTest

**Conceito e fundamento**

Carrega o contexto da aplicação para testar integração entre componentes Spring. É útil para fluxos que precisam desse contexto, mas seu custo pede uso seletivo; o ambiente web configurado determina como HTTP será exercitado.

**Aplicação prática e aprofundamento**

Use @SpringBootTest para validar integração de configuração e beans. Escolha ambiente web mock ou porta real de acordo com a hipótese.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-webmvctest-e-mockmvc"></a>

## Aula 18.12 — @WebMvcTest e MockMvc

**Conceito e fundamento**

`@WebMvcTest` carrega uma fatia voltada à camada MVC. MockMvc testa o processamento HTTP do Spring sem iniciar um servidor de rede real; valido rotas, serialização, erros e segurança aplicável, controlando as dependências do controller.

**Aplicação prática e aprofundamento**

Teste controller com @WebMvcTest e MockMvc, simulando serviço. Verifique binding, status, JSON e validação de entrada.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-datajpatest"></a>

## Aula 18.13 — @DataJpaTest

**Conceito e fundamento**

Carrega uma fatia de persistência JPA para testar entidades, repositories e queries. Um banco em memória pode esconder diferenças de dialeto, locks e constraints; para esses casos, uso o mesmo tipo de banco da produção.

**Aplicação prática e aprofundamento**

Use @DataJpaTest com banco real configurado quando necessário. Teste query, relacionamento, flush e constraint, não apenas save retornando valor.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-testes-de-contrato"></a>

## Aula 18.14 — Testes de Contrato

**Conceito e fundamento**

Verificam expectativas entre consumidor e provedor, como campos, status e schemas. Ajudam a detectar incompatibilidade sem subir todo o sistema, mas não garantem disponibilidade nem o funcionamento completo de uma jornada.

**Aplicação prática e aprofundamento**

Valide que consumidor antigo entende resposta nova e que provedor cumpre contrato. Teste campos opcionais e mudanças incompatíveis.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-testes-end-to-end"></a>

## Aula 18.15 — Testes End-to-End

**Conceito e fundamento**

Exercitam uma jornada completa através das fronteiras relevantes. Priorizo fluxos críticos, pois são mais lentos e sensíveis a ambiente; não substituo toda a validação de regras por uma grande suíte E2E.

**Aplicação prática e aprofundamento**

Execute uma jornada criar pedido → pagar → consultar status em ambiente isolado. Defina dados, limites de tempo e limpeza.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-piramide-de-testes"></a>

## Aula 18.16 — Pirâmide de Testes

**Conceito e fundamento**

Distribui a validação entre muitos testes rápidos e menos testes amplos e caros. A proporção depende dos riscos do sistema; o objetivo é feedback confiável com custo sustentável, não cumprir uma porcentagem fixa.

**Aplicação prática e aprofundamento**

Distribua casos por custo e risco; evite dezenas de E2E para a mesma regra unitária. Meça tempo e estabilidade do conjunto.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-testes-assincronos-e-de-concorrencia"></a>

## Aula 18.17 — Testes Assíncronos e de Concorrência

**Conceito e fundamento**

Uso coordenação e condições observáveis com prazo limite, evitando depender de pausas arbitrárias. Para consumidores, testo reentrega, duplicidade e falha entre persistência e confirmação, pois esses cenários revelam problemas de consistência.

**Aplicação prática e aprofundamento**

Teste processamento assíncrono com latch ou espera por condição com timeout. Evite Thread.sleep como única sincronização.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-cobertura-e-mutation-testing"></a>

## Aula 18.18 — Cobertura e Mutation Testing

**Conceito e fundamento**

Cobertura mostra o código executado, sem garantir assertions úteis. Mutation testing altera pequenas partes do código para verificar se os testes detectam a mudança; melhora a avaliação da suíte, mas aumenta custo de execução.

**Aplicação prática e aprofundamento**

Compare cobertura de linhas com teste que falha quando uma condição é invertida. Use mutation testing seletivamente para avaliar asserções.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-flakiness-relogio-e-estado-compartilhado"></a>

## Aula 18.19 — Flakiness, Relógio e Estado Compartilhado

**Conceito e fundamento**

Testes instáveis podem depender de horário, rede, concorrência ou dados de outro teste. Uso `Clock` controlado, isolamento de estado e expectativas com limites claros para remover a causa, em vez de repetir o teste até passar.

**Aplicação prática e aprofundamento**

Substitua relógio real por Clock.fixed e elimine estado estático compartilhado. Repita testes em ordens diferentes para detectar flakiness.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-testes-de-carga-e-performance"></a>

## Aula 18.20 — Testes de Carga e Performance

**Conceito e fundamento**

Testes de carga medem comportamento sob volume definido; stress busca limites e soak observa execução prolongada. Avalio latência de cauda, erros, throughput e saturação com dados representativos, sem confundir número de usuários com requisições por segundo.

**Aplicação prática e aprofundamento**

Defina cenário de carga com taxa, duração e SLO. Meça P95/P99, erro, throughput, CPU e saturação; diferencie teste de stress e carga esperada.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="testes-java-spring-resumo-de-entrevista"></a>

## Aula 18.21 — Resumo de Entrevista

**Conceito e fundamento**

Testo regras com unidades pequenas, integrações com componentes reais e contratos entre serviços. Reservo E2E para jornadas críticas e uso cobertura como indicador, mantendo foco em falhas que os testes realmente conseguem detectar.

**Aplicação prática e aprofundamento**

Apresente estratégia de testes para pagamento idempotente com banco e Kafka. Justifique testes rápidos, integração real, contrato e poucos E2E.

[↑ Sumário do tópico](#testes-java-spring-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-de-software-sumario"></a>

# 19. Arquitetura de Software

**70 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [19.01 — Visão Geral — Arquitetura de Software](#arquitetura-visao-geral-arquitetura-de-software)
- [19.02 — Requisitos Funcionais e Não Funcionais](#arquitetura-arquitetura-de-software-requisitos-funcionais-e-nao-funcionais)
- [19.03 — Trade-off Arquitetural](#arquitetura-trade-off-arquitetural)
- [19.04 — ADR e C4 Model](#arquitetura-arquitetura-de-software-adr-e-c4-model)
- [19.05 — DDD e Arquitetura](#arquitetura-ddd-e-arquitetura)
- [19.06 — Linguagem Ubíqua e Context Map](#arquitetura-arquitetura-de-software-linguagem-ubiqua-e-context-map)
- [19.07 — Bounded Context](#arquitetura-bounded-context)
- [19.08 — Entidade vs Value Object](#arquitetura-entidade-vs-value-object)
- [19.09 — Agregado e Aggregate Root](#arquitetura-agregado-e-aggregate-root)
- [19.10 — Application Service vs Domain Service](#arquitetura-arquitetura-de-software-application-service-vs-domain-service)
- [19.11 — Arquitetura em Camadas](#arquitetura-arquitetura-em-camadas)
- [19.12 — Arquitetura Hexagonal](#arquitetura-arquitetura-hexagonal)
- [19.13 — Clean Architecture](#arquitetura-clean-architecture)
- [19.14 — Arquitetura Hexagonal vs Clean Architecture](#arquitetura-arquitetura-hexagonal-vs-clean-architecture)
- [19.15 — Monólito](#arquitetura-monolito)
- [19.16 — Monólito Modular](#arquitetura-monolito-modular)
- [19.17 — Microsserviços](#arquitetura-microservicos)
- [19.18 — Monólito vs Microsserviços](#arquitetura-monolito-vs-microservicos)
- [19.19 — Quando extrair um Microsserviço](#arquitetura-quando-extrair-um-microservico)
- [19.20 — Síncrono vs Assíncrono](#arquitetura-sincrono-vs-assincrono)
- [19.21 — API REST vs Mensageria](#arquitetura-api-rest-vs-mensageria)
- [19.22 — Arquitetura Orientada a Mensagens](#arquitetura-arquitetura-orientada-a-mensagens)
- [19.23 — Arquitetura Orientada a Eventos](#arquitetura-arquitetura-orientada-a-eventos)
- [19.24 — Evento vs Comando](#arquitetura-evento-vs-comando)
- [19.25 — At-most-once, At-least-once e Exactly-once](#arquitetura-at-most-once-at-least-once-e-exactly-once)
- [19.26 — Consistência Forte vs Eventual](#arquitetura-consistencia-forte-vs-eventual)
- [19.27 — CAP Theorem](#arquitetura-cap-theorem)
- [19.28 — PACELC](#arquitetura-arquitetura-de-software-pacelc)
- [19.29 — Banco por Serviço](#arquitetura-banco-por-servico)
- [19.30 — Shared Database — Trade-off](#arquitetura-shared-database-trade-off)
- [19.31 — Replicação e Read Replica](#arquitetura-replicacao-e-read-replica)
- [19.32 — Particionamento vs Sharding](#arquitetura-arquitetura-de-software-particionamento-vs-sharding)
- [19.33 — Sharding](#arquitetura-sharding)
- [19.34 — CQRS](#arquitetura-cqrs)
- [19.35 — CQRS vs Read Replica](#arquitetura-cqrs-vs-read-replica)
- [19.36 — Event Sourcing](#arquitetura-event-sourcing)
- [19.37 — Saga](#arquitetura-saga)
- [19.38 — Saga — Orquestração vs Coreografia](#arquitetura-saga-orquestracao-vs-coreografia)
- [19.39 — Outbox Pattern](#arquitetura-outbox-pattern)
- [19.40 — Idempotência](#arquitetura-idempotencia)
- [19.41 — API Gateway](#arquitetura-api-gateway)
- [19.42 — BFF — Backend for Frontend](#arquitetura-bff-backend-for-frontend)
- [19.43 — Service Discovery](#arquitetura-service-discovery)
- [19.44 — Load Balancing](#arquitetura-load-balancing)
- [19.45 — Stateless vs Stateful](#arquitetura-stateless-vs-stateful)
- [19.46 — Escalabilidade Vertical vs Horizontal](#arquitetura-escalabilidade-vertical-vs-horizontal)
- [19.47 — Alta Disponibilidade](#arquitetura-alta-disponibilidade)
- [19.48 — Tolerância a Falhas](#arquitetura-tolerancia-a-falhas)
- [19.49 — Retry, Timeout e Circuit Breaker na Arquitetura](#arquitetura-retry-timeout-e-circuit-breaker-na-arquitetura)
- [19.50 — Bulkhead](#arquitetura-bulkhead)
- [19.51 — Degradação Graciosa](#arquitetura-degradacao-graciosa)
- [19.52 — Rate Limiting](#arquitetura-rate-limiting)
- [19.53 — Backpressure](#arquitetura-backpressure)
- [19.54 — Cache](#arquitetura-cache)
- [19.55 — Cache-Aside](#arquitetura-cache-aside)
- [19.56 — Cache Stampede](#arquitetura-cache-stampede)
- [19.57 — Observabilidade](#arquitetura-observabilidade)
- [19.58 — Logs, Métricas e Traces](#arquitetura-logs-metricas-e-traces)
- [19.59 — SLO, SLI e SLA](#arquitetura-slo-sli-e-sla)
- [19.60 — P95, P99 e Média](#arquitetura-p95-p99-e-media)
- [19.61 — Arquitetura e Segurança](#arquitetura-arquitetura-e-seguranca)
- [19.62 — Versionamento de API](#arquitetura-versionamento-de-api)
- [19.63 — Backward Compatibility](#arquitetura-backward-compatibility)
- [19.64 — Strangler Fig Pattern](#arquitetura-strangler-fig-pattern)
- [19.65 — Anti-Corruption Layer](#arquitetura-anti-corruption-layer)
- [19.66 — 12-Factor App](#arquitetura-12-factor-app)
- [19.67 — Arquitetura Cloud-Native](#arquitetura-arquitetura-cloud-native)
- [19.68 — Kubernetes na Arquitetura](#arquitetura-kubernetes-na-arquitetura)
- [19.69 — Arquitetura Evolutiva](#arquitetura-arquitetura-evolutiva)
- [19.70 — Resumo de Entrevista](#arquitetura-resposta-completa-de-entrevista-arquitetura)

---

<a id="arquitetura-visao-geral-arquitetura-de-software"></a>

## Aula 19.01 — Visão Geral — Arquitetura de Software

**Conceito e fundamento**

Arquitetura de software define como responsabilidades, componentes, dados e integrações são organizados para atender requisitos funcionais e não funcionais. Em entrevista, eu procuro deixar claro que arquitetura não é escolher tecnologia, mas tomar decisões estruturais considerando trade-offs como escalabilidade, disponibilidade, consistência, complexidade, custo e capacidade de evolução.

**Aplicação prática e aprofundamento**

Projete uma plataforma de pedidos e identifique componentes, dependências e atributos de qualidade. Explicite decisões, não apenas tecnologias.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-de-software-requisitos-funcionais-e-nao-funcionais"></a>

## Aula 19.02 — Requisitos Funcionais e Não Funcionais

**Conceito e fundamento**

Requisitos funcionais descrevem comportamentos; não funcionais definem propriedades como latência, disponibilidade, segurança e custo. Transformo expressões vagas como “rápido” em metas mensuráveis e condições de carga para comparar alternativas.

**Aplicação prática e aprofundamento**

Separe criar pedido de P99, disponibilidade e segurança. Transforme requisitos vagos em critérios mensuráveis e negociáveis.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-trade-off-arquitetural"></a>

## Aula 19.03 — Trade-off Arquitetural

**Conceito e fundamento**

Toda decisão arquitetural troca uma propriedade por outra. Mais consistência pode reduzir disponibilidade; mais abstração pode reduzir acoplamento, mas aumentar complexidade; mais serviços aumentam autonomia, mas também operação. Em entrevista, eu tento explicitar qual requisito estou priorizando e qual custo estou aceitando.

**Aplicação prática e aprofundamento**

Compare consistência imediata e disponibilidade de leitura numa falha de rede. Registre alternativas, benefícios, custos e restrições.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-de-software-adr-e-c4-model"></a>

## Aula 19.04 — ADR e C4 Model

**Conceito e fundamento**

ADR registra uma decisão, contexto, alternativas e consequências. C4 organiza visões de contexto, containers e componentes, com detalhe de código quando útil; uso documentação suficiente para orientar decisões e evolução, sem diagramar tudo.

**Aplicação prática e aprofundamento**

Desenhe contexto e containers no C4 e registre ADR para escolher monólito modular. Inclua motivação, alternativas e consequências.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-ddd-e-arquitetura"></a>

## Aula 19.05 — DDD e Arquitetura

**Conceito e fundamento**

Domain-Driven Design ajuda quando o problema de negócio é complexo. Eu destaco linguagem ubíqua, bounded contexts, entidades, value objects, agregados e serviços de domínio. DDD não significa obrigatoriamente microsserviços. Pode ser aplicado em monólito modular e, na prática, ajuda mais a organizar o domínio do que a escolher infraestrutura.

**Aplicação prática e aprofundamento**

Identifique domínio central de checkout e domínios de apoio. Relacione DDD estratégico a fronteiras e DDD tático a invariantes.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-de-software-linguagem-ubiqua-e-context-map"></a>

## Aula 19.06 — Linguagem Ubíqua e Context Map

**Conceito e fundamento**

Linguagem ubíqua é o vocabulário compartilhado entre negócio e desenvolvimento dentro de um contexto. Context map mostra relações entre contextos e seus contratos; um bounded context não precisa corresponder exatamente a um microsserviço.

**Aplicação prática e aprofundamento**

Defina significado de cliente em vendas e faturamento; mapeie tradução entre contextos. Evite um modelo universal compartilhado.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-bounded-context"></a>

## Aula 19.07 — Bounded Context

**Conceito e fundamento**

Bounded Context, em DDD, define uma fronteira dentro da qual um modelo de domínio possui significado consistente. Em arquitetura de microsserviços, ele ajuda a encontrar limites mais naturais para serviços. Um mesmo termo pode ter modelos diferentes em contextos distintos. Eu evito compartilhar o mesmo modelo de domínio entre serviços porque isso aumenta acoplamento.

**Aplicação prática e aprofundamento**

Separe contexto de estoque e pagamento por linguagem, responsabilidade e propriedade de dados. Não confunda contexto com serviço obrigatório.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-entidade-vs-value-object"></a>

## Aula 19.08 — Entidade vs Value Object

**Conceito e fundamento**

Entidade possui identidade própria ao longo do tempo. Value Object é definido por seus valores e normalmente é imutável. Por exemplo, um `Pedido` tende a ser entidade; `Dinheiro` pode ser um value object. Value Objects ajudam a encapsular regras e reduzir uso de tipos primitivos sem significado de negócio.

**Aplicação prática e aprofundamento**

Modele Pedido por identidade e Dinheiro por valor imutável. Defina igualdade, escala e operações válidas.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-agregado-e-aggregate-root"></a>

## Aula 19.09 — Agregado e Aggregate Root

**Conceito e fundamento**

Agregado é um conjunto de objetos de domínio tratado como uma unidade de consistência. A Aggregate Root é o ponto de entrada para alterações internas. Regras do agregado devem ser preservadas dentro dessa fronteira. Agregados muito grandes aumentam contenção e custo transacional, então tento mantê-los focados nas invariantes que realmente precisam de consistência forte.

**Aplicação prática e aprofundamento**

Modele Pedido como aggregate root que protege itens e transições. Discuta tamanho do agregado e consistência transacional.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-de-software-application-service-vs-domain-service"></a>

## Aula 19.10 — Application Service vs Domain Service

**Conceito e fundamento**

Application service coordena um caso de uso, permissões e transação. Domain service expressa uma regra de negócio que não cabe naturalmente em uma entidade ou value object; evito colocar toda a modelagem em serviços sem comportamento no domínio.

**Aplicação prática e aprofundamento**

Separe orquestração de checkout de regra de preço que pertence ao domínio. Determine dependências e localização de transação.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-em-camadas"></a>

## Aula 19.11 — Arquitetura em Camadas

**Conceito e fundamento**

Arquitetura em camadas separa responsabilidades em níveis como apresentação, aplicação, domínio e infraestrutura. O principal benefício é organização e separação de responsabilidades. O trade-off é que, quando aplicada rigidamente, pode gerar acoplamento entre camadas e fluxos artificiais. Eu uso quando o domínio e a complexidade justificam essa separação, sem transformar a estrutura em burocracia.

**Aplicação prática e aprofundamento**

Desenhe controller, service e repository. Avalie dependência entre camadas e risco de regras espalhadas em serviços anêmicos.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-hexagonal"></a>

## Aula 19.12 — Arquitetura Hexagonal

**Conceito e fundamento**

Arquitetura Hexagonal organiza o sistema em torno do domínio e usa portas e adaptadores para isolar infraestrutura. As portas representam contratos de entrada e saída; os adaptadores conectam HTTP, banco, mensageria ou APIs externas. O principal ganho é desacoplamento e testabilidade. O custo é mais abstração e mais classes, então aplico principalmente onde a independência de infraestrutura agrega valor.

**Aplicação prática e aprofundamento**

Defina porta de entrada CriarPedido e porta de saída PedidoRepository, implementadas por adaptadores REST/JPA. Teste domínio sem Spring.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-clean-architecture"></a>

## Aula 19.13 — Clean Architecture

**Conceito e fundamento**

Clean Architecture organiza dependências apontando para regras de negócio mais internas. Frameworks, banco e interface ficam nas bordas. O objetivo é manter o domínio independente de detalhes externos. O trade-off é aumento de abstrações e mapeamentos. Eu considero útil em sistemas com regra de negócio relevante e longa vida útil, mas evito aplicar de forma dogmática em CRUDs simples.

**Aplicação prática e aprofundamento**

Organize entidades, casos de uso e adaptadores segundo regra de dependência. Diferencie direção de compilação e fluxo de execução.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-hexagonal-vs-clean-architecture"></a>

## Aula 19.14 — Arquitetura Hexagonal vs Clean Architecture

**Conceito e fundamento**

As duas buscam reduzir dependência de infraestrutura e proteger o domínio. Hexagonal enfatiza portas e adaptadores; Clean Architecture enfatiza círculos ou camadas com dependências apontando para dentro. Na prática, os princípios se sobrepõem bastante. Eu escolho a modelagem que deixa as dependências explícitas sem criar abstrações desnecessárias.

**Aplicação prática e aprofundamento**

Compare círculos da Clean Architecture e portas/adaptadores da Hexagonal num exemplo Java. Identifique semelhanças sem exigir estrutura de pastas fixa.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-monolito"></a>

## Aula 19.15 — Monólito

**Conceito e fundamento**

Monólito é uma aplicação implantada como uma unidade única. Ele não é sinônimo de código ruim. Pode ser simples de desenvolver, testar, implantar e operar, especialmente no início. O problema aparece quando cresce sem modularização, gerando acoplamento e dificuldade de evolução. Eu começo simples e só distribuo quando existe uma razão concreta.

**Aplicação prática e aprofundamento**

Desenhe monólito com deploy único, transações locais e módulos. Avalie simplicidade operacional e acoplamento de releases.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-monolito-modular"></a>

## Aula 19.16 — Monólito Modular

**Conceito e fundamento**

Monólito modular mantém um único deploy, mas separa o sistema em módulos com fronteiras claras e dependências controladas. Ele preserva simplicidade operacional enquanto reduz acoplamento interno. Para muitos sistemas, é um excelente passo antes de microsserviços, porque permite descobrir boundaries sem assumir de imediato o custo de distribuição.

**Aplicação prática e aprofundamento**

Defina módulos de estoque, pedidos e cobrança com APIs internas e dependências permitidas. Teste fronteiras com ArchUnit.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-microservicos"></a>

## Aula 19.17 — Microsserviços

**Conceito e fundamento**

Microsserviços dividem o sistema em serviços implantáveis de forma independente, normalmente alinhados a capacidades de negócio. Os benefícios incluem autonomia de deploy, isolamento de falhas e escalabilidade independente. O custo é alto: rede, observabilidade distribuída, consistência eventual, versionamento, segurança, tracing, DevOps e operação. Eu uso microsserviços quando esses benefícios compensam a complexidade distribuída.

**Aplicação prática e aprofundamento**

Separe serviços por capacidade de negócio e responsabilidade operacional. Avalie autonomia, custos de rede e consistência.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-monolito-vs-microservicos"></a>

## Aula 19.18 — Monólito vs Microsserviços

**Conceito e fundamento**

Eu não trato microsserviços como evolução obrigatória do monólito. Monólito reduz complexidade operacional e favorece consistência local. Microsserviços ganham autonomia, escalabilidade e isolamento, mas introduzem falhas de rede e consistência distribuída. A decisão depende de escala organizacional, domínios independentes, frequência de deploy, requisitos de disponibilidade e capacidade operacional do time.

**Aplicação prática e aprofundamento**

Compare monólito modular e microsserviços para equipe pequena e requisitos de escala desiguais. Registre decisão e gatilhos de revisão.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-quando-extrair-um-microservico"></a>

## Aula 19.19 — Quando extrair um Microsserviço

**Conceito e fundamento**

Eu consideraria extrair um serviço quando existe uma fronteira de domínio clara e uma necessidade concreta, como escala independente, ritmo de deploy diferente, isolamento de falha, requisitos de segurança específicos ou ownership por outro time. Não extraio apenas porque uma classe ficou grande. Primeiro procuro um boundary estável e mensuro o custo operacional da separação.

**Aplicação prática e aprofundamento**

Escolha candidato a extração com alta frequência de mudança e fronteira estável. Planeje migração dos dados e dependências progressivamente.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-sincrono-vs-assincrono"></a>

## Aula 19.20 — Síncrono vs Assíncrono

**Conceito e fundamento**

Comunicação síncrona é mais simples quando o chamador precisa de resposta imediata, mas cria acoplamento temporal e propaga latência e falhas. Comunicação assíncrona reduz esse acoplamento e absorve picos, porém exige lidar com consistência eventual, idempotência e observabilidade. Eu escolho com base na necessidade de resposta e no comportamento esperado em falhas.

**Aplicação prática e aprofundamento**

Compare verificação síncrona de preço com notificação assíncrona de pedido. Avalie acoplamento temporal, latência e tratamento de falhas.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-api-rest-vs-mensageria"></a>

## Aula 19.21 — API REST vs Mensageria

**Conceito e fundamento**

REST é adequado para interação síncrona em que o chamador precisa de resposta imediata. Mensageria é melhor quando quero desacoplar tempo, absorver picos ou propagar eventos. Muitas arquiteturas usam ambos: comando síncrono para uma operação e evento assíncrono para comunicar consequências.

**Aplicação prática e aprofundamento**

Modele consulta imediata via HTTP e processamento posterior via broker. Identifique contratos, entrega, resposta e necessidade de correlação.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-orientada-a-mensagens"></a>

## Aula 19.22 — Arquitetura Orientada a Mensagens

**Conceito e fundamento**

Mensageria desacopla produtores e consumidores no tempo e permite bufferizar carga. O trade-off é lidar com entrega duplicada, ordenação, retries, DLQ e observabilidade. Eu considero idempotência do consumidor e semântica de ack parte do contrato de produção.

**Aplicação prática e aprofundamento**

Desenhe fila de comandos com worker Java, ACK e DLQ. Discuta entrega e independência temporal sem prometer processamento único.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-orientada-a-eventos"></a>

## Aula 19.23 — Arquitetura Orientada a Eventos

**Conceito e fundamento**

Arquitetura orientada a eventos comunica mudanças de estado através de eventos, reduzindo acoplamento temporal entre produtores e consumidores. Ela melhora extensibilidade e integração assíncrona, mas traz consistência eventual, duplicidade, ordenação, observabilidade e tratamento de falhas. Eu considero idempotência e semântica de entrega parte obrigatória do design.

**Aplicação prática e aprofundamento**

Publique PedidoCriado e permita assinantes independentes. Diferencie evento de integração e evento de domínio e evolução de schema.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-evento-vs-comando"></a>

## Aula 19.24 — Evento vs Comando

**Conceito e fundamento**

Comando expressa intenção: `CriarPedido`. Evento expressa um fato que já aconteceu: `PedidoCriado`. Um comando normalmente tem um destinatário esperado e pode falhar; um evento pode ter zero ou vários consumidores. Misturar esses conceitos costuma gerar contratos confusos em arquiteturas orientadas a mensagens.

**Aplicação prática e aprofundamento**

Compare `ReservarEstoque` com `EstoqueReservado`: intenção dirigida versus fato ocorrido. Defina responsabilidade pela decisão.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-at-most-once-at-least-once-e-exactly-once"></a>

## Aula 19.25 — At-most-once, At-least-once e Exactly-once

**Conceito e fundamento**

At-most-once prioriza não duplicar, mas pode perder mensagem. At-least-once reduz risco de perda, mas permite duplicidade e exige idempotência. Exactly-once geralmente depende de escopo e garantias específicas da tecnologia; eu evito tratá-lo como garantia mágica end-to-end sem analisar banco, broker e efeitos externos.

**Aplicação prática e aprofundamento**

Simule falha após efeito e antes do ACK. Explique perda, duplicidade e escopo real de garantias exactly-once.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-consistencia-forte-vs-eventual"></a>

## Aula 19.26 — Consistência Forte vs Eventual

**Conceito e fundamento**

Consistência forte precisa de uma garantia definida, como linearizabilidade: uma leitura iniciada após uma escrita concluída observa essa escrita ou uma posterior. Consistência eventual permite divergência temporária, mas prevê convergência sem novas atualizações. Isso não é sinônimo dos níveis de isolamento de transações.

**Aplicação prática e aprofundamento**

Modele saldo confirmado e projeção de histórico atrasada. Defina tolerância a staleness, reconciliação e feedback ao usuário.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-cap-theorem"></a>

## Aula 19.27 — CAP Theorem

**Conceito e fundamento**

CAP afirma que, durante uma partição de rede, não é possível garantir simultaneamente consistência linearizável e disponibilidade para toda requisição a nós não falhos. A decisão é como cada operação reage à partição; não é simplesmente escolher dois de três atributos em qualquer situação.

**Aplicação prática e aprofundamento**

Analise partição entre réplicas: manter resposta ou consistência linearizável. Explique por que CAP não é escolher dois de três em qualquer condição.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-de-software-pacelc"></a>

## Aula 19.28 — PACELC

**Conceito e fundamento**

PACELC acrescenta que, mesmo sem partição, sistemas replicados podem trocar latência por consistência. Durante partição, aparece a escolha entre disponibilidade e consistência; fora dela, avalio quanto a coordenação custa para a garantia exigida.

**Aplicação prática e aprofundamento**

Avalie replicação síncrona versus assíncrona também sem partição. Relacione latência e consistência em operação normal.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-banco-por-servico"></a>

## Aula 19.29 — Banco por Serviço

**Conceito e fundamento**

Em microsserviços, cada serviço deve idealmente controlar seu próprio modelo e persistência. Compartilhar diretamente o mesmo schema cria acoplamento forte e dificulta deploy independente. Integração entre contextos deve acontecer por APIs ou eventos, embora migração gradual possa exigir compromissos temporários.

**Aplicação prática e aprofundamento**

Defina ownership de tabelas por serviço e consulta entre domínios via API ou eventos. Evite escrita direta em schema alheio.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-shared-database-trade-off"></a>

## Aula 19.30 — Shared Database — Trade-off

**Conceito e fundamento**

Banco compartilhado simplifica joins e transações no início, mas aumenta acoplamento entre serviços e permite que um serviço dependa do schema interno de outro. Se a arquitetura exige autonomia real, eu procuro separar ownership dos dados e evitar acesso cruzado direto.

**Aplicação prática e aprofundamento**

Dois serviços atualizam mesmas tabelas; avalie transações locais versus acoplamento de schema e releases. Planeje ownership gradual.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-replicacao-e-read-replica"></a>

## Aula 19.31 — Replicação e Read Replica

**Conceito e fundamento**

Read replicas podem aumentar capacidade de leitura e isolar carga analítica, mas introduzem possibilidade de replication lag. Uma leitura imediatamente após escrita pode retornar estado antigo. Portanto, eu só uso replica quando o caso de uso tolera essa consistência e faço roteamento de leitura conscientemente.

**Aplicação prática e aprofundamento**

Envie leituras tolerantes a atraso para réplica e escritas ao primário. Trate read-after-write e lag de replicação.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-de-software-particionamento-vs-sharding"></a>

## Aula 19.32 — Particionamento vs Sharding

**Conceito e fundamento**

Particionamento divide logicamente ou fisicamente os dados, inclusive dentro do mesmo banco. Sharding distribui partições entre instâncias ou nós; pode ampliar capacidade, mas adiciona roteamento, rebalanceamento e dificuldade em consultas e transações entre shards.

**Aplicação prática e aprofundamento**

Compare particionar tabela por data com distribuir shards por cliente em nós distintos. Avalie pruning e roteamento.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-sharding"></a>

## Aula 19.33 — Sharding

**Conceito e fundamento**

Sharding divide dados entre múltiplas partições ou bancos usando uma shard key. Ele permite escalar volume e throughput, mas complica joins globais, transações, rebalanceamento e hotspots. A escolha da shard key é crítica. Eu só considero sharding quando uma única instância ou cluster já não atende com alternativas mais simples.

**Aplicação prática e aprofundamento**

Escolha chave de sharding e simule cliente muito ativo. Discuta hot shard, resharding, consulta global e transações entre shards.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-cqrs"></a>

## Aula 19.34 — CQRS

**Conceito e fundamento**

CQRS separa modelos ou caminhos de escrita e leitura. Pode variar desde handlers separados até armazenamentos distintos. O benefício é otimizar cada lado para necessidades diferentes e reduzir acoplamento entre modelos. O trade-off é maior complexidade, duplicação de modelos e possível consistência eventual. Eu não aplico CQRS apenas porque existem comandos e queries.

**Aplicação prática e aprofundamento**

Separe modelo de escrita de pedido e projeção de consulta. Avalie atualização eventual, reconstrução e complexidade desnecessária.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-cqrs-vs-read-replica"></a>

## Aula 19.35 — CQRS vs Read Replica

**Conceito e fundamento**

Read replica é uma estratégia de infraestrutura para escalar leitura sobre um modelo semelhante. CQRS é uma decisão arquitetural que separa modelos ou caminhos de leitura e escrita. Eles podem coexistir, mas resolvem problemas diferentes.

**Aplicação prática e aprofundamento**

Compare réplica de mesmo schema com modelo de leitura independente de CQRS. Identifique objetivo e custo de cada técnica.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-event-sourcing"></a>

## Aula 19.36 — Event Sourcing

**Conceito e fundamento**

Event Sourcing persiste a sequência de eventos como fonte de verdade, em vez de armazenar apenas o estado atual. Isso oferece histórico completo e reconstrução de estado, mas aumenta bastante a complexidade de versionamento de eventos, replay, snapshots, debugging e evolução do modelo. É útil em domínios que realmente precisam desse histórico, não como padrão geral.

**Aplicação prática e aprofundamento**

Reconstrua estado de pedido a partir de eventos e snapshot. Discuta evolução de eventos, replay e efeitos externos não repetíveis.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-saga"></a>

## Aula 19.37 — Saga

**Conceito e fundamento**

Saga coordena uma transação de negócio distribuída através de várias transações locais, usando ações compensatórias quando uma etapa falha. Pode ser por coreografia, via eventos, ou orquestração, com um coordenador explícito. Ela não fornece rollback ACID global; fornece uma estratégia de consistência de negócio entre serviços.

**Aplicação prática e aprofundamento**

Modele pedido, reserva e pagamento como transações locais com compensação. Defina estados intermediários e falhas de compensação.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-saga-orquestracao-vs-coreografia"></a>

## Aula 19.38 — Saga — Orquestração vs Coreografia

**Conceito e fundamento**

Na orquestração, um componente central decide os próximos passos, o que facilita visualizar o fluxo, mas aumenta dependência no orquestrador. Na coreografia, serviços reagem a eventos, reduzindo controle central, porém o fluxo pode ficar mais difícil de rastrear. Eu escolho conforme complexidade do processo e necessidade de governança do fluxo.

**Aplicação prática e aprofundamento**

Compare coordenador central de saga e eventos entre participantes. Analise visibilidade, acoplamento e complexidade do fluxo.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-outbox-pattern"></a>

## Aula 19.39 — Outbox Pattern

**Conceito e fundamento**

Outbox Pattern resolve o problema de atualizar o banco e publicar um evento sem depender de uma transação distribuída. A aplicação grava a mudança de negócio e um registro de outbox na mesma transação local. Depois, outro processo publica o evento. O trade-off é lidar com publicação assíncrona, deduplicação e limpeza da outbox.

**Aplicação prática e aprofundamento**

Grave pedido e outbox na mesma transação; simule publicação duplicada após falha. Defina consumidor idempotente e retenção.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-idempotencia"></a>

## Aula 19.40 — Idempotência

**Conceito e fundamento**

Uma operação idempotente pode ser repetida sem produzir efeitos adicionais indevidos. Em sistemas distribuídos isso é essencial porque retries e redelivery acontecem. Implemento com chave idempotente, unique constraint, registro de mensagens processadas ou lógica de negócio naturalmente idempotente, dependendo do caso.

**Aplicação prática e aprofundamento**

Repita criação de pagamento com mesma chave e valide retorno. Defina fingerprint, janela, concorrência e persistência atômica.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-api-gateway"></a>

## Aula 19.41 — API Gateway

**Conceito e fundamento**

API Gateway centraliza preocupações de borda, como roteamento, autenticação, rate limiting e observabilidade. Ele pode simplificar clientes, mas não deve concentrar regras de negócio nem se tornar um novo monólito. Segurança e autorização internas ainda podem ser necessárias dependendo do trust boundary.

**Aplicação prática e aprofundamento**

Desenhe gateway com roteamento, autenticação e rate limit. Preserve autorização no serviço e evite regras centrais de domínio.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-bff-backend-for-frontend"></a>

## Aula 19.42 — BFF — Backend for Frontend

**Conceito e fundamento**

BFF cria uma camada backend específica para as necessidades de um tipo de cliente, como web ou mobile. Ele reduz lógica de composição no frontend e permite contratos mais adequados, mas adiciona mais um serviço para operar. Eu uso quando os clientes possuem necessidades suficientemente diferentes para justificar essa camada.

**Aplicação prática e aprofundamento**

Modele BFF mobile agregando saldo, cartões e notificações para uma tela. Compare com API Gateway, limite fan-out e isole falhas parciais.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-service-discovery"></a>

## Aula 19.43 — Service Discovery

**Conceito e fundamento**

Service Discovery permite localizar instâncias dinamicamente. Em plataformas como Kubernetes, esse recurso normalmente já existe através de Services e DNS. Eu evito adicionar um registry dedicado quando a plataforma já resolve o problema adequadamente.

**Aplicação prática e aprofundamento**

Compare DNS de Kubernetes com registro dinâmico de instâncias. Discuta health, cache e instâncias removidas.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-load-balancing"></a>

## Aula 19.44 — Load Balancing

**Conceito e fundamento**

Load balancing distribui requisições entre múltiplas instâncias para melhorar capacidade e disponibilidade. Pode ocorrer no cliente, gateway, proxy ou infraestrutura. O algoritmo precisa considerar health e, em alguns casos, afinidade ou pesos. Load balancing não substitui autoscaling nem resiliência.

**Aplicação prática e aprofundamento**

Distribua tráfego entre réplicas com health checks e balanceamento adequado. Avalie conexões persistentes e afinidade.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-stateless-vs-stateful"></a>

## Aula 19.45 — Stateless vs Stateful

**Conceito e fundamento**

Serviço stateless não depende de estado de sessão local entre requisições, facilitando balanceamento e escala horizontal. Stateful pode ser necessário em alguns domínios, mas exige estratégia de replicação, afinidade ou armazenamento externo. Eu evito estado de sessão em memória local quando a aplicação precisa escalar horizontalmente.

**Aplicação prática e aprofundamento**

Compare API sem sessão local com sessão armazenada na réplica. Defina estado persistente e comportamento na troca de instância.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-escalabilidade-vertical-vs-horizontal"></a>

## Aula 19.46 — Escalabilidade Vertical vs Horizontal

**Conceito e fundamento**

Escala vertical aumenta recursos de uma instância; é simples, mas tem limites físicos e pode manter um ponto único de falha. Escala horizontal adiciona instâncias, aumentando capacidade e resiliência, porém exige que estado, sessão, cache e dados sejam projetados para distribuição. Eu prefiro aplicações stateless quando quero escalar horizontalmente com simplicidade.

**Aplicação prática e aprofundamento**

Compare aumentar CPU de um pod e adicionar réplicas. Identifique limite de banco, custo e necessidade de stateless.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-alta-disponibilidade"></a>

## Aula 19.47 — Alta Disponibilidade

**Conceito e fundamento**

Alta disponibilidade busca manter o serviço operacional apesar de falhas. Normalmente envolve redundância, múltiplas instâncias, health checks, failover, replicação e eliminação de single points of failure. HA não é apenas subir duas instâncias; dependências como banco, fila e DNS também precisam ser consideradas.

**Aplicação prática e aprofundamento**

Projete serviço em múltiplas zonas e elimine pontos únicos de falha. Defina objetivo de disponibilidade e dependências críticas.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-tolerancia-a-falhas"></a>

## Aula 19.48 — Tolerância a Falhas

**Conceito e fundamento**

Tolerância a falhas significa continuar oferecendo comportamento aceitável mesmo quando componentes falham. Isso pode envolver redundância, retries controlados, circuit breaker, fallback, filas e degradação graciosa. O objetivo é evitar que uma falha local vire falha sistêmica.

**Aplicação prática e aprofundamento**

Simule perda de instância durante pedido. Defina failover, idempotência, redundância e recuperação sem perda de invariantes.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-retry-timeout-e-circuit-breaker-na-arquitetura"></a>

## Aula 19.49 — Retry, Timeout e Circuit Breaker na Arquitetura

**Conceito e fundamento**

Timeout limita quanto tempo um serviço espera; retry tenta recuperar falhas transitórias; circuit breaker evita insistir em uma dependência degradada. Eles são complementares. Retry deve respeitar idempotência, usar backoff e jitter e caber dentro do budget de latência. Configuração errada pode amplificar uma falha em cascata.

**Aplicação prática e aprofundamento**

Monte deadline de chamada, retry limitado com jitter e breaker. Evite retries em múltiplas camadas e operações não idempotentes.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-bulkhead"></a>

## Aula 19.50 — Bulkhead

**Conceito e fundamento**

Bulkhead isola recursos para impedir que uma dependência degradada consuma toda a capacidade da aplicação. Posso aplicar com pools separados, semáforos ou limites de concorrência. O objetivo é conter falha e preservar capacidade para outras funções do sistema.

**Aplicação prática e aprofundamento**

Isole pools de integração crítica e opcional. Simule falha de uma dependência sem consumir capacidade da outra.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-degradacao-graciosa"></a>

## Aula 19.51 — Degradação Graciosa

**Conceito e fundamento**

Degradação graciosa mantém funcionalidades essenciais quando partes não críticas estão indisponíveis. Por exemplo, permitir checkout mesmo se recomendações estiverem fora. O fallback precisa ser explícito e observável; esconder falhas silenciosamente pode gerar dados incorretos ou mascarar incidentes.

**Aplicação prática e aprofundamento**

Se recomendações falharem, preserve checkout e responda sem recomendações. Não invente sucesso para pagamento incerto.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-rate-limiting"></a>

## Aula 19.52 — Rate Limiting

**Conceito e fundamento**

Rate limiting controla quantas operações são aceitas em determinado período. Ele protege capacidade, reduz abuso e evita sobrecarga de dependências. Pode ser por usuário, API key, IP ou tenant. É importante definir também resposta apropriada, normalmente `429`, e política de retry do cliente.

**Aplicação prática e aprofundamento**

Defina quota por cliente e proteção global com token bucket. Trate 429, Retry-After e distribuição de contadores.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-backpressure"></a>

## Aula 19.53 — Backpressure

**Conceito e fundamento**

Backpressure evita que produtores gerem trabalho mais rápido do que consumidores ou dependências conseguem processar. Pode ser implementado com filas limitadas, controle de concorrência, rate limiting ou mecanismos reativos. Sem backpressure, o sistema tende a acumular memória, threads ou conexões até falhar.

**Aplicação prática e aprofundamento**

Modele fila limitada e capacidade de consumidor. Defina desaceleração, rejeição ou buffering limitado quando produção excede consumo.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-cache"></a>

## Aula 19.54 — Cache

**Conceito e fundamento**

Cache troca consistência e memória por menor latência e menor carga na origem. O principal desafio não é colocar dados no cache, mas invalidá-los corretamente. Eu defino estratégia de TTL, chave, tamanho, eviction e comportamento em miss ou indisponibilidade. Também observo risco de cache stampede.

**Aplicação prática e aprofundamento**

Compare cache de catálogo e saldo crítico. Defina TTL, invalidação, ownership e tolerância a dados antigos.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-cache-aside"></a>

## Aula 19.55 — Cache-Aside

**Conceito e fundamento**

No padrão cache-aside, a aplicação consulta o cache; em miss busca a origem e popula o cache. É simples e comum, mas pode gerar stampede quando muitas requisições perdem a mesma chave. TTL, locking por chave ou refresh antecipado podem ajudar conforme o cenário.

**Aplicação prática e aprofundamento**

Implemente fluxo ler cache → miss → banco → preencher. Discuta janela de inconsistência ao invalidar após escrita.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-cache-stampede"></a>

## Aula 19.56 — Cache Stampede

**Conceito e fundamento**

Cache stampede ocorre quando uma chave expira e muitas requisições consultam a origem simultaneamente. Isso pode derrubar a dependência. Estratégias incluem TTL com jitter, single-flight/locking por chave, refresh antecipado e stale-while-revalidate.

**Aplicação prática e aprofundamento**

Simule expiração simultânea de chave popular. Compare single-flight, TTL com jitter e atualização antecipada.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-observabilidade"></a>

## Aula 19.57 — Observabilidade

**Conceito e fundamento**

Observabilidade permite entender o comportamento interno do sistema a partir de sinais externos. Eu considero três pilares principais: logs, métricas e traces. Em sistemas distribuídos, correlation ID, trace ID, p95/p99, taxa de erro e saturação são fundamentais para localizar gargalos e falhas entre serviços.

**Aplicação prática e aprofundamento**

Investigue checkout lento sem acesso direto à máquina. Defina sinais, correlação, hipóteses e métricas de saturação.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-logs-metricas-e-traces"></a>

## Aula 19.58 — Logs, Métricas e Traces

**Conceito e fundamento**

Logs ajudam a entender eventos específicos; métricas mostram comportamento agregado ao longo do tempo; traces mostram o caminho de uma requisição entre componentes. Eu uso os três de forma complementar. Um trace pode apontar o serviço lento, uma métrica mostrar frequência e um log explicar o erro daquela execução.

**Aplicação prática e aprofundamento**

Correlacione log estruturado com trace ID, métrica agregada e spans. Evite cardinalidade alta em labels e dados sensíveis.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-slo-sli-e-sla"></a>

## Aula 19.59 — SLO, SLI e SLA

**Conceito e fundamento**

SLI é a métrica observada, como disponibilidade ou latência. SLO é o objetivo interno para essa métrica, por exemplo 99,9% de disponibilidade. SLA é o compromisso formal com consequência contratual. Arquitetura deve ser orientada pelos SLOs porque eles ajudam a justificar redundância, capacidade e investimento operacional.

**Aplicação prática e aprofundamento**

Defina SLI de requisições bem-sucedidas, SLO interno e SLA contratual. Calcule error budget para janela definida.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-p95-p99-e-media"></a>

## Aula 19.60 — P95, P99 e Média

**Conceito e fundamento**

P95 indica que aproximadamente 95% das observações ficam naquele valor ou abaixo; P99 cobre 99%. Percentis mostram a cauda que a média pode esconder. Não somo percentis de serviços nem faço média de P99s para obter o percentil global.

**Aplicação prática e aprofundamento**

Compare média e P99 com um pequeno conjunto de latências contendo outliers. Evite calcular P99 global pela média dos percentis de pods.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-e-seguranca"></a>

## Aula 19.61 — Arquitetura e Segurança

**Conceito e fundamento**

Segurança deve ser tratada como requisito arquitetural. Eu considero autenticação, autorização, least privilege, secrets, criptografia em trânsito e em repouso, trust boundaries, auditoria e proteção de endpoints administrativos. Segurança apenas no gateway ou frontend não é suficiente para todos os cenários.

**Aplicação prática e aprofundamento**

Trace fluxo de credenciais e dados pessoais entre serviços. Defina menor privilégio, autenticação, autorização, criptografia e auditoria.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-versionamento-de-api"></a>

## Aula 19.62 — Versionamento de API

**Conceito e fundamento**

Versionamento é necessário quando preciso evoluir contrato sem quebrar consumidores. Estratégias incluem URI, header ou negociação de conteúdo. Prefiro mudanças backward compatible quando possível. Em microsserviços, também trato eventos como contratos versionados e evito mudanças destrutivas.

**Aplicação prática e aprofundamento**

Planeje inclusão de campo opcional antes de quebrar contrato. Defina estratégia de versionamento e prazo de descontinuação.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-backward-compatibility"></a>

## Aula 19.63 — Backward Compatibility

**Conceito e fundamento**

Backward compatibility significa que consumidores antigos continuam funcionando após evolução do produtor. Em APIs e eventos, prefiro adicionar campos opcionais, evitar remover ou renomear campos abruptamente e coordenar mudanças em etapas. Isso reduz necessidade de deploy sincronizado.

**Aplicação prática e aprofundamento**

Teste consumidor antigo contra versão nova de API e eventos. Analise remoção, renomeação e mudanças semânticas.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-strangler-fig-pattern"></a>

## Aula 19.64 — Strangler Fig Pattern

**Conceito e fundamento**

Strangler Fig permite substituir um sistema legado gradualmente, desviando funcionalidades para novos componentes enquanto o legado continua operando. É útil para migração incremental porque reduz risco de big bang. O desafio é manter integração e consistência durante o período de coexistência.

**Aplicação prática e aprofundamento**

Desvie gradualmente rota de pedido de legado para serviço novo. Defina validação, coexistência e plano de reversão.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-anti-corruption-layer"></a>

## Aula 19.65 — Anti-Corruption Layer

**Conceito e fundamento**

Anti-Corruption Layer protege um domínio contra modelos externos ou legados. Em vez de espalhar tipos e regras do sistema externo, crio uma camada que traduz contratos para o modelo interno. Isso reduz acoplamento e facilita substituição futura da integração.

**Aplicação prática e aprofundamento**

Crie adaptador anticorrupção que converte modelo legado para linguagem de domínio. Preserve semântica e trate erros explicitamente.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-12-factor-app"></a>

## Aula 19.66 — 12-Factor App

**Conceito e fundamento**

Os princípios 12-Factor são úteis para aplicações cloud-native: configuração externa, processos stateless, logs como fluxo de eventos, dependências explícitas e paridade entre ambientes. Eu não trato como regra absoluta, mas como um conjunto útil de práticas para facilitar deploy e operação.

**Aplicação prática e aprofundamento**

Externalize configuração, logs e processos; promova mesmo artefato. Discuta adequação dos fatores a aplicações Java modernas.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-cloud-native"></a>

## Aula 19.67 — Arquitetura Cloud-Native

**Conceito e fundamento**

Cloud-native não significa apenas hospedar na nuvem. Envolve projetar para automação, elasticidade, observabilidade, resiliência, configuração externa e infraestrutura dinâmica. Containers e Kubernetes podem fazer parte, mas a arquitetura precisa lidar corretamente com falhas, estado e operação.

**Aplicação prática e aprofundamento**

Desenhe serviço operável com containers, configuração externa, métricas e automação. Não confunda cloud-native com microsserviço obrigatório.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-kubernetes-na-arquitetura"></a>

## Aula 19.68 — Kubernetes na Arquitetura

**Conceito e fundamento**

Kubernetes resolve problemas de orquestração, como scheduling, service discovery, rollout, health checks e scaling. Ele não resolve regra de negócio, consistência de dados, idempotência ou arquitetura de domínio. Eu o trato como plataforma de execução, não como substituto de decisões arquiteturais.

**Aplicação prática e aprofundamento**

Mapeie deployment, service, ingress e probes de uma API. Identifique o que Kubernetes não resolve: contrato, dados e lógica de negócio.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-arquitetura-evolutiva"></a>

## Aula 19.69 — Arquitetura Evolutiva

**Conceito e fundamento**

Arquitetura evolutiva aceita que decisões mudam conforme o sistema cresce. Eu procuro decisões reversíveis, módulos bem definidos, métricas e fitness functions que ajudem a detectar degradação arquitetural. O objetivo não é prever tudo, mas manter capacidade de adaptação.

**Aplicação prática e aprofundamento**

Registre ADR revisável, métricas de fitness e passos pequenos de evolução. Defina sinais concretos para mudar arquitetura.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="arquitetura-resposta-completa-de-entrevista-arquitetura"></a>

## Aula 19.70 — Resumo de Entrevista

**Conceito e fundamento**

Arquitetura organiza responsabilidades e dependências para atender requisitos de negócio e qualidade. Começo por domínio, volume, latência, disponibilidade e custo, depois comparo alternativas. Em distribuição, considero consistência, idempotência, resiliência e observabilidade, registrando as consequências das decisões.

**Aplicação prática e aprofundamento**

Defenda arquitetura para checkout com equipe limitada e tráfego variável. Inclua limites de domínio, consistência, resiliência, observabilidade e alternativas.

[↑ Sumário do tópico](#arquitetura-arquitetura-de-software-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-microservicos-sumario"></a>

# 20. Microsserviços

**48 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [20.01 — Visão Geral — Microsserviços](#microservicos-visao-geral-microservicos)
- [20.02 — Quando usar Microsserviços](#microservicos-quando-usar-microservicos)
- [20.03 — Quando não usar Microsserviços](#microservicos-quando-nao-usar-microservicos)
- [20.04 — Monólito Modular vs Microsserviços](#microservicos-monolito-modular-vs-microservicos)
- [20.05 — Boundaries de Serviço](#microservicos-boundaries-de-servico)
- [20.06 — Banco por Serviço](#microservicos-banco-por-servico)
- [20.07 — Shared Database — Trade-off](#microservicos-shared-database-trade-off)
- [20.08 — Comunicação Síncrona](#microservicos-comunicacao-sincrona)
- [20.09 — Comunicação Assíncrona](#microservicos-comunicacao-assincrona)
- [20.10 — REST vs Mensageria](#microservicos-rest-vs-mensageria)
- [20.11 — Consistência Distribuída](#microservicos-consistencia-distribuida)
- [20.12 — Saga](#microservicos-saga)
- [20.13 — Saga — Orquestração vs Coreografia](#microservicos-saga-orquestracao-vs-coreografia)
- [20.14 — Outbox Pattern](#microservicos-outbox-pattern)
- [20.15 — Idempotência em Microsserviços](#microservicos-idempotencia-em-microservicos)
- [20.16 — Inbox e Consumidor Idempotente](#microservicos-microservicos-inbox-e-consumidor-idempotente)
- [20.17 — CDC vs Polling da Outbox](#microservicos-microservicos-cdc-vs-polling-da-outbox)
- [20.18 — Timeout](#microservicos-timeout)
- [20.19 — Budget de Latência e Deadline](#microservicos-microservicos-budget-de-latencia-e-deadline)
- [20.20 — Resultado Desconhecido Após Timeout](#microservicos-microservicos-resultado-desconhecido-apos-timeout)
- [20.21 — Retry](#microservicos-retry)
- [20.22 — Circuit Breaker](#microservicos-circuit-breaker)
- [20.23 — Estados do Circuit Breaker](#microservicos-microservicos-estados-do-circuit-breaker)
- [20.24 — Bulkhead](#microservicos-bulkhead)
- [20.25 — Fallback](#microservicos-fallback)
- [20.26 — API Gateway](#microservicos-api-gateway)
- [20.27 — Service Discovery](#microservicos-service-discovery)
- [20.28 — Load Balancing](#microservicos-load-balancing)
- [20.29 — Stateless](#microservicos-stateless)
- [20.30 — Escalabilidade Horizontal](#microservicos-escalabilidade-horizontal)
- [20.31 — Alta Disponibilidade](#microservicos-alta-disponibilidade)
- [20.32 — Observabilidade em Microsserviços](#microservicos-observabilidade-em-microservicos)
- [20.33 — Tracing Distribuído](#microservicos-tracing-distribuido)
- [20.34 — Trace Context e Propagação](#microservicos-microservicos-trace-context-e-propagacao)
- [20.35 — P95 e P99](#microservicos-p95-e-p99)
- [20.36 — SLO e Error Budget](#microservicos-slo-e-error-budget)
- [20.37 — Rate Limiting](#microservicos-rate-limiting)
- [20.38 — Backpressure](#microservicos-backpressure)
- [20.39 — Cache em Microsserviços](#microservicos-cache-em-microservicos)
- [20.40 — Cache Stampede](#microservicos-cache-stampede)
- [20.41 — Versionamento de API](#microservicos-versionamento-de-api)
- [20.42 — Backward Compatibility](#microservicos-backward-compatibility)
- [20.43 — Deploy Independente](#microservicos-deploy-independente)
- [20.44 — Falha em Cascata](#microservicos-falha-em-cascata)
- [20.45 — Degradação Graciosa](#microservicos-degradacao-graciosa)
- [20.46 — Configuração Distribuída](#microservicos-configuracao-distribuida)
- [20.47 — Segurança entre Serviços](#microservicos-seguranca-entre-servicos)
- [20.48 — Resumo de Entrevista](#microservicos-resposta-completa-de-entrevista-microservicos)

---

<a id="microservicos-visao-geral-microservicos"></a>

## Aula 20.01 — Visão Geral — Microsserviços

**Conceito e fundamento**

Microsserviços dividem uma aplicação em serviços menores, implantáveis de forma independente e normalmente alinhados a capacidades de negócio. O principal ganho é autonomia de deploy, escala e ownership; o principal custo é a complexidade distribuída, como rede, observabilidade, consistência eventual, segurança, versionamento e operação.

**Aplicação prática e aprofundamento**

Desenhe serviços de pedidos, estoque e pagamentos com ownership e deploy independente. Liste novos modos de falha que não existem numa chamada local.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-quando-usar-microservicos"></a>

## Aula 20.02 — Quando usar Microsserviços

**Conceito e fundamento**

Eu usaria microsserviços quando existem fronteiras de domínio claras e uma necessidade concreta de autonomia, como escalabilidade independente, ciclos de deploy diferentes, isolamento de falhas, requisitos de segurança distintos ou times com ownership separado. Não considero microsserviços uma evolução obrigatória de todo monólito.

**Aplicação prática e aprofundamento**

Escolha extração de serviço com demanda de escala ou autonomia de equipe comprovada. Compare ganhos com operação e rede.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-quando-nao-usar-microservicos"></a>

## Aula 20.03 — Quando não usar Microsserviços

**Conceito e fundamento**

Eu evitaria microsserviços quando o domínio ainda não está claro, o time é pequeno, o volume não exige distribuição ou a capacidade operacional é baixa. Nesses casos, um monólito modular normalmente entrega mais velocidade com menos complexidade.

**Aplicação prática e aprofundamento**

Avalie produto pequeno de equipe única e invariantes transacionais fortes. Justifique monólito modular como alternativa de menor custo.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-monolito-modular-vs-microservicos"></a>

## Aula 20.04 — Monólito Modular vs Microsserviços

**Conceito e fundamento**

Monólito modular mantém um único deploy, mas separa o código por módulos e boundaries claros. Microsserviços levam essa separação para processos e deploys independentes. Eu costumo preferir monólito modular enquanto autonomia operacional e de escala ainda não justificarem a distribuição.

**Aplicação prática e aprofundamento**

Projete fronteiras internas primeiro e compare extração física. Identifique sinais de autonomia, volume e frequência de mudanças.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-boundaries-de-servico"></a>

## Aula 20.05 — Boundaries de Serviço

**Conceito e fundamento**

Eu defino boundaries com base em capacidade de negócio e ownership de dados, não por tabelas ou camadas técnicas. Um bom serviço tende a encapsular seu próprio modelo, regras e persistência, reduzindo necessidade de chamadas excessivas entre serviços.

**Aplicação prática e aprofundamento**

Modele contratos e dados de um contexto de estoque; evite separar serviço por entidade CRUD sem necessidade de negócio.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-banco-por-servico"></a>

## Aula 20.06 — Banco por Serviço

**Conceito e fundamento**

Em microsserviços, cada serviço deve idealmente possuir ownership dos próprios dados. Compartilhar diretamente o mesmo schema cria acoplamento forte e permite que um serviço dependa da estrutura interna de outro. A integração deve ocorrer por APIs ou eventos.

**Aplicação prática e aprofundamento**

Defina usuário de banco exclusivo por serviço e integração por eventos. Planeje consultas que antes dependiam de joins compartilhados.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-shared-database-trade-off"></a>

## Aula 20.07 — Shared Database — Trade-off

**Conceito e fundamento**

Banco compartilhado simplifica joins e transações no início, mas reduz autonomia e aumenta acoplamento entre serviços. Pode ser aceitável em migração gradual, mas eu trataria como compromisso temporário se o objetivo real é independência entre serviços.

**Aplicação prática e aprofundamento**

Compare schema compartilhado com ownership isolado durante migração. Registre prazo e riscos de acoplamento de release.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-comunicacao-sincrona"></a>

## Aula 20.08 — Comunicação Síncrona

**Conceito e fundamento**

Comunicação síncrona é adequada quando o chamador precisa de resposta imediata. O custo é acoplamento temporal: se a dependência está lenta ou indisponível, o chamador sente diretamente. Por isso uso timeout, circuit breaker e observabilidade em chamadas remotas.

**Aplicação prática e aprofundamento**

Simule chamada REST de checkout para estoque com timeout e erro 503. Defina deadline, retry e fallback permitido.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-comunicacao-assincrona"></a>

## Aula 20.09 — Comunicação Assíncrona

**Conceito e fundamento**

Comunicação assíncrona desacopla produtor e consumidor no tempo e ajuda a absorver picos. Em troca, introduz consistência eventual, duplicidade, ordenação, retry, DLQ e necessidade de idempotência. Eu uso quando o fluxo tolera resposta posterior ou quando desacoplamento temporal é importante.

**Aplicação prática e aprofundamento**

Publique comando ou evento para processamento posterior. Defina confirmação, correlação, duplicidade e status visível ao cliente.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-rest-vs-mensageria"></a>

## Aula 20.10 — REST vs Mensageria

**Conceito e fundamento**

REST é melhor quando preciso de resposta imediata e um contrato request-response claro. Mensageria é melhor para propagação de eventos, processamento assíncrono e absorção de picos. Em muitos sistemas uso os dois: comando síncrono para iniciar uma operação e evento assíncrono para comunicar consequências.

**Aplicação prática e aprofundamento**

Compare consulta de saldo imediata com envio de notificação por broker. Escolha pelo requisito de resposta e tolerância a atraso.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-consistencia-distribuida"></a>

## Aula 20.11 — Consistência Distribuída

**Conceito e fundamento**

Em microsserviços eu evito tentar reproduzir uma transação ACID global entre serviços. Normalmente cada serviço mantém sua transação local e a consistência entre serviços é coordenada de forma eventual, usando eventos, Saga, Outbox e operações idempotentes.

**Aplicação prática e aprofundamento**

Desenhe estados pedido pendente, pago e falha. Defina invariantes locais, compensação e reconciliação de inconsistências.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-saga"></a>

## Aula 20.12 — Saga

**Conceito e fundamento**

Saga coordena uma operação de negócio distribuída por meio de várias transações locais. Se uma etapa falha, ações compensatórias podem desfazer efeitos de negócio anteriores. Pode ser implementada por orquestração ou coreografia.

**Aplicação prática e aprofundamento**

Modele saga de três etapas e falha após reserva. Defina compensação idempotente e estados de intervenção manual.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-saga-orquestracao-vs-coreografia"></a>

## Aula 20.13 — Saga — Orquestração vs Coreografia

**Conceito e fundamento**

Na orquestração existe um coordenador explícito do fluxo, o que facilita entendimento e controle. Na coreografia os serviços reagem a eventos, reduzindo centralização, mas o fluxo pode ficar mais difícil de rastrear. Eu escolho conforme complexidade e necessidade de governança do processo.

**Aplicação prática e aprofundamento**

Compare uma saga com orquestrador e fluxo coreografado. Avalie descoberta do fluxo, dependências e evolução de participantes.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-outbox-pattern"></a>

## Aula 20.14 — Outbox Pattern

**Conceito e fundamento**

Outbox resolve o problema de atualizar o banco e publicar um evento de forma consistente sem transação distribuída. A aplicação grava a mudança de negócio e o registro da outbox na mesma transação local. Depois, outro processo publica a mensagem.

**Aplicação prática e aprofundamento**

Grave entidade e registro outbox atomicamente; interrompa relay após publicar. Explique duplicação esperada e deduplicação.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-idempotencia-em-microservicos"></a>

## Aula 20.15 — Idempotência em Microsserviços

**Conceito e fundamento**

Idempotência garante que uma operação possa ser repetida sem gerar efeitos adicionais indevidos. Ela é importante em retries e mensageria. Eu implemento com chave idempotente, unique constraint, tabela de eventos processados ou lógica naturalmente idempotente.

**Aplicação prática e aprofundamento**

Simule duas chamadas com mesma chave em réplicas distintas. Proteja atomicamente com constraint e devolva resultado compatível.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-microservicos-inbox-e-consumidor-idempotente"></a>

## Aula 20.16 — Inbox e Consumidor Idempotente

**Conceito e fundamento**

Registro o identificador do evento recebido e a mudança de negócio na mesma transação local, com unicidade para impedir processamento duplicado. Só confirmo o consumo após o commit; efeitos externos exigem sua própria estratégia, como outra outbox ou chave idempotente.

**Aplicação prática e aprofundamento**

Crie tabela inbox com ID de evento único e alteração de negócio na mesma transação. Teste crash antes de ACK.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-microservicos-cdc-vs-polling-da-outbox"></a>

## Aula 20.17 — CDC vs Polling da Outbox

**Conceito e fundamento**

Polling consulta registros pendentes da outbox; CDC acompanha mudanças confirmadas no log do banco. CDC pode reduzir consultas de varredura, mas exige infraestrutura e operação próprias. Em ambos, considero reentrega, ordenação e limpeza dos registros.

**Aplicação prática e aprofundamento**

Compare polling com bloqueio de linhas e CDC pelo log transacional. Avalie lag, operação do conector, duplicidade e limpeza.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-timeout"></a>

## Aula 20.18 — Timeout

**Conceito e fundamento**

Timeout limita quanto tempo um serviço espera por uma dependência. Sem timeout, threads, conexões e recursos podem ficar presos indefinidamente. O timeout deve respeitar o budget total da requisição e ser coerente com retries.

**Aplicação prática e aprofundamento**

Configure timeout de conexão e leitura num cliente Java. Distinga prazo de espera de cancelamento do efeito remoto.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-microservicos-budget-de-latencia-e-deadline"></a>

## Aula 20.19 — Budget de Latência e Deadline

**Conceito e fundamento**

Em chamadas sequenciais, somo os orçamentos de cada etapa; em paralelas, considero o caminho mais lento e o custo de coordenação. Reservo margem para processamento local e retries e propago o prazo restante. Não somo P99s como se fossem um P99 total exato.

**Aplicação prática e aprofundamento**

Distribua 500 ms fictícios entre gateway, serviço e dependências, preservando margem. Rejeite trabalho quando não houver tempo útil.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-microservicos-resultado-desconhecido-apos-timeout"></a>

## Aula 20.20 — Resultado Desconhecido Após Timeout

**Conceito e fundamento**

Timeout informa que a resposta não chegou no prazo, não que o servidor deixou de executar a operação. Para efeitos como cobrança, consulto o estado ou repito com a mesma chave idempotente antes de iniciar uma nova operação.

**Aplicação prática e aprofundamento**

Simule cobrança confirmada no provedor mas resposta perdida. Consulte status ou reenvie chave idempotente, sem cobrar novamente às cegas.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-retry"></a>

## Aula 20.21 — Retry

**Conceito e fundamento**

Retry deve ser usado apenas para falhas transitórias e quando a operação suporta reexecução. Eu limito tentativas, uso backoff e jitter e verifico idempotência. Retry mal configurado pode amplificar uma indisponibilidade.

**Aplicação prática e aprofundamento**

Defina retry somente para erros transitórios com backoff, jitter e máximo de tentativas. Avalie amplificação de carga.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-circuit-breaker"></a>

## Aula 20.22 — Circuit Breaker

**Conceito e fundamento**

Circuit Breaker interrompe temporariamente chamadas para uma dependência com alta taxa de falha, evitando desperdício de recursos e falha em cascata. Ele normalmente passa por estados fechado, aberto e semiaberto.

**Aplicação prática e aprofundamento**

Simule falhas consecutivas em dependência e observe breaker. Explique diferença entre interromper chamadas e consertar dependência.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-microservicos-estados-do-circuit-breaker"></a>

## Aula 20.23 — Estados do Circuit Breaker

**Conceito e fundamento**

Fechado permite chamadas e mede falhas; aberto rejeita rapidamente as chamadas protegidas; semiaberto libera tentativas de avaliação. Se a dependência se recupera, volta a fechar; se a falha persiste, abre novamente. Ele não substitui timeout nem limite de concorrência.

**Aplicação prática e aprofundamento**

Modele CLOSED, OPEN e HALF_OPEN e transições por janela e sondagem. Escolha parâmetros por SLO e comportamento observado.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-bulkhead"></a>

## Aula 20.24 — Bulkhead

**Conceito e fundamento**

Bulkhead isola recursos para impedir que a falha de uma dependência consuma toda a capacidade da aplicação. Pode ser implementado com pools separados, semáforos ou limites de concorrência.

**Aplicação prática e aprofundamento**

Separe limites de concorrência de pagamento e recomendações. Teste saturação de um pool sem afetar o outro.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-fallback"></a>

## Aula 20.25 — Fallback

**Conceito e fundamento**

Fallback fornece uma resposta alternativa quando uma dependência falha. Eu só uso quando existe uma resposta de negócio válida. Fallback silencioso pode mascarar incidentes e retornar informação incorreta.

**Aplicação prática e aprofundamento**

Defina fallback de catálogo em cache; para cobrança incerta, devolva estado pendente. Diferencie degradação segura de mascarar erro.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-api-gateway"></a>

## Aula 20.26 — API Gateway

**Conceito e fundamento**

API Gateway centraliza preocupações de borda, como roteamento, autenticação, rate limiting, headers e observabilidade. Evito colocar regra de negócio no gateway para não criar um novo monólito central.

**Aplicação prática e aprofundamento**

Roteie APIs por serviço no gateway; defina autenticação, rate limit e rastreamento. Não mova toda a lógica de domínio para gateway.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-service-discovery"></a>

## Aula 20.27 — Service Discovery

**Conceito e fundamento**

Service discovery permite localizar instâncias dinamicamente. Em Kubernetes, normalmente uso os mecanismos nativos de Services e DNS antes de adicionar um registry dedicado.

**Aplicação prática e aprofundamento**

Resolva serviço pelo DNS e simule retirada de pod. Considere TTL, readiness e conexões abertas.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-load-balancing"></a>

## Aula 20.28 — Load Balancing

**Conceito e fundamento**

Load balancing distribui tráfego entre instâncias disponíveis. Pode existir no cliente, gateway, proxy ou infraestrutura. É complementar a health checks, autoscaling e resiliência.

**Aplicação prática e aprofundamento**

Compare round-robin e distribuição por conexões ou carga. Verifique comportamento quando uma réplica fica lenta.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-stateless"></a>

## Aula 20.29 — Stateless

**Conceito e fundamento**

Serviços stateless não dependem de estado de sessão local entre requisições, o que facilita scale-out e failover. Estado durável deve ficar em sistemas apropriados, como banco, cache ou storage externo.

**Aplicação prática e aprofundamento**

Mantenha sessão e arquivos fora de réplicas efêmeras. Preserve idempotência e estado de negócio em armazenamento adequado.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-escalabilidade-horizontal"></a>

## Aula 20.30 — Escalabilidade Horizontal

**Conceito e fundamento**

Escalabilidade horizontal adiciona instâncias para aumentar capacidade. Para funcionar bem, preciso evitar estado local, compartilhar apenas o necessário e garantir que banco, cache e mensageria também suportem o crescimento.

**Aplicação prática e aprofundamento**

Escale de 3 a 10 réplicas e calcule conexões JDBC totais. Identifique gargalo compartilhado que impede ganho linear.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-alta-disponibilidade"></a>

## Aula 20.31 — Alta Disponibilidade

**Conceito e fundamento**

Alta disponibilidade exige eliminar single points of failure em toda a cadeia: aplicação, banco, broker, rede e infraestrutura. Subir duas instâncias da aplicação não é suficiente se uma dependência crítica continua única.

**Aplicação prática e aprofundamento**

Projete redundância por zona, health checks e capacidade para perda parcial. Teste failover e dependências de estado.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-observabilidade-em-microservicos"></a>

## Aula 20.32 — Observabilidade em Microsserviços

**Conceito e fundamento**

Em microsserviços eu considero logs, métricas e traces obrigatórios para investigação. Correlation ID e trace ID ajudam a seguir uma requisição entre serviços, enquanto p95, p99, taxa de erro e saturação mostram comportamento agregado.

**Aplicação prática e aprofundamento**

Defina métricas RED, logs estruturados e traces para cada serviço. Correlacione com dependências e limites de recursos.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-tracing-distribuido"></a>

## Aula 20.33 — Tracing Distribuído

**Conceito e fundamento**

Tracing distribuído mostra o caminho de uma requisição por múltiplos serviços e o tempo gasto em cada etapa. É especialmente útil para descobrir qual dependência está elevando latência ou causando falha.

**Aplicação prática e aprofundamento**

Trace checkout com spans HTTP, JDBC e Kafka. Diferencie tempo próprio, espera e caminho crítico.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-microservicos-trace-context-e-propagacao"></a>

## Aula 20.34 — Trace Context e Propagação

**Conceito e fundamento**

Um trace relaciona spans de uma operação entre serviços. Propago o contexto por headers ou metadados de mensagens e configuro sua continuidade em tarefas assíncronas; correlation ID sozinho não mede durações nem reconstrói automaticamente toda a árvore de chamadas.

**Aplicação prática e aprofundamento**

Propague W3C traceparent em HTTP e contexto em headers de mensagem. Evite confundir trace ID com chave idempotente.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-p95-e-p99"></a>

## Aula 20.35 — P95 e P99

**Conceito e fundamento**

P95 e P99 indicam os limites abaixo dos quais ficam aproximadamente 95% e 99% das latências observadas. Acompanho-os por operação e dependência, junto com volume e erros; a média de percentis ou a soma dos P99s não produz o P99 de ponta a ponta.

**Aplicação prática e aprofundamento**

Compare P95 e P99 durante falha parcial. Use histogramas agregáveis e observe volume e erros ao interpretar percentis.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-slo-e-error-budget"></a>

## Aula 20.36 — SLO e Error Budget

**Conceito e fundamento**

SLO define um objetivo de confiabilidade ou latência. Error budget representa quanto de indisponibilidade ou erro ainda é aceitável dentro desse objetivo. Eu uso isso para equilibrar velocidade de entrega e investimento em confiabilidade.

**Aplicação prática e aprofundamento**

Defina SLO mensal de sucesso e latência, acompanhe consumo de orçamento de erro. Use burn rate para priorizar incidentes.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-rate-limiting"></a>

## Aula 20.37 — Rate Limiting

**Conceito e fundamento**

Rate limiting protege o serviço e suas dependências contra excesso de requisições. Pode ser aplicado por usuário, token, tenant ou IP. Também preciso definir como clientes devem reagir, normalmente usando `429` e política de retry apropriada.

**Aplicação prática e aprofundamento**

Limite requisições por tenant e capacidade global. Compare token bucket, rejeição e proteção de dependências downstream.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-backpressure"></a>

## Aula 20.38 — Backpressure

**Conceito e fundamento**

Backpressure controla o fluxo quando produtores geram trabalho mais rápido que consumidores conseguem processar. Pode ser implementado com filas limitadas, semáforos, rate limiting ou mecanismos reativos. Sem backpressure, o sistema tende a acumular trabalho até esgotar recursos.

**Aplicação prática e aprofundamento**

Modele produtor Kafka mais rápido que consumidor e fila HTTP limitada. Defina sinais de pressão e reação sem memória ilimitada.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-cache-em-microservicos"></a>

## Aula 20.39 — Cache em Microsserviços

**Conceito e fundamento**

Cache reduz latência e carga na origem, mas introduz risco de dados desatualizados e problemas de invalidação. Eu defino TTL, chave, política de eviction e comportamento em miss. Cache deve ser tratado como otimização, não como fonte de verdade.

**Aplicação prática e aprofundamento**

Escolha cache de produto com TTL e invalidação por evento. Defina comportamento em indisponibilidade e staleness aceitável.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-cache-stampede"></a>

## Aula 20.40 — Cache Stampede

**Conceito e fundamento**

Cache stampede ocorre quando uma chave muito acessada expira e várias requisições vão simultaneamente à origem. Estratégias comuns incluem TTL com jitter, locking por chave, single-flight e refresh antecipado.

**Aplicação prática e aprofundamento**

Simule expiração simultânea de produto popular em várias réplicas. Compare single-flight local/distribuído e jitter de TTL.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-versionamento-de-api"></a>

## Aula 20.41 — Versionamento de API

**Conceito e fundamento**

Versionamento é necessário quando preciso evoluir contratos sem quebrar consumidores. Prefiro mudanças backward compatible sempre que possível, como adicionar campos opcionais em vez de remover ou renomear campos de forma abrupta.

**Aplicação prática e aprofundamento**

Adicione campo opcional e documente breaking change em API nova. Planeje convivência e retirada de versão antiga.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-backward-compatibility"></a>

## Aula 20.42 — Backward Compatibility

**Conceito e fundamento**

Backward compatibility permite que consumidores antigos continuem funcionando enquanto o produtor evolui. Isso reduz deploy coordenado entre serviços e é especialmente importante em APIs e eventos assíncronos.

**Aplicação prática e aprofundamento**

Teste compatibilidade entre releases independentes de produtor e consumidor. Avalie mudanças em tipos, obrigatoriedade e significado.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-deploy-independente"></a>

## Aula 20.43 — Deploy Independente

**Conceito e fundamento**

Deploy independente é um dos principais objetivos de microsserviços, mas só existe de verdade quando contratos, banco, configuração e dependências também estão desacoplados. Se todo deploy exige coordenação entre serviços, a arquitetura ainda está fortemente acoplada.

**Aplicação prática e aprofundamento**

Implante versão nova de estoque sem alterar pedidos simultaneamente. Use contratos compatíveis e rollout observável.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-falha-em-cascata"></a>

## Aula 20.44 — Falha em Cascata

**Conceito e fundamento**

Falha em cascata acontece quando a degradação de um serviço consome recursos de serviços dependentes e propaga o problema. Timeout, circuit breaker, bulkhead, rate limiting e degradação graciosa ajudam a limitar esse efeito.

**Aplicação prática e aprofundamento**

Simule timeout de estoque causando filas e retries de pedidos. Identifique propagação e interrompa com deadline, bulkhead e breaker.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-degradacao-graciosa"></a>

## Aula 20.45 — Degradação Graciosa

**Conceito e fundamento**

Degradação graciosa mantém funcionalidades essenciais mesmo quando componentes secundários falham. Um exemplo é continuar permitindo checkout se recomendações estiverem indisponíveis. O fallback precisa ser explícito e observável.

**Aplicação prática e aprofundamento**

Mantenha compra essencial disponível sem recomendações ou histórico opcional. Defina indicadores de degradação e recuperação.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-configuracao-distribuida"></a>

## Aula 20.46 — Configuração Distribuída

**Conceito e fundamento**

Configuração distribuída centraliza propriedades comuns a vários serviços, mas cria uma dependência operacional adicional. Eu avalio disponibilidade, versionamento, segurança de secrets e comportamento de startup quando a fonte de configuração está indisponível.

**Aplicação prática e aprofundamento**

Externalize configurações com versionamento, validação e rollout. Defina comportamento se provedor de config falhar.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-seguranca-entre-servicos"></a>

## Aula 20.47 — Segurança entre Serviços

**Conceito e fundamento**

Segurança entre serviços envolve autenticação, autorização, criptografia em trânsito, least privilege e proteção de secrets. Mesmo em rede interna, eu não assumo confiança irrestrita sem analisar o trust boundary.

**Aplicação prática e aprofundamento**

Compare identidade de workload, mTLS e token de serviço. Autorize por operação, aplique menor privilégio e rotação de credenciais.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="microservicos-resposta-completa-de-entrevista-microservicos"></a>

## Aula 20.48 — Resumo de Entrevista

**Conceito e fundamento**

Microsserviços oferecem autonomia de deploy e escala, com custos de rede, dados e operação. Defino fronteiras de domínio e contratos claros, combino transações locais com Saga e Outbox e protejo dependências com limites. Só distribuo quando os benefícios justificam essa complexidade.

**Aplicação prática e aprofundamento**

Desenhe microsserviço de pagamento com Outbox, idempotência, deadline e observabilidade. Explique consequências de falha antes e depois de cada commit.

[↑ Sumário do tópico](#microservicos-microservicos-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-sumario"></a>

# 21. Kafka

**58 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [21.01 — Visão Geral — Kafka](#kafka-visao-geral-kafka)
- [21.02 — Broker](#kafka-broker)
- [21.03 — KRaft e Controller](#kafka-kafka-kraft-e-controller)
- [21.04 — Topic](#kafka-topic)
- [21.05 — Partition](#kafka-partition)
- [21.06 — Offset](#kafka-offset)
- [21.07 — Partition Key](#kafka-partition-key)
- [21.08 — Producer](#kafka-producer)
- [21.09 — Consumer](#kafka-consumer)
- [21.10 — Consumer Group](#kafka-consumer-group)
- [21.11 — Mais Partições que Consumidores](#kafka-mais-particoes-que-consumidores)
- [21.12 — Mais Consumidores que Partições](#kafka-mais-consumidores-que-particoes)
- [21.13 — Ordenação](#kafka-ordenacao)
- [21.14 — Leader e Replicas](#kafka-leader-e-replicas)
- [21.15 — Replication Factor](#kafka-replication-factor)
- [21.16 — ISR](#kafka-isr)
- [21.17 — acks=0, 1 e all](#kafka-acks-0-1-e-all)
- [21.18 — min.insync.replicas](#kafka-min-insync-replicas)
- [21.19 — At-most-once](#kafka-at-most-once)
- [21.20 — At-least-once](#kafka-at-least-once)
- [21.21 — Exactly-once](#kafka-exactly-once)
- [21.22 — Transações Kafka e read_committed](#kafka-kafka-transacoes-kafka-e-read-committed)
- [21.23 — Producer Idempotente](#kafka-producer-idempotente)
- [21.24 — Consumer Idempotente](#kafka-consumer-idempotente)
- [21.25 — Commit de Offset](#kafka-commit-de-offset)
- [21.26 — Auto Commit vs Manual Commit](#kafka-auto-commit-vs-manual-commit)
- [21.27 — Rebalance](#kafka-rebalance)
- [21.28 — max.poll.interval.ms e Processamento Lento](#kafka-kafka-max-poll-interval-ms-e-processamento-lento)
- [21.29 — Cooperative Rebalancing](#kafka-cooperative-rebalancing)
- [21.30 — Consumer Lag](#kafka-consumer-lag)
- [21.31 — Lag em Produção](#kafka-lag-em-producao)
- [21.32 — Retention](#kafka-retention)
- [21.33 — Log Compaction](#kafka-log-compaction)
- [21.34 — Replay](#kafka-replay)
- [21.35 — DLQ](#kafka-dlq)
- [21.36 — Retry com Kafka](#kafka-retry-com-kafka)
- [21.37 — Retry Topics e Ordenação](#kafka-kafka-retry-topics-e-ordenacao)
- [21.38 — Poison Pill](#kafka-poison-pill)
- [21.39 — Schema Evolution](#kafka-schema-evolution)
- [21.40 — Schema Registry](#kafka-schema-registry)
- [21.41 — Compatibilidade Backward, Forward e Full](#kafka-kafka-compatibilidade-backward-forward-e-full)
- [21.42 — Kafka vs RabbitMQ](#kafka-kafka-vs-rabbitmq)
- [21.43 — Kafka vs SQS](#kafka-kafka-vs-sqs)
- [21.44 — Kafka vs Banco de Dados](#kafka-kafka-vs-banco-de-dados)
- [21.45 — Kafka e Outbox](#kafka-kafka-e-outbox)
- [21.46 — Kafka Connect e Kafka Streams](#kafka-kafka-kafka-connect-e-kafka-streams)
- [21.47 — Kafka e Spring](#kafka-kafka-e-spring)
- [21.48 — @KafkaListener](#kafka-kafkalistener)
- [21.49 — Concorrência no Spring Kafka](#kafka-concorrencia-no-spring-kafka)
- [21.50 — Partições e Escalabilidade](#kafka-particoes-e-escalabilidade)
- [21.51 — Hot Partition](#kafka-hot-partition)
- [21.52 — Batching](#kafka-batching)
- [21.53 — Backpressure no Consumidor](#kafka-backpressure-no-consumidor)
- [21.54 — Observabilidade Kafka](#kafka-observabilidade-kafka)
- [21.55 — Falha de Broker](#kafka-falha-de-broker)
- [21.56 — Kafka e Ordenação por Entidade](#kafka-kafka-e-ordenacao-por-entidade)
- [21.57 — Kafka e Transação com Banco](#kafka-kafka-e-transacao-com-banco)
- [21.58 — Resumo de Entrevista](#kafka-resposta-completa-de-entrevista-kafka)

---

<a id="kafka-visao-geral-kafka"></a>

## Aula 21.01 — Visão Geral — Kafka

**Conceito e fundamento**

Apache Kafka é uma plataforma distribuída de streaming de eventos baseada em log append-only. Produtores publicam registros em tópicos, tópicos são divididos em partições e consumidores leem os eventos mantendo posição por offset. Kafka é muito forte em throughput, retenção e processamento distribuído de eventos.

**Aplicação prática e aprofundamento**

Modele eventos de pedido em log distribuído, com produtores e grupos consumidores. Diferencie replay de fila destrutiva.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-broker"></a>

## Aula 21.02 — Broker

**Conceito e fundamento**

Broker é um servidor Kafka que armazena partições e atende produtores e consumidores. Um cluster é composto por múltiplos brokers para distribuir carga e fornecer redundância.

**Aplicação prática e aprofundamento**

Identifique brokers que hospedam líderes e réplicas de partições. Analise disco, rede, CPU e distribuição de carga.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-kraft-e-controller"></a>

## Aula 21.03 — KRaft e Controller

**Conceito e fundamento**

KRaft mantém metadados do cluster usando um quorum de controllers baseado em Raft. Brokers armazenam e servem os registros; controllers coordenam metadados e liderança. Essa distinção ajuda a separar problemas do plano de controle e do fluxo de dados.

**Aplicação prática e aprofundamento**

Desenhe quorum de controllers KRaft e brokers. Diferencie metadados do cluster e armazenamento de registros.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-topic"></a>

## Aula 21.04 — Topic

**Conceito e fundamento**

Topic é uma categoria lógica de eventos. Um tópico é dividido em partições, e cada registro pertence a uma dessas partições. A escolha do número de partições influencia paralelismo, throughput e ordenação.

**Aplicação prática e aprofundamento**

Defina tópico pedidos por contrato de evento, retenção e ownership. Evite tópico por entidade individual sem requisito.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-partition"></a>

## Aula 21.05 — Partition

**Conceito e fundamento**

Partition é um log ordenado e append-only dentro de um tópico. A ordem é garantida dentro de uma mesma partição, não globalmente entre todas as partições do tópico.

**Aplicação prática e aprofundamento**

Distribua eventos de clientes entre partições. Relacione unidade de ordenação, paralelismo e custo operacional.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-offset"></a>

## Aula 21.06 — Offset

**Conceito e fundamento**

Offset identifica a posição de um registro dentro de uma partição. O consumidor usa offsets para saber até onde processou. O offset não é um identificador global do evento; ele só faz sentido dentro daquela partição.

**Aplicação prática e aprofundamento**

Consuma offsets sucessivos e registre posição de próximo registro. Explique diferença entre offset local de partição e ID de evento.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-partition-key"></a>

## Aula 21.07 — Partition Key

**Conceito e fundamento**

A partition key influencia em qual partição um evento será gravado. Eventos com a mesma chave tendem a ir para a mesma partição, o que ajuda a preservar ordenação por entidade, como `orderId`. O trade-off é risco de hotspot se poucas chaves concentram muito volume.

**Aplicação prática e aprofundamento**

Use pedidoId como chave e avalie distribuição. Explique efeito de aumentar partições na estratégia de roteamento.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-producer"></a>

## Aula 21.08 — Producer

**Conceito e fundamento**

Producer envia eventos para tópicos e escolhe partição com base na key, estratégia de particionamento ou distribuição padrão. Em produção, considero `acks`, retries, idempotência do producer, batching e compressão.

**Aplicação prática e aprofundamento**

Configure produtor Java com serializers e tratamento de resultado assíncrono. Distinga envio aceito pelo cliente de confirmação pelo broker.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-consumer"></a>

## Aula 21.09 — Consumer

**Conceito e fundamento**

Consumer lê registros das partições e controla o progresso através de offsets. O processamento deve considerar falhas, commit de offset, idempotência e tempo máximo de processamento.

**Aplicação prática e aprofundamento**

Implemente consumidor com poll, processamento e commit planejado. Identifique limite de lote e recuperação após falha.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-consumer-group"></a>

## Aula 21.10 — Consumer Group

**Conceito e fundamento**

Consumer group permite paralelizar consumo de um tópico. Dentro do mesmo grupo, uma partição é atribuída a no máximo um consumidor ativo por vez. Grupos diferentes recebem o mesmo fluxo de eventos de forma independente.

**Aplicação prática e aprofundamento**

Crie grupos faturamento e analytics no mesmo tópico. Explique consumo independente e atribuição de partições dentro de cada grupo.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-mais-particoes-que-consumidores"></a>

## Aula 21.11 — Mais Partições que Consumidores

**Conceito e fundamento**

Se existem mais partições do que consumidores no grupo, alguns consumidores processam várias partições. Isso aumenta o paralelismo potencial até o número de consumidores atingir o número de partições.

**Aplicação prática e aprofundamento**

Distribua seis partições entre três consumidores do mesmo grupo. Avalie paralelismo e carga desigual por partição.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-mais-consumidores-que-particoes"></a>

## Aula 21.12 — Mais Consumidores que Partições

**Conceito e fundamento**

Se há mais consumidores que partições no mesmo grupo, consumidores excedentes ficam ociosos porque uma partição não é processada simultaneamente por dois consumidores do mesmo grupo.

**Aplicação prática e aprofundamento**

Distribua três partições entre cinco consumidores do mesmo grupo. Identifique consumidores ociosos e custo de escalar além das partições.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-ordenacao"></a>

## Aula 21.13 — Ordenação

**Conceito e fundamento**

Kafka garante ordenação apenas dentro de uma partição. Se preciso manter ordem por cliente ou pedido, uso uma key estável para que eventos relacionados caiam na mesma partição. Isso reduz paralelismo para aquela chave, mas preserva sequência.

**Aplicação prática e aprofundamento**

Publique eventos A1, B1 e A2 com chaves por pedido. Explique garantia por partição e ausência de ordem global.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-leader-e-replicas"></a>

## Aula 21.14 — Leader e Replicas

**Conceito e fundamento**

Cada partição possui um leader e pode possuir replicas. Produtores e consumidores trabalham principalmente com o leader. As replicas mantêm cópias para permitir failover quando o leader fica indisponível.

**Aplicação prática e aprofundamento**

Simule perda do líder com réplicas sincronizadas disponíveis. Diferencie eleição, disponibilidade e possível perda conforme configuração.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-replication-factor"></a>

## Aula 21.15 — Replication Factor

**Conceito e fundamento**

Replication factor define quantas cópias de cada partição existem no cluster. Um fator maior aumenta tolerância a falhas, mas também aumenta uso de disco e tráfego de replicação.

**Aplicação prática e aprofundamento**

Escolha replication factor em cluster com múltiplas zonas. Avalie tolerância a falhas, disco e disponibilidade de escritas.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-isr"></a>

## Aula 21.16 — ISR

**Conceito e fundamento**

ISR, In-Sync Replicas, representa replicas suficientemente sincronizadas com o leader. Esse conjunto é importante para decisões de durabilidade e failover.

**Aplicação prática e aprofundamento**

Observe ISR diminuir quando seguidor atrasa. Explique como isso interage com acks e min.insync.replicas.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-acks-0-1-e-all"></a>

## Aula 21.17 — acks=0, 1 e all

**Conceito e fundamento**

`acks=0` não espera confirmação; `acks=1` espera o leader; `acks=all` espera as réplicas atualmente no ISR. `min.insync.replicas` estabelece o mínimo de réplicas sincronizadas para aceitar a escrita com `acks=all`; não é o número fixo de confirmações quando o ISR é maior. [Referência](https://kafka.apache.org/41/design/design/)

**Aplicação prática e aprofundamento**

Compare confirmação sem ACK, líder e ISR com acks=all. Explique risco de perda, latência e requisitos de réplicas sincronizadas.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-min-insync-replicas"></a>

## Aula 21.18 — min.insync.replicas

**Conceito e fundamento**

`min.insync.replicas` define o número mínimo de replicas em sincronia necessário para aceitar gravações quando o producer usa `acks=all`. Essa combinação ajuda a evitar confirmar escrita com redundância insuficiente.

**Aplicação prática e aprofundamento**

Configure RF=3 e min ISR=2 com acks=all em teste. Analise indisponibilidade de escrita quando apenas uma réplica sincronizada resta.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-at-most-once"></a>

## Aula 21.19 — At-most-once

**Conceito e fundamento**

At-most-once prioriza evitar duplicidade, mas pode perder mensagens. Isso ocorre, por exemplo, se o offset é confirmado antes de o processamento ser concluído e a aplicação falha depois.

**Aplicação prática e aprofundamento**

Faça commit antes de efeito e simule crash. Identifique possibilidade de perda de processamento, não apenas de mensagem no log.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-at-least-once"></a>

## Aula 21.20 — At-least-once

**Conceito e fundamento**

At-least-once prioriza não perder mensagens, mas permite duplicidade. É comum confirmar o offset depois do processamento. Se a aplicação processa e falha antes do commit, o evento pode ser reentregue. Por isso idempotência é importante.

**Aplicação prática e aprofundamento**

Faça efeito antes de commit e simule crash. Identifique reentrega e implemente deduplicação no destino.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-exactly-once"></a>

## Aula 21.21 — Exactly-once

**Conceito e fundamento**

Exactly-once em Kafka depende do escopo. Kafka oferece mecanismos como producer idempotente e transações para fluxos Kafka-to-Kafka. Isso não significa automaticamente exactly-once end-to-end quando existem efeitos externos, como banco de dados ou chamadas HTTP.

**Aplicação prática e aprofundamento**

Compare transação Kafka consume-transform-produce com gravação JDBC externa. Explique fronteiras de exactly-once e necessidade de idempotência externa.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-transacoes-kafka-e-read-committed"></a>

## Aula 21.22 — Transações Kafka e read_committed

**Conceito e fundamento**

Uma transação Kafka pode agrupar publicações e offsets no próprio Kafka. `read_committed` evita entregar registros de transações abortadas ou ainda abertas como resultados confirmados; isso não inclui automaticamente o commit de um banco externo. [Referência](https://kafka.apache.org/41/design/design/)

**Aplicação prática e aprofundamento**

Publique registros em transação Kafka abortada e compare consumidores read_committed e read_uncommitted. Analise offsets e visibilidade.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-producer-idempotente"></a>

## Aula 21.23 — Producer Idempotente

**Conceito e fundamento**

Producer idempotente evita duplicatas causadas por retries do próprio producer dentro das garantias do Kafka. Ele não resolve sozinho duplicidade de negócio causada por reprocessamento no consumidor.

**Aplicação prática e aprofundamento**

Simule retry do produtor após ACK perdido com idempotência configurada. Diferencie duplicação de tentativa e eventos enviados duas vezes pela aplicação.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-consumer-idempotente"></a>

## Aula 21.24 — Consumer Idempotente

**Conceito e fundamento**

Consumer idempotente garante que reentrega do mesmo evento não produza efeito duplicado. Estratégias comuns são chave idempotente, unique constraint, tabela de eventos processados ou operação naturalmente idempotente.

**Aplicação prática e aprofundamento**

Use eventId único e tabela inbox com efeito local transacional. Teste repetição do mesmo evento em consumidor Java.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-commit-de-offset"></a>

## Aula 21.25 — Commit de Offset

**Conceito e fundamento**

O offset confirmado indica de onde o grupo deve retomar; normalmente registro o próximo offset a consumir. Confirmar antes de concluir pode perder processamento; confirmar depois pode gerar reentrega. Com execução paralela, não avanço além de registros anteriores ainda incompletos.

**Aplicação prática e aprofundamento**

Consuma lote e confirme offset de próximo registro somente após processamento requerido. Discuta commits por partição e lacunas.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-auto-commit-vs-manual-commit"></a>

## Aula 21.26 — Auto Commit vs Manual Commit

**Conceito e fundamento**

Auto commit simplifica configuração, mas reduz controle sobre o ponto exato em que o progresso é confirmado. Manual commit permite alinhar offset ao processamento, porém exige mais cuidado com erros e rebalances.

**Aplicação prática e aprofundamento**

Compare auto commit e manual em processamento longo. Identifique risco de confirmar registros ainda não concluídos e custo de controle manual.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-rebalance"></a>

## Aula 21.27 — Rebalance

**Conceito e fundamento**

Rebalance redistribui partições entre consumidores de um grupo quando consumidores entram, saem ou quando metadados mudam. Durante esse processo pode haver pausa no consumo. Rebalances frequentes prejudicam estabilidade e throughput.

**Aplicação prática e aprofundamento**

Adicione consumidor ao grupo e observe revogação/atribuição de partições. Defina encerramento e commits de forma segura.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-max-poll-interval-ms-e-processamento-lento"></a>

## Aula 21.28 — max.poll.interval.ms e Processamento Lento

**Conceito e fundamento**

O intervalo máximo entre chamadas de poll limita quanto tempo um consumidor pode ficar sem avançar o ciclo esperado. Processamento demorado pode provocar perda da atribuição; ajusto tamanho dos lotes e execução sem confirmar offsets antes de concluir o trabalho.

**Aplicação prática e aprofundamento**

Simule processamento mais demorado que max.poll.interval.ms. Ajuste lote, duração e desenho sem simplesmente aumentar todos os timeouts.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-cooperative-rebalancing"></a>

## Aula 21.29 — Cooperative Rebalancing

**Conceito e fundamento**

Cooperative rebalancing reduz impacto ao mover partições de forma mais incremental, evitando parar todo o grupo quando possível. É útil para reduzir pausas em grupos maiores.

**Aplicação prática e aprofundamento**

Compare rebalance incremental cooperativo e revogação ampla em configuração suportada. Observe impacto na continuidade de processamento.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-consumer-lag"></a>

## Aula 21.30 — Consumer Lag

**Conceito e fundamento**

Consumer lag expressa a distância entre a posição de referência do log e a posição do consumidor, conforme a métrica. Lag por offset confirmado pode incluir trabalho já processado sem commit; comparo tendência, idade dos eventos, throughput e erros para interpretar o atraso.

**Aplicação prática e aprofundamento**

Calcule lag por partição usando offset final e posição confirmada. Compare com idade real do evento e taxa de consumo.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-lag-em-producao"></a>

## Aula 21.31 — Lag em Produção

**Conceito e fundamento**

Eu monitoro lag por partição e grupo, junto com throughput, tempo de processamento, erros e rebalances. Lag isolado não basta: preciso entender se está crescendo continuamente ou apenas absorvendo um pico temporário.

**Aplicação prática e aprofundamento**

Investigue aumento de lag: taxa de entrada, tempo de handler, DB pool, erros e hot partition. Escolha correção pelo gargalo.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-retention"></a>

## Aula 21.32 — Retention

**Conceito e fundamento**

Kafka retém eventos por tempo ou tamanho, independentemente de terem sido consumidos. Isso diferencia Kafka de filas tradicionais e permite replay. O trade-off é uso de armazenamento.

**Aplicação prática e aprofundamento**

Defina retenção de tópico para janela de replay e disco disponível. Explique por que commit não determina exclusão física imediata.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-log-compaction"></a>

## Aula 21.33 — Log Compaction

**Conceito e fundamento**

Log compaction remove versões antigas de uma chave de forma assíncrona, preservando seu estado mais recente conforme a política. Duplicatas por chave podem coexistir antes da limpeza; registros com valor nulo, chamados tombstones, representam exclusão e também têm retenção configurada.

**Aplicação prática e aprofundamento**

Publique várias versões da mesma chave e tombstone em tópico compactado. Diferencie compactação eventual de histórico integral.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-replay"></a>

## Aula 21.34 — Replay

**Conceito e fundamento**

Replay significa reposicionar o consumidor em offsets anteriores e reprocessar eventos. Isso é útil para reconstrução de estado e correção de consumidores, mas exige processamento idempotente e cuidado com efeitos externos.

**Aplicação prática e aprofundamento**

Reprocesse tópico com grupo de replay isolado. Evite repetir cobrança ou e-mail sem controle de efeitos externos.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-dlq"></a>

## Aula 21.35 — DLQ

**Conceito e fundamento**

DLQ armazena mensagens que não puderam ser processadas após a política de retry. Ela evita bloquear indefinidamente o consumo, mas exige estratégia de inspeção, correção e reprocessamento. DLQ não deve virar depósito permanente de erros ignorados.

**Aplicação prática e aprofundamento**

Defina DLQ com contexto, causa e política de recuperação. Evite dados sensíveis e trate reprocessamento controlado.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-retry-com-kafka"></a>

## Aula 21.36 — Retry com Kafka

**Conceito e fundamento**

Retry pode ser imediato ou com atraso através de tópicos de retry, dependendo da arquitetura. Eu evito loop agressivo no mesmo evento porque isso bloqueia a partição e reduz throughput. Também considero idempotência e limite de tentativas.

**Aplicação prática e aprofundamento**

Compare retry bloqueante curto e tópicos de retry com atraso. Defina erros transitórios, limite e jitter.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-retry-topics-e-ordenacao"></a>

## Aula 21.37 — Retry Topics e Ordenação

**Conceito e fundamento**

Mover uma mensagem com falha para outro tópico pode permitir que mensagens seguintes avancem, quebrando a ordem de negócio por chave. Defino se o fluxo deve parar, tolerar reordenação ou usar controle de versão antes de escolher a estratégia de retry.

**Aplicação prática e aprofundamento**

Envie A1 para retry topic enquanto A2 prossegue. Explique quebra de ordem por entidade e alternativas.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-poison-pill"></a>

## Aula 21.38 — Poison Pill

**Conceito e fundamento**

Poison pill é uma mensagem que falha repetidamente, por exemplo por payload inválido. Sem tratamento, ela pode bloquear o progresso da partição. Estratégias incluem DLQ, tratamento específico de desserialização e limites de retry.

**Aplicação prática e aprofundamento**

Simule registro inválido que falha desserialização. Separe erro permanente de transitório e impeça bloqueio infinito da partição.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-schema-evolution"></a>

## Aula 21.39 — Schema Evolution

**Conceito e fundamento**

Eventos são contratos. Para evoluir schema, prefiro mudanças backward compatible, como adicionar campos opcionais. Formatos como Avro, Protobuf ou JSON Schema podem ser usados com registry para governar compatibilidade.

**Aplicação prática e aprofundamento**

Adicione campo opcional ao evento e teste consumidor antigo. Diferencie compatibilidade sintática e semântica.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-schema-registry"></a>

## Aula 21.40 — Schema Registry

**Conceito e fundamento**

Schema Registry centraliza schemas e regras de compatibilidade. Ele ajuda produtores e consumidores a evoluírem sem quebrar contratos, mas adiciona mais um componente operacional.

**Aplicação prática e aprofundamento**

Registre schema e valide produtor e consumidor em CI. Defina política de compatibilidade e disponibilidade do registry.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-compatibilidade-backward-forward-e-full"></a>

## Aula 21.41 — Compatibilidade Backward, Forward e Full

**Conceito e fundamento**

Backward permite ao leitor novo ler dados antigos; forward permite ao leitor antigo ler dados novos; full exige as duas direções. As regras dependem do formato e da configuração do registry, e compatibilidade estrutural não garante semântica de negócio preservada.

**Aplicação prática e aprofundamento**

Compare leitura de dados antigos por consumidor novo (backward), dados novos por consumidor antigo (forward) e ambas (full).

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-vs-rabbitmq"></a>

## Aula 21.42 — Kafka vs RabbitMQ

**Conceito e fundamento**

Kafka é orientado a log distribuído, retenção e alto throughput de eventos, com replay natural. RabbitMQ é tradicionalmente orientado a filas e roteamento de mensagens. A escolha depende do padrão: streaming e histórico favorecem Kafka; filas de trabalho e roteamento complexo podem favorecer RabbitMQ.

**Aplicação prática e aprofundamento**

Compare log com replay e filas de roteamento/ACK do RabbitMQ. Escolha por padrão de uso, operação e requisitos.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-vs-sqs"></a>

## Aula 21.43 — Kafka vs SQS

**Conceito e fundamento**

Kafka oferece log particionado, replay e controle detalhado de consumo. SQS é uma fila gerenciada com modelo operacional mais simples. Eu escolho Kafka quando preciso de streaming, múltiplos consumidores independentes, replay e alto throughput; SQS quando quero desacoplamento por fila com menor custo operacional.

**Aplicação prática e aprofundamento**

Compare Kafka com fila gerenciada SQS para tarefa assíncrona simples. Avalie retenção, grupos, replay e ordenação.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-vs-banco-de-dados"></a>

## Aula 21.44 — Kafka vs Banco de Dados

**Conceito e fundamento**

Kafka não substitui banco transacional. Ele é excelente como log de eventos e backbone de integração, enquanto banco relacional continua melhor para consultas transacionais e consistência de dados de negócio. Os dois frequentemente coexistem.

**Aplicação prática e aprofundamento**

Separe banco como fonte de invariantes transacionais e Kafka como log de eventos. Discuta quando compactação não substitui consulta relacional.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-e-outbox"></a>

## Aula 21.45 — Kafka e Outbox

**Conceito e fundamento**

Outbox é uma estratégia comum para publicar eventos no Kafka de forma consistente com uma transação de banco. A aplicação grava negócio e outbox na mesma transação e depois um publicador envia o evento ao Kafka.

**Aplicação prática e aprofundamento**

Grave outbox e use relay ou CDC para publicar. Teste falha entre commit local, envio e marcação de publicação.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-kafka-connect-e-kafka-streams"></a>

## Aula 21.46 — Kafka Connect e Kafka Streams

**Conceito e fundamento**

Kafka Connect integra fontes e destinos por conectores. Kafka Streams é uma biblioteca para processar fluxos em aplicações, com operações e estado particionado. Ambos reduzem trabalho de infraestrutura, mas exigem entender contratos, falhas e garantias de processamento.

**Aplicação prática e aprofundamento**

Compare conector de CDC com aplicação Kafka Streams para transformação stateful. Identifique responsabilidade e operação de cada ferramenta.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-e-spring"></a>

## Aula 21.47 — Kafka e Spring

**Conceito e fundamento**

No ecossistema Spring, `spring-kafka` fornece producer, consumer, listeners, configuração de serializers, error handling e integração com transactions. Mesmo usando abstrações do Spring, eu continuo entendendo partitions, offsets, rebalances e delivery semantics.

**Aplicação prática e aprofundamento**

Configure producer e consumer factories em Spring Kafka; defina serializers, erros e observabilidade por contrato.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafkalistener"></a>

## Aula 21.48 — @KafkaListener

**Conceito e fundamento**

`@KafkaListener` simplifica criação de consumers no Spring. Eu ainda configuro group id, concorrência, ack mode, error handler e desserialização de acordo com a necessidade do serviço.

**Aplicação prática e aprofundamento**

Implemente listener de evento com container factory e handler idempotente. Teste ACK, exceção e política de recuperação configurada.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-concorrencia-no-spring-kafka"></a>

## Aula 21.49 — Concorrência no Spring Kafka

**Conceito e fundamento**

A concorrência do listener permite múltiplos consumers dentro da mesma instância. O paralelismo efetivo continua limitado pelo número de partições. Aumentar threads acima do número de partições não aumenta throughput do grupo.

**Aplicação prática e aprofundamento**

Ajuste concurrency do listener conforme partições e réplicas. Garanta que beans singleton usados no processamento sejam thread-safe.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-particoes-e-escalabilidade"></a>

## Aula 21.50 — Partições e Escalabilidade

**Conceito e fundamento**

Número de partições define o teto de paralelismo de consumo dentro de um consumer group. Mais partições aumentam paralelismo potencial, mas também aumentam metadados, arquivos, custo de rebalance e complexidade operacional.

**Aplicação prática e aprofundamento**

Planeje número de partições por vazão, paralelismo e distribuição. Discuta custo de rebalance e mudança de roteamento.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-hot-partition"></a>

## Aula 21.51 — Hot Partition

**Conceito e fundamento**

Hot partition ocorre quando uma ou poucas partições recebem volume muito maior, normalmente por distribuição desigual de keys. Isso limita throughput mesmo com muitos consumidores. Eu reviso estratégia de chave e distribuição de carga.

**Aplicação prática e aprofundamento**

Identifique uma chave muito frequente concentrando eventos. Avalie particionamento alternativo sem violar ordenação necessária.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-batching"></a>

## Aula 21.52 — Batching

**Conceito e fundamento**

Producer batching agrupa registros para melhorar throughput e reduzir overhead de rede. O trade-off é introduzir pequena latência adicional enquanto o batch é formado. Compressão também pode reduzir rede ao custo de CPU.

**Aplicação prática e aprofundamento**

Compare lote do produtor e compressão para throughput/latência. No consumidor, limite lote à capacidade e tempo de processamento.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-backpressure-no-consumidor"></a>

## Aula 21.53 — Backpressure no Consumidor

**Conceito e fundamento**

Se o processamento downstream é mais lento que o consumo, o lag cresce. Eu controlo concorrência, pausas de partição, capacidade de dependências e throughput de processamento em vez de simplesmente aumentar consumers sem analisar o gargalo.

**Aplicação prática e aprofundamento**

Use pausa/retomada conforme cliente e processamento limitado. Preserve poll e coordenação do grupo, evitando fila local ilimitada.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-observabilidade-kafka"></a>

## Aula 21.54 — Observabilidade Kafka

**Conceito e fundamento**

Em produção, monitoro lag, throughput, taxa de erro, rebalances, tempo de processamento, utilização de disco, estado de replicas e latência de produce/fetch. Para consumidores, lag por partição é uma das métricas mais importantes.

**Aplicação prática e aprofundamento**

Defina métricas de lag, ISR, throughput, erros, latência e rebalance. Correlacione com traces de handlers Java.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-falha-de-broker"></a>

## Aula 21.55 — Falha de Broker

**Conceito e fundamento**

Quando um broker falha, partições com replicas adequadas podem eleger novos leaders e continuar operando. A disponibilidade depende de replication factor, ISR e configurações de durabilidade.

**Aplicação prática e aprofundamento**

Simule falha de broker em ambiente de teste. Observe eleição, ISR, disponibilidade de escrita e comportamento do produtor.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-e-ordenacao-por-entidade"></a>

## Aula 21.56 — Kafka e Ordenação por Entidade

**Conceito e fundamento**

Uma chave estável ajuda a manter eventos da entidade na mesma partição, preservando a ordem do log. A aplicação deve manter essa ordem no processamento; execução paralela, tópicos de retry e mudanças no particionamento podem alterar a sequência observada.

**Aplicação prática e aprofundamento**

Use chave de agregado e versão do evento para detectar duplicata ou sequência inesperada. Avalie retries que quebram ordem.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-kafka-e-transacao-com-banco"></a>

## Aula 21.57 — Kafka e Transação com Banco

**Conceito e fundamento**

Não existe uma transação ACID simples envolvendo Kafka e banco relacional de forma genérica. Para consistência entre os dois, eu normalmente uso Outbox ou desenho idempotente, em vez de depender de transação distribuída.

**Aplicação prática e aprofundamento**

Simule commit JDBC bem-sucedido e falha no commit Kafka. Projete inbox/outbox para evitar efeitos duplicados sem transação distribuída implícita.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="kafka-resposta-completa-de-entrevista-kafka"></a>

## Aula 21.58 — Resumo de Entrevista

**Conceito e fundamento**

Kafka organiza eventos em tópicos particionados com retenção e offsets. Projeto chaves, replicação e consumo considerando ordenação, paralelismo e durabilidade. Controlo commits, duplicidade, retries e lag; garantias transacionais do Kafka não tornam efeitos em bancos e APIs automaticamente atômicos.

**Aplicação prática e aprofundamento**

Defenda Kafka para eventos de pedido com partições, grupos, ACK, idempotência, retries e observabilidade. Explique limites de garantias de entrega.

[↑ Sumário do tópico](#kafka-kafka-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-sumario"></a>

# 22. Spring Cloud

**9 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [22.01 — Visão Geral](#spring-spring-cloud-importante)
- [22.02 — Configuração Distribuída](#spring-spring-cloud-configuracao-distribuida)
- [22.03 — Service Discovery](#spring-spring-cloud-service-discovery)
- [22.04 — Spring Cloud Gateway](#spring-spring-cloud-cuidado)
- [22.05 — OpenFeign](#spring-spring-cloud-openfeign)
- [22.06 — Resiliência: Timeout, Retry, Circuit Breaker e Bulkhead](#spring-spring-cloud-4-bulkhead)
- [22.07 — Spring Cloud Stream](#spring-spring-cloud-trade-off)
- [22.08 — Observabilidade Distribuída](#spring-spring-cloud-observabilidade-distribuida)
- [22.09 — Resumo de Entrevista](#spring-spring-cloud-resposta-completa-de-entrevista)

---

<a id="spring-spring-cloud-importante"></a>

## Aula 22.01 — Visão Geral

**Conceito e fundamento**

Spring Cloud complementa Spring Boot com padrões e integrações para sistemas distribuídos, como configuração centralizada, discovery, gateway, load balancing, clients declarativos, resiliência e mensageria.

**Aplicação prática e aprofundamento**

Mapeie quais problemas distribuídos exigem Spring Cloud e quais já são resolvidos por Kubernetes/AWS. Alinhe versões por BOM compatível.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-configuracao-distribuida"></a>

## Aula 22.02 — Configuração Distribuída

**Conceito e fundamento**

Config Server centraliza propriedades de múltiplos serviços. É útil para consistência e versionamento, mas passa a ser parte crítica da infraestrutura e precisa de alta disponibilidade e segurança.

**Aplicação prática e aprofundamento**

Externalize propriedades de serviços, valide e versione mudanças. Defina fallback ou falha de startup quando configuração estiver indisponível.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-service-discovery"></a>

## Aula 22.03 — Service Discovery

**Conceito e fundamento**

Service discovery permite localizar instâncias dinamicamente. Em Kubernetes, avalio primeiro os mecanismos nativos antes de adicionar registry dedicado.

**Aplicação prática e aprofundamento**

Compare descoberta por registro Spring e DNS de Kubernetes. Avalie cache, health e necessidade real de componente adicional.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-cuidado"></a>

## Aula 22.04 — Spring Cloud Gateway

**Conceito e fundamento**

Gateway centraliza preocupações de borda, como roteamento, filtros e políticas transversais. Evito colocar regra de negócio nele.

**Aplicação prática e aprofundamento**

Configure rota de gateway e filtros de autenticação, limites e correlation ID. Mantenha regras de domínio nos serviços.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-openfeign"></a>

## Aula 22.05 — OpenFeign

**Conceito e fundamento**

OpenFeign simplifica o client HTTP, mas não remove propriedades de rede. Continuo configurando timeout, tratamento de erro, resiliência e observabilidade.

**Aplicação prática e aprofundamento**

Modele cliente declarativo para estoque; configure timeouts e tratamento de erros. Compare OpenFeign com outros clientes HTTP suportados.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-4-bulkhead"></a>

## Aula 22.06 — Resiliência: Timeout, Retry, Circuit Breaker e Bulkhead

**Conceito e fundamento**

Em chamadas remotas combino timeout, circuit breaker e, quando faz sentido, retry com backoff e jitter. Retry precisa respeitar idempotência. Bulkhead impede que uma dependência degradada consuma todos os recursos locais.

**Aplicação prática e aprofundamento**

Combine timeout, retry, breaker e bulkhead com ordem e budget explícitos. Teste dependência lenta e evite amplificação de carga.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-trade-off"></a>

## Aula 22.07 — Spring Cloud Stream

**Conceito e fundamento**

Spring Cloud Stream facilita integração com mensageria, mas não elimina a necessidade de conhecer o broker. Com Kafka, ainda preciso entender partições, consumer groups, offsets e semântica de entrega.

**Aplicação prática e aprofundamento**

Modele função consumidora e binding de mensageria. Identifique o que binder abstrai e o que depende do broker escolhido.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-observabilidade-distribuida"></a>

## Aula 22.08 — Observabilidade Distribuída

**Conceito e fundamento**

Em sistemas distribuídos, métricas isoladas não bastam. Correlaciono logs, métricas e traces para localizar onde latência ou erro foi introduzido na cadeia.

**Aplicação prática e aprofundamento**

Propague contexto e métricas por gateway, chamadas HTTP e mensagens. Defina amostragem, cardinalidade e correlação.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="spring-spring-cloud-resposta-completa-de-entrevista"></a>

## Aula 22.09 — Resumo de Entrevista

**Conceito e fundamento**

Spring Cloud integra configuração, descoberta, gateway, comunicação e resiliência para sistemas distribuídos. Essas abstrações não eliminam falhas de rede nem garantem consistência. Evito duplicar capacidades já oferecidas pela plataforma e acompanho o comportamento da cadeia com observabilidade.

**Aplicação prática e aprofundamento**

Defenda uso seletivo de Spring Cloud num ambiente AWS/Kubernetes. Explique compatibilidade, configuração, comunicação e resiliência.

[↑ Sumário do tópico](#spring-spring-cloud-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-sumario"></a>

# 23. Docker e Kubernetes

**21 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [23.01 — Visão Geral](#containers-kubernetes-visao-geral)
- [23.02 — Imagem vs Container vs Máquina Virtual](#containers-kubernetes-imagem-vs-container-vs-maquina-virtual)
- [23.03 — Dockerfile, Layers e Build Context](#containers-kubernetes-dockerfile-layers-e-build-context)
- [23.04 — Multi-stage Build e Runtime Java](#containers-kubernetes-multi-stage-build-e-runtime-java)
- [23.05 — Tags e Digests](#containers-kubernetes-tags-e-digests)
- [23.06 — Volumes e Persistência](#containers-kubernetes-volumes-e-persistencia)
- [23.07 — Docker Compose](#containers-kubernetes-docker-compose)
- [23.08 — Cluster, Node e Control Plane](#containers-kubernetes-cluster-node-e-control-plane)
- [23.09 — Pod](#containers-kubernetes-pod)
- [23.10 — Deployment e ReplicaSet](#containers-kubernetes-deployment-e-replicaset)
- [23.11 — Service, DNS e Entrada de Tráfego](#containers-kubernetes-service-dns-e-entrada-de-trafego)
- [23.12 — ConfigMap e Secret](#containers-kubernetes-configmap-e-secret)
- [23.13 — Requests, Limits e OOMKilled](#containers-kubernetes-requests-limits-e-oomkilled)
- [23.14 — Heap Java Dentro do Container](#containers-kubernetes-heap-java-dentro-do-container)
- [23.15 — Startup, Readiness e Liveness Probes](#containers-kubernetes-startup-readiness-e-liveness-probes)
- [23.16 — Graceful Shutdown](#containers-kubernetes-graceful-shutdown)
- [23.17 — HPA e Autoscaling](#containers-kubernetes-hpa-e-autoscaling)
- [23.18 — StatefulSet, Job e CronJob](#containers-kubernetes-statefulset-job-e-cronjob)
- [23.19 — RBAC e NetworkPolicy](#containers-kubernetes-rbac-e-networkpolicy)
- [23.20 — Diagnóstico de Pods](#containers-kubernetes-diagnostico-de-pods)
- [23.21 — Resumo de Entrevista](#containers-kubernetes-resumo-de-entrevista)

---

<a id="containers-kubernetes-visao-geral"></a>

## Aula 23.01 — Visão Geral

**Conceito e fundamento**

Containers empacotam aplicação e dependências em um ambiente de execução isolado. Kubernetes coordena esses workloads declarativamente; nenhum dos dois elimina a necessidade de tratar persistência, encerramento, capacidade e falhas na aplicação.

**Aplicação prática e aprofundamento**

Empacote API Java em imagem e descreva deploy com Kubernetes. Identifique limites entre build, runtime, orquestração e banco.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-imagem-vs-container-vs-maquina-virtual"></a>

## Aula 23.02 — Imagem vs Container vs Máquina Virtual

**Conceito e fundamento**

Imagem é o pacote de camadas e configuração; container é sua execução isolada, compartilhando o kernel do host. Máquina virtual normalmente possui seu próprio sistema operacional convidado, com outra relação entre isolamento e custo.

**Aplicação prática e aprofundamento**

Compare imagem imutável, container em execução e VM com kernel próprio. Explique isolamento e compartilhamento do kernel.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-dockerfile-layers-e-build-context"></a>

## Aula 23.03 — Dockerfile, Layers e Build Context

**Conceito e fundamento**

Dockerfile descreve como construir uma imagem. A ordem das etapas influencia reaproveitamento de cache; mantenho o contexto pequeno e não copio segredos para camadas, pois removê-los depois pode deixá-los no histórico da imagem.

**Aplicação prática e aprofundamento**

Crie Dockerfile que copia dependências antes do código quando possível; use .dockerignore e observe cache de layers.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-multi-stage-build-e-runtime-java"></a>

## Aula 23.04 — Multi-stage Build e Runtime Java

**Conceito e fundamento**

Separo compilação e execução para levar à imagem final apenas o necessário. Uso runtime compatível com o JAR e executo com usuário sem privilégios quando possível, reduzindo tamanho e permissões do processo.

**Aplicação prática e aprofundamento**

Compile JAR em estágio de build e copie para runtime mínimo adequado. Execute como usuário não root e compare tamanho e superfície de ataque.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-tags-e-digests"></a>

## Aula 23.05 — Tags e Digests

**Conceito e fundamento**

Tags podem apontar para imagens diferentes ao longo do tempo. Digest identifica o conteúdo da imagem e permite fixar exatamente o artefato executado; associá-lo ao commit facilita auditoria e rollback.

**Aplicação prática e aprofundamento**

Compare tag mutável com digest de imagem. Defina promoção de mesma imagem entre ambientes sem reconstrução.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-volumes-e-persistencia"></a>

## Aula 23.06 — Volumes e Persistência

**Conceito e fundamento**

Dados gravados apenas na camada gravável do container podem desaparecer com sua substituição. Uso volumes ou serviços externos para estado durável, com estratégia explícita de backup e recuperação.

**Aplicação prática e aprofundamento**

Grave arquivo na camada efêmera e em volume de teste; recrie container e observe persistência. Não confunda volume com backup.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-docker-compose"></a>

## Aula 23.07 — Docker Compose

**Conceito e fundamento**

Compose descreve vários serviços, redes e volumes para executar ambientes com múltiplos containers. É útil no desenvolvimento e em cenários compatíveis, mas não fornece sozinho as mesmas capacidades de um orquestrador distribuído.

**Aplicação prática e aprofundamento**

Suba API e banco com Compose para integração local. Configure rede, health e volumes; não trate Compose como orquestrador de produção.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-cluster-node-e-control-plane"></a>

## Aula 23.08 — Cluster, Node e Control Plane

**Conceito e fundamento**

O cluster reúne o plano de controle e os nós que executam workloads. Kubernetes compara estado desejado e observado para reconciliar recursos; disponibilidade exige também planejar falhas de nós, zonas e dependências.

**Aplicação prática e aprofundamento**

Desenhe API server, scheduler, controllers e nodes. Diferencie decisões do control plane de execução do workload.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-pod"></a>

## Aula 23.09 — Pod

**Conceito e fundamento**

Pod é a menor unidade de implantação do Kubernetes e pode conter containers que compartilham rede e volumes. Pods são substituíveis; seu endereço e armazenamento temporário não devem ser tratados como identidade durável da aplicação.

**Aplicação prática e aprofundamento**

Crie pod com container Java e sidecar apenas se necessário. Explique rede compartilhada e ciclo de vida efêmero.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-deployment-e-replicaset"></a>

## Aula 23.10 — Deployment e ReplicaSet

**Conceito e fundamento**

Deployment declara versões e quantidade desejada de réplicas e gerencia rollout por ReplicaSets. Ter réplicas não garante alta disponibilidade se todas dependem do mesmo ponto de falha ou não estão distribuídas adequadamente.

**Aplicação prática e aprofundamento**

Configure Deployment com três réplicas e observe ReplicaSets durante rolling update. Defina capacidade adicional e disponibilidade.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-service-dns-e-entrada-de-trafego"></a>

## Aula 23.11 — Service, DNS e Entrada de Tráfego

**Conceito e fundamento**

Service oferece um destino estável para alcançar Pods selecionados e pode ser descoberto por DNS. A entrada externa depende de recursos e controladores apropriados, como LoadBalancer, Ingress ou Gateway API.

**Aplicação prática e aprofundamento**

Exponha API com Service e DNS interno; escolha mecanismo de entrada conforme cluster. Diferencie ClusterIP, load balancer e ingress/gateway.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-configmap-e-secret"></a>

## Aula 23.12 — ConfigMap e Secret

**Conceito e fundamento**

ConfigMap armazena configuração não sensível; Secret é destinado a dados sensíveis. Codificação base64 não é criptografia: controlo RBAC, proteção em repouso e acesso dos workloads, sem colocar credenciais em imagens ou repositórios.

**Aplicação prática e aprofundamento**

Injete configuração por ConfigMap e segredo por mecanismo apropriado. Explique que codificação base64 não é criptografia.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-requests-limits-e-oomkilled"></a>

## Aula 23.13 — Requests, Limits e OOMKilled

**Conceito e fundamento**

Requests orientam o agendamento; limits restringem uso de recursos. CPU pode sofrer throttling, enquanto ultrapassar memória pode encerrar o container; `OOMKilled` pelo sistema não é a mesma coisa que uma exceção `OutOfMemoryError` lançada pela JVM.

**Aplicação prática e aprofundamento**

Defina requests e limits de CPU/memória; simule limite de memória em teste. Diferencie OOMKilled pelo ambiente de OutOfMemoryError Java.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-heap-java-dentro-do-container"></a>

## Aula 23.14 — Heap Java Dentro do Container

**Conceito e fundamento**

O consumo total inclui heap, Metaspace, stacks, buffers diretos e outras áreas nativas. Deixo margem além de `-Xmx` e observo o limite do container; aumentar a heap sem essa análise pode provocar encerramento por falta de memória.

**Aplicação prática e aprofundamento**

Calcule orçamento de heap, stacks, metaspace e buffers dentro do limite. Observe memória real e configurações de JVM no container.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-startup-readiness-e-liveness-probes"></a>

## Aula 23.15 — Startup, Readiness e Liveness Probes

**Conceito e fundamento**

Startup probe permite completar a inicialização antes das demais verificações. Readiness controla se o Pod recebe tráfego; liveness pode reiniciar o container. Uma dependência temporariamente indisponível não deve, por padrão, provocar reinícios em massa por liveness. [Referência](https://kubernetes.io/docs/concepts/workloads/pods/probes/)

**Aplicação prática e aprofundamento**

Configure startup para inicialização lenta, readiness para tráfego e liveness para travamento. Evite reinício por dependência externa temporariamente indisponível.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-graceful-shutdown"></a>

## Aula 23.16 — Graceful Shutdown

**Conceito e fundamento**

No encerramento, a aplicação deve parar de receber novos trabalhos, concluir ou interromper com segurança os atuais e liberar recursos. Alinho o prazo de término do Kubernetes com HTTP, consumidores e tarefas em execução para reduzir perdas durante rollouts.

**Aplicação prática e aprofundamento**

Envie SIGTERM em teste; pare admissão, drene requisições e feche recursos antes do grace period. Verifique operações em andamento.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-hpa-e-autoscaling"></a>

## Aula 23.17 — HPA e Autoscaling

**Conceito e fundamento**

HPA ajusta réplicas com base em métricas configuradas. Escalar Pods não aumenta automaticamente conexões de banco ou capacidade do broker; escolho sinais úteis, requests adequados e limites coerentes com as dependências.

**Aplicação prática e aprofundamento**

Configure HPA por métrica apropriada e requests coerentes; simule pico e observe atraso de escalonamento e limites do banco.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-statefulset-job-e-cronjob"></a>

## Aula 23.18 — StatefulSet, Job e CronJob

**Conceito e fundamento**

StatefulSet atende workloads que precisam de identidade estável e associação com volumes. Job executa trabalho até sua conclusão; CronJob agenda execuções. Mesmo com agendamento, desenho tarefas idempotentes para tolerar falhas e reexecuções.

**Aplicação prática e aprofundamento**

Escolha StatefulSet para identidade estável, Job para tarefa finita e CronJob para periodicidade. Discuta idempotência de jobs.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-rbac-e-networkpolicy"></a>

## Aula 23.19 — RBAC e NetworkPolicy

**Conceito e fundamento**

RBAC limita ações sobre a API do Kubernetes. NetworkPolicy restringe tráfego entre workloads quando o plugin de rede oferece suporte; uso ambos com permissões mínimas e separação de responsabilidades.

**Aplicação prática e aprofundamento**

Restrinja service account por RBAC e tráfego por NetworkPolicy suportada. Separe autorização Kubernetes e autorização da aplicação.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-diagnostico-de-pods"></a>

## Aula 23.20 — Diagnóstico de Pods

**Conceito e fundamento**

Começo por eventos, estado e motivo de término, depois logs, probes, recursos e conectividade. `CrashLoopBackOff` indica reinícios repetidos; não explica sozinho a causa, que pode estar na aplicação, configuração, permissões ou dependências.

**Aplicação prática e aprofundamento**

Investigue pod Pending, CrashLoopBackOff ou OOMKilled usando describe, events e logs --previous. Verifique rollout e recursos.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="containers-kubernetes-resumo-de-entrevista"></a>

## Aula 23.21 — Resumo de Entrevista

**Conceito e fundamento**

Empacoto Java em imagens reproduzíveis e configuro recursos, probes e encerramento coerentes. Em Kubernetes, separo execução, rede, configuração e persistência, investigando falhas por evidências antes de aumentar réplicas ou memória.

**Aplicação prática e aprofundamento**

Desenhe deploy Java com imagem imutável, probes, recursos, escala e shutdown. Explique diagnóstico de falha e limites da orquestração.

[↑ Sumário do tópico](#containers-kubernetes-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-aws-sumario"></a>

# 24. AWS

**78 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [24.01 — Visão Geral — AWS](#aws-visao-geral-aws)
- [24.02 — Região e Availability Zone](#aws-regiao-e-availability-zone)
- [24.03 — Alta Disponibilidade Multi-AZ](#aws-alta-disponibilidade-multi-az)
- [24.04 — Multi-Region](#aws-multi-region)
- [24.05 — Shared Responsibility Model](#aws-shared-responsibility-model)
- [24.06 — IAM](#aws-iam)
- [24.07 — IAM User vs Role](#aws-iam-user-vs-role)
- [24.08 — IAM Policy](#aws-iam-policy)
- [24.09 — Identity-based vs Resource-based Policy](#aws-identity-based-vs-resource-based-policy)
- [24.10 — STS e AssumeRole](#aws-sts-e-assumerole)
- [24.11 — VPC](#aws-vpc)
- [24.12 — Subnet Pública vs Privada](#aws-subnet-publica-vs-privada)
- [24.13 — Internet Gateway](#aws-internet-gateway)
- [24.14 — NAT Gateway](#aws-nat-gateway)
- [24.15 — Security Group vs NACL](#aws-security-group-vs-nacl)
- [24.16 — Route Table](#aws-route-table)
- [24.17 — VPC Endpoint](#aws-vpc-endpoint)
- [24.18 — EC2](#aws-ec2)
- [24.19 — Auto Scaling Group](#aws-auto-scaling-group)
- [24.20 — ALB vs NLB](#aws-alb-vs-nlb)
- [24.21 — EBS](#aws-ebs)
- [24.22 — EFS](#aws-efs)
- [24.23 — S3](#aws-s3)
- [24.24 — Consistência do S3](#aws-aws-consistencia-do-s3)
- [24.25 — S3 Versioning](#aws-s3-versioning)
- [24.26 — S3 Lifecycle](#aws-s3-lifecycle)
- [24.27 — S3 Presigned URL](#aws-s3-presigned-url)
- [24.28 — CloudFront](#aws-cloudfront)
- [24.29 — Route 53](#aws-route-53)
- [24.30 — RDS](#aws-rds)
- [24.31 — RDS Multi-AZ: Instância vs Cluster](#aws-rds-multi-az)
- [24.32 — RDS Read Replica](#aws-rds-read-replica)
- [24.33 — Aurora](#aws-aurora)
- [24.34 — DynamoDB](#aws-dynamodb)
- [24.35 — DynamoDB Partition Key](#aws-dynamodb-partition-key)
- [24.36 — DynamoDB Sort Key](#aws-dynamodb-sort-key)
- [24.37 — DynamoDB GSI e LSI](#aws-dynamodb-gsi-e-lsi)
- [24.38 — DynamoDB Consistency](#aws-dynamodb-consistency)
- [24.39 — DynamoDB On-Demand vs Provisioned](#aws-dynamodb-on-demand-vs-provisioned)
- [24.40 — ElastiCache](#aws-elasticache)
- [24.41 — Lambda](#aws-lambda)
- [24.42 — Lambda Cold Start](#aws-lambda-cold-start)
- [24.43 — Lambda SnapStart](#aws-aws-lambda-snapstart)
- [24.44 — Lambda Concurrency](#aws-lambda-concurrency)
- [24.45 — Lambda Idempotência](#aws-lambda-idempotencia)
- [24.46 — ECS](#aws-ecs)
- [24.47 — ECS Service vs Task](#aws-ecs-service-vs-task)
- [24.48 — Fargate](#aws-fargate)
- [24.49 — EKS](#aws-eks)
- [24.50 — ECS vs EKS](#aws-ecs-vs-eks)
- [24.51 — ECS vs Lambda](#aws-ecs-vs-lambda)
- [24.52 — API Gateway](#aws-api-gateway)
- [24.53 — API Gateway vs ALB](#aws-api-gateway-vs-alb)
- [24.54 — SQS](#aws-sqs)
- [24.55 — SQS Standard vs FIFO](#aws-sqs-standard-vs-fifo)
- [24.56 — SQS Visibility Timeout](#aws-sqs-visibility-timeout)
- [24.57 — SQS DLQ](#aws-sqs-dlq)
- [24.58 — SQS Long Polling](#aws-sqs-long-polling)
- [24.59 — SNS](#aws-sns)
- [24.60 — SNS + SQS](#aws-sns-sqs)
- [24.61 — EventBridge](#aws-eventbridge)
- [24.62 — SNS vs EventBridge](#aws-sns-vs-eventbridge)
- [24.63 — SQS vs Kafka](#aws-sqs-vs-kafka)
- [24.64 — Amazon MSK](#aws-aws-amazon-msk)
- [24.65 — CloudWatch](#aws-cloudwatch)
- [24.66 — CloudTrail](#aws-cloudtrail)
- [24.67 — KMS](#aws-kms)
- [24.68 — Secrets Manager vs Parameter Store](#aws-secrets-manager-vs-parameter-store)
- [24.69 — WAF](#aws-waf)
- [24.70 — CloudFormation](#aws-cloudformation)
- [24.71 — AWS CDK](#aws-aws-cdk)
- [24.72 — Infrastructure as Code](#aws-infrastructure-as-code)
- [24.73 — RTO e RPO](#aws-rto-e-rpo)
- [24.74 — Disaster Recovery](#aws-disaster-recovery)
- [24.75 — Well-Architected Framework](#aws-well-architected-framework)
- [24.76 — Cost Optimization](#aws-cost-optimization)
- [24.77 — NAT Gateway Cost](#aws-nat-gateway-cost)
- [24.78 — Resumo de Entrevista](#aws-resposta-completa-de-entrevista-aws)

---

<a id="aws-visao-geral-aws"></a>

## Aula 24.01 — Visão Geral — AWS

**Conceito e fundamento**

Em entrevistas eu organizo AWS em cinco blocos: compute, networking, storage/database, integração assíncrona e segurança/observabilidade. O ponto principal não é decorar serviços, mas saber escolher entre alternativas considerando disponibilidade, escalabilidade, segurança, custo e operação.

**Aplicação prática e aprofundamento**

Desenhe backend Java de pedidos na AWS, identificando rede, computação, banco, mensageria, segurança e observabilidade. Justifique serviços gerenciados.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-regiao-e-availability-zone"></a>

## Aula 24.02 — Região e Availability Zone

**Conceito e fundamento**

Uma Region é uma área geográfica da AWS composta por múltiplas Availability Zones. AZs são locais isolados dentro da mesma região, com conectividade de baixa latência entre si. Para alta disponibilidade regional, normalmente distribuo recursos por mais de uma AZ.

**Aplicação prática e aprofundamento**

Escolha região por latência, requisitos de dados e disponibilidade dos serviços; distribua instâncias por zonas distintas.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-alta-disponibilidade-multi-az"></a>

## Aula 24.03 — Alta Disponibilidade Multi-AZ

**Conceito e fundamento**

Multi-AZ reduz impacto da falha de uma zona. Em aplicações web, isso normalmente significa múltiplas instâncias distribuídas entre AZs, balanceador e dependências também redundantes. Não adianta colocar a aplicação em duas AZs se banco ou outro componente crítico continua como ponto único de falha.

**Aplicação prática e aprofundamento**

Projete ALB e réplicas em duas AZs com banco resiliente. Calcule capacidade remanescente após perda de uma zona.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-multi-region"></a>

## Aula 24.04 — Multi-Region

**Conceito e fundamento**

Multi-Region é usado quando requisitos de disponibilidade, disaster recovery, latência global ou residência de dados justificam operar em mais de uma região. O custo e a complexidade aumentam porque preciso tratar replicação, roteamento, consistência e failover entre regiões.

**Aplicação prática e aprofundamento**

Compare ativo-passivo e ativo-ativo entre regiões. Defina replicação, failover, consistência, RTO e RPO.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-shared-responsibility-model"></a>

## Aula 24.05 — Shared Responsibility Model

**Conceito e fundamento**

No modelo de responsabilidade compartilhada, a AWS é responsável pela segurança da nuvem, como datacenters, hardware e infraestrutura física; o cliente é responsável pela segurança na nuvem, como IAM, configuração de rede, dados, patches conforme o serviço e controles da aplicação.

**Aplicação prática e aprofundamento**

Classifique responsabilidades de patching, dados, IAM e configuração em EC2 versus serviços gerenciados. Não transfira segurança integralmente à AWS.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-iam"></a>

## Aula 24.06 — IAM

**Conceito e fundamento**

IAM controla autenticação e autorização dentro da AWS. Eu trabalho com users, roles e policies, sempre seguindo least privilege: conceder apenas as permissões necessárias, pelo menor tempo e escopo possíveis.

**Aplicação prática e aprofundamento**

Modele identidade do pipeline e da aplicação com permissões mínimas. Separe autenticação, políticas e auditoria.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-iam-user-vs-role"></a>

## Aula 24.07 — IAM User vs Role

**Conceito e fundamento**

IAM User representa uma identidade persistente. IAM Role é uma identidade assumível, normalmente temporária, usada por aplicações, serviços AWS ou usuários federados. Para workloads em EC2, ECS ou Lambda, prefiro roles em vez de access keys estáticas.

**Aplicação prática e aprofundamento**

Compare usuário humano com role assumida por serviço Java. Prefira credenciais temporárias e federação quando aplicável.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-iam-policy"></a>

## Aula 24.08 — IAM Policy

**Conceito e fundamento**

IAM Policy define permissões com elementos como `Effect`, `Action`, `Resource` e condições. A autorização efetiva resulta da combinação de policies aplicáveis, lembrando que um `Deny` explícito prevalece sobre `Allow`.

**Aplicação prática e aprofundamento**

Crie política de acesso somente a prefixo específico do S3, diferenciando ações, recursos e condições. Avalie explicit deny.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-identity-based-vs-resource-based-policy"></a>

## Aula 24.09 — Identity-based vs Resource-based Policy

**Conceito e fundamento**

Identity-based policy é anexada a user, group ou role. Resource-based policy é anexada ao próprio recurso, como bucket S3 ou fila SQS. Resource policies são especialmente úteis em acesso cross-account.

**Aplicação prática e aprofundamento**

Compare política associada à role e bucket policy. Analise acesso entre contas e outras restrições aplicáveis.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sts-e-assumerole"></a>

## Aula 24.10 — STS e AssumeRole

**Conceito e fundamento**

AWS STS emite credenciais temporárias. `AssumeRole` permite que uma identidade assuma uma role e receba permissões temporárias. Isso é importante para acesso cross-account e para evitar distribuição de credenciais permanentes.

**Aplicação prática e aprofundamento**

Desenhe STS AssumeRole para acesso temporário entre contas; valide trust policy, permissões, expiração e renovação.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-vpc"></a>

## Aula 24.11 — VPC

**Conceito e fundamento**

VPC é a rede virtual isolada da AWS. Dentro dela defino CIDR, subnets, route tables, gateways e security groups. Eu normalmente separo recursos públicos e privados conforme a necessidade de exposição.

**Aplicação prática e aprofundamento**

Modele CIDR e subnets para ALB, serviços Java e banco. Evite sobreposição e considere conectividade futura.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-subnet-publica-vs-privada"></a>

## Aula 24.12 — Subnet Pública vs Privada

**Conceito e fundamento**

Uma subnet é pública quando sua tabela de rotas oferece caminho direto para um Internet Gateway. Para uma instância IPv4 acessar a internet por esse caminho, também precisa de endereço público e regras compatíveis. Subnets privadas não têm essa rota direta.

**Aplicação prática e aprofundamento**

Distinga subnet com rota para Internet Gateway e subnet sem essa rota direta. Explique por que rota pública não basta para tornar recurso acessível.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-internet-gateway"></a>

## Aula 24.13 — Internet Gateway

**Conceito e fundamento**

Internet Gateway conecta uma VPC à internet. Para uma instância ter acesso público, além do IGW é necessário roteamento adequado, endereço público ou equivalente e regras de segurança compatíveis.

**Aplicação prática e aprofundamento**

Identifique rota padrão para IGW e requisitos de endereço público para acesso IPv4. Não exponha banco à internet.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-nat-gateway"></a>

## Aula 24.14 — NAT Gateway

**Conceito e fundamento**

NAT Gateway permite que recursos em subnets privadas iniciem conexões para a internet sem aceitar conexões de entrada iniciadas externamente. É comum para updates ou chamadas externas, mas possui custo relevante, principalmente por volume processado.

**Aplicação prática e aprofundamento**

Modele saída IPv4 de workloads privados via NAT Gateway. Avalie falha zonal, custo por dados e alternativas por endpoint.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-security-group-vs-nacl"></a>

## Aula 24.15 — Security Group vs NACL

**Conceito e fundamento**

Security Group é stateful e atua no nível da interface de rede ou recurso. NACL é stateless e atua no nível da subnet. Em geral, Security Groups são o principal mecanismo de controle entre workloads; NACLs adicionam uma camada de controle mais ampla.

**Aplicação prática e aprofundamento**

Compare Security Group stateful e NACL stateless. Trace fluxo ALB → aplicação → RDS, inclusive retorno.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-route-table"></a>

## Aula 24.16 — Route Table

**Conceito e fundamento**

Route Table define para onde o tráfego de uma subnet deve ser encaminhado. Exemplos são rota local da VPC, Internet Gateway, NAT Gateway, Transit Gateway ou Peering. Problemas de conectividade frequentemente começam pela análise das rotas.

**Aplicação prática e aprofundamento**

Associe route tables às subnets e identifique caminho para rede local, internet e endpoints. Investigue rotas conflitantes por prefixo.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-vpc-endpoint"></a>

## Aula 24.17 — VPC Endpoint

**Conceito e fundamento**

VPC Endpoint permite acessar determinados serviços AWS sem passar pela internet pública. Isso melhora a postura de segurança e pode reduzir dependência de NAT para alguns acessos. Existem endpoints do tipo Gateway e Interface, dependendo do serviço.

**Aplicação prática e aprofundamento**

Compare gateway endpoint para S3/DynamoDB e interface endpoint via PrivateLink. Avalie DNS, policy, disponibilidade e custo.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-ec2"></a>

## Aula 24.18 — EC2

**Conceito e fundamento**

EC2 fornece máquinas virtuais sob demanda. Em entrevista, eu considero tipo de instância, AMI, storage, networking, autoscaling e estratégia de substituição. Para aplicações stateless, prefiro tratar instâncias como descartáveis e automatizar bootstrap e deploy.

**Aplicação prática e aprofundamento**

Dimensione instância EC2 para carga Java e compare operação própria com computação gerenciada. Considere patching e métricas.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-auto-scaling-group"></a>

## Aula 24.19 — Auto Scaling Group

**Conceito e fundamento**

Auto Scaling Group mantém uma quantidade desejada de instâncias e pode ajustar capacidade conforme métricas. Ele também substitui instâncias não saudáveis. Normalmente combino ASG com Load Balancer e health checks.

**Aplicação prática e aprofundamento**

Configure grupo de auto scaling com capacidade mínima, health e políticas. Teste perda de instância e tempo de warm-up Java.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-alb-vs-nlb"></a>

## Aula 24.20 — ALB vs NLB

**Conceito e fundamento**

Application Load Balancer opera em camada 7 e entende HTTP/HTTPS, permitindo routing por host e path. Network Load Balancer opera em camada 4 e é indicado para TCP/UDP/TLS, alta performance e cenários que exigem características de rede mais baixas.

**Aplicação prática e aprofundamento**

Compare ALB de camada 7 e NLB de camada 4 para tráfego HTTP e TCP. Avalie TLS, roteamento e requisitos de IP.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-ebs"></a>

## Aula 24.21 — EBS

**Conceito e fundamento**

EBS é block storage normalmente associado a EC2. É adequado para discos de sistema, banco autogerenciado e workloads que precisam de storage em bloco. Persistência e performance dependem do tipo de volume e da configuração.

**Aplicação prática e aprofundamento**

Associe volume EBS a EC2, considerando AZ, IOPS, throughput e snapshots. Diferencie persistência de alta disponibilidade.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-efs"></a>

## Aula 24.22 — EFS

**Conceito e fundamento**

EFS é um filesystem gerenciado acessível por múltiplas instâncias, útil quando várias máquinas precisam compartilhar arquivos. O modelo e a performance são diferentes de EBS, que é block storage.

**Aplicação prática e aprofundamento**

Compare filesystem compartilhado EFS e EBS para workloads Linux. Avalie latência, concorrência e custo; evite estado compartilhado desnecessário.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-s3"></a>

## Aula 24.23 — S3

**Conceito e fundamento**

S3 é object storage altamente durável e escalável. Eu uso para arquivos, backups, artefatos, data lakes e conteúdo estático. Não é filesystem tradicional nem banco relacional.

**Aplicação prática e aprofundamento**

Armazene documentos em S3 por chave e metadados; use SDK Java com permissões mínimas. Não trate objetos como arquivos POSIX.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-aws-consistencia-do-s3"></a>

## Aula 24.24 — Consistência do S3

**Conceito e fundamento**

S3 oferece consistência forte para operações de leitura e listagem após escritas bem-sucedidas nos escopos documentados. Isso não torna várias alterações de objetos uma transação única nem elimina caches externos, como uma CDN, que podem servir conteúdo anterior. [Referência](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)

**Aplicação prática e aprofundamento**

Teste leitura após escrita e listagem de objetos; diferencie consistência do S3 de caches e replicação entre regiões.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-s3-versioning"></a>

## Aula 24.25 — S3 Versioning

**Conceito e fundamento**

Versioning mantém múltiplas versões de um objeto e ajuda na recuperação de exclusões ou sobrescritas acidentais. O trade-off é maior consumo de storage, então normalmente combino com lifecycle policies.

**Aplicação prática e aprofundamento**

Ative versionamento em bucket de teste e simule exclusão com delete marker. Defina recuperação e expiração de versões antigas.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-s3-lifecycle"></a>

## Aula 24.26 — S3 Lifecycle

**Conceito e fundamento**

Lifecycle permite mover objetos para classes de storage mais econômicas ou expirá-los automaticamente conforme idade. É importante para reduzir custo em dados que envelhecem.

**Aplicação prática e aprofundamento**

Defina lifecycle para objetos pouco acessados e expiração conforme política de retenção. Considere custo de recuperação e duração mínima.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-s3-presigned-url"></a>

## Aula 24.27 — S3 Presigned URL

**Conceito e fundamento**

Presigned URL fornece acesso temporário a um objeto S3 sem tornar o bucket público. É útil para upload ou download direto pelo cliente, reduzindo tráfego pela aplicação.

**Aplicação prática e aprofundamento**

Gere presigned URL com prazo curto para download específico. Explique credenciais do assinante, escopo e risco de compartilhamento.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-cloudfront"></a>

## Aula 24.28 — CloudFront

**Conceito e fundamento**

CloudFront é a CDN da AWS. Ele distribui conteúdo a partir de edge locations, reduzindo latência e carga na origem. Pode usar S3, ALB ou outras origens e integrar com controles como WAF.

**Aplicação prática e aprofundamento**

Sirva catálogo estático via CloudFront e origine S3 privado. Defina cache key, TTL e invalidação; não cacheie dados privados indevidamente.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-route-53"></a>

## Aula 24.29 — Route 53

**Conceito e fundamento**

Route 53 é o serviço DNS da AWS. Além de resolução DNS, oferece políticas de roteamento como weighted, latency-based e failover. É útil em arquiteturas multi-region e estratégias de recuperação.

**Aplicação prática e aprofundamento**

Modele DNS de API com alias e política de roteamento apropriada. Diferencie TTL, health e failover de roteamento instantâneo.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-rds"></a>

## Aula 24.30 — RDS

**Conceito e fundamento**

RDS é o serviço gerenciado para bancos relacionais. A AWS gerencia provisioning, backups e parte da operação conforme configuração. Eu ainda preciso cuidar de schema, índices, queries, capacidade e arquitetura de acesso.

**Aplicação prática e aprofundamento**

Escolha RDS PostgreSQL ou Oracle para transações de pedidos. Avalie pool, backup, manutenção, índices e privilégios.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-rds-multi-az"></a>

## Aula 24.31 — RDS Multi-AZ: Instância vs Cluster

**Conceito e fundamento**

Em uma implantação Multi-AZ de instância, o standby serve ao failover e não às leituras. Em um Multi-AZ DB cluster, há instâncias que também atendem leitura. Confirmo a modalidade antes de afirmar se Multi-AZ aumenta a capacidade de consulta. [Referência](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

**Aplicação prática e aprofundamento**

Compare deployment Multi-AZ de instância com standby não legível e cluster Multi-AZ com leitores conforme engine suportado. Teste failover.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-rds-read-replica"></a>

## Aula 24.32 — RDS Read Replica

**Conceito e fundamento**

Read Replica é usada para escalar leitura e pode ter replicação assíncrona. Como pode existir lag, eu não assumo leitura imediatamente consistente após uma escrita. Multi-AZ e Read Replica resolvem problemas diferentes.

**Aplicação prática e aprofundamento**

Separe tráfego de leitura tolerante a lag para read replica. Diferencie escala de leitura e failover de alta disponibilidade.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-aurora"></a>

## Aula 24.33 — Aurora

**Conceito e fundamento**

Aurora é um banco relacional compatível com MySQL e PostgreSQL, com storage distribuído gerenciado pela AWS. Pode oferecer alta disponibilidade e escala de leitura, mas continua exigindo bom design de schema, índices e queries.

**Aplicação prática e aprofundamento**

Compare Aurora e RDS convencional por engine, storage, disponibilidade e custo. Teste compatibilidade SQL e failover.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-dynamodb"></a>

## Aula 24.34 — DynamoDB

**Conceito e fundamento**

DynamoDB é um banco NoSQL key-value/document totalmente gerenciado, projetado para baixa latência e escala horizontal. O design começa pelo padrão de acesso, porque partition key, sort key e índices determinam como os dados serão distribuídos e consultados.

**Aplicação prática e aprofundamento**

Modele pedidos em DynamoDB por padrões de acesso, chaves e índices antes de implementar. Avalie ausência de joins relacionais nativos.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-dynamodb-partition-key"></a>

## Aula 24.35 — DynamoDB Partition Key

**Conceito e fundamento**

Partition key influencia como os itens são distribuídos internamente. Uma chave com distribuição ruim pode criar hot partitions e limitar throughput. Por isso escolho uma chave com boa cardinalidade e distribuição.

**Aplicação prática e aprofundamento**

Escolha partition key com boa distribuição, evitando tenant dominante. Relacione hot partition e limites de acesso.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-dynamodb-sort-key"></a>

## Aula 24.36 — DynamoDB Sort Key

**Conceito e fundamento**

Sort key permite armazenar múltiplos itens sob a mesma partition key e fazer consultas ordenadas ou por intervalo dentro dessa partição. É útil para séries temporais, eventos ou entidades relacionadas.

**Aplicação prática e aprofundamento**

Use sort key para listar pedidos por data de um cliente. Defina prefixos, intervalos e ordenação de forma consistente.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-dynamodb-gsi-e-lsi"></a>

## Aula 24.37 — DynamoDB GSI e LSI

**Conceito e fundamento**

GSI cria uma nova chave de acesso com partition/sort key alternativas e é mais flexível. LSI compartilha a mesma partition key da tabela e define outra sort key, com restrições maiores. Eu escolho de acordo com os padrões de acesso necessários.

**Aplicação prática e aprofundamento**

Compare GSI com chave diferente e LSI com mesma partition key, conforme restrições de criação e consistência. Avalie custo de escrita.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-dynamodb-consistency"></a>

## Aula 24.38 — DynamoDB Consistency

**Conceito e fundamento**

DynamoDB suporta leituras eventualmente consistentes por padrão e, em contextos suportados, leituras fortemente consistentes. Strong consistency custa mais capacidade, então escolho conforme a necessidade do caso de uso.

**Aplicação prática e aprofundamento**

Compare leitura eventual e forte nas operações suportadas; considere que GSIs não oferecem leitura fortemente consistente.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-dynamodb-on-demand-vs-provisioned"></a>

## Aula 24.39 — DynamoDB On-Demand vs Provisioned

**Conceito e fundamento**

On-Demand simplifica workloads imprevisíveis porque a capacidade é ajustada pelo serviço. Provisioned permite definir capacidade e pode ser mais econômico em carga previsível. A decisão depende de perfil de tráfego e custo.

**Aplicação prática e aprofundamento**

Compare demanda variável on-demand e capacidade provisionada para tráfego previsível. Inclua throttling, autoscaling e custo.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-elasticache"></a>

## Aula 24.40 — ElastiCache

**Conceito e fundamento**

ElastiCache oferece mecanismos gerenciados compatíveis com Valkey, Redis OSS e Memcached. Uso para cache e outros acessos de baixa latência conforme o mecanismo, definindo TTL, invalidação, capacidade e comportamento em falhas. [Referência](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/SelectEngine.html)

**Aplicação prática e aprofundamento**

Use ElastiCache para catálogo com TTL e cache-aside. Defina failover, invalidação, conexão e comportamento sem cache.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-lambda"></a>

## Aula 24.41 — Lambda

**Conceito e fundamento**

Lambda executa funções sob demanda sem gerenciar servidores. É adequada para processamento orientado a eventos, automações e APIs de carga compatível. O trade-off envolve cold start, limites de execução, concorrência e observabilidade.

**Aplicação prática e aprofundamento**

Execute handler Java Lambda para evento curto. Avalie duração, memória, concorrência, cold start e idempotência.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-lambda-cold-start"></a>

## Aula 24.42 — Lambda Cold Start

**Conceito e fundamento**

Cold start é o tempo adicional para inicializar um novo ambiente de execução. Em Java pode ser mais perceptível dependendo do framework e do tamanho da aplicação. Eu reduzo dependências e trabalho no startup e avalio provisioned concurrency quando o requisito justificar.

**Aplicação prática e aprofundamento**

Meça primeira invocação e invocações aquecidas de função Java. Investigue inicialização de framework e dependências.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-aws-lambda-snapstart"></a>

## Aula 24.43 — Lambda SnapStart

**Conceito e fundamento**

SnapStart reutiliza um snapshot de inicialização em runtimes e configurações compatíveis, reduzindo parte do custo de cold start. Valido conexões, credenciais e dados que precisam ser únicos após a restauração, além das restrições do serviço para o runtime escolhido. [Referência](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html)

**Aplicação prática e aprofundamento**

Avalie SnapStart em runtime Java suportado; trate unicidade, credenciais e conexões após restore. Verifique limitações da configuração.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-lambda-concurrency"></a>

## Aula 24.44 — Lambda Concurrency

**Conceito e fundamento**

Concurrency representa quantas execuções podem ocorrer simultaneamente. É importante para capacidade e também para proteger dependências downstream. Aumentar concorrência do Lambda não aumenta automaticamente a capacidade do banco ou API chamada.

**Aplicação prática e aprofundamento**

Defina reserved concurrency para proteger banco e provisioned concurrency quando justificado pela latência. Diferencie limite e pré-inicialização.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-lambda-idempotencia"></a>

## Aula 24.45 — Lambda Idempotência

**Conceito e fundamento**

Como eventos podem ser reentregues ou retries acontecerem, funções Lambda devem ser idempotentes quando produzem efeitos externos. Uso chave idempotente, conditional writes ou registro de processamento conforme o cenário.

**Aplicação prática e aprofundamento**

Simule reentrega de evento Lambda e proteja efeito com chave persistida. Não use memória da instância como única deduplicação.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-ecs"></a>

## Aula 24.46 — ECS

**Conceito e fundamento**

ECS é o serviço de orquestração de containers da AWS. Permite executar tasks e services e integrar com Load Balancer, autoscaling e IAM. É mais simples operacionalmente que Kubernetes para muitos workloads AWS-native.

**Aplicação prática e aprofundamento**

Modele API Java em ECS com task definition, cluster, service e integração ALB. Compare responsabilidades com Kubernetes.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-ecs-service-vs-task"></a>

## Aula 24.47 — ECS Service vs Task

**Conceito e fundamento**

Task é uma execução de uma task definition. Service mantém uma quantidade desejada de tasks em execução e integra health check, deployment e autoscaling.

**Aplicação prática e aprofundamento**

Use ECS Service para API contínua e task isolada para migração. Defina restart, réplicas, rede e logs.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-fargate"></a>

## Aula 24.48 — Fargate

**Conceito e fundamento**

Fargate permite executar containers em ECS ou EKS sem gerenciar diretamente instâncias EC2. Simplifica operação e isolamento de capacidade, com trade-off de custo e menor controle sobre a infraestrutura subjacente.

**Aplicação prática e aprofundamento**

Execute task Fargate com CPU/memória configuradas. Avalie custo e restrições sem gerenciar instâncias EC2 diretamente.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-eks"></a>

## Aula 24.49 — EKS

**Conceito e fundamento**

EKS fornece Kubernetes com plano de controle gerenciado pela AWS. A responsabilidade pelos nós varia conforme o modo de operação; continuo responsável por workloads, permissões, configuração e dados, mesmo quando parte maior da infraestrutura é automatizada.

**Aplicação prática e aprofundamento**

Projete EKS para workloads com APIs Kubernetes. Diferencie control plane gerenciado e responsabilidade por nodes, workloads e add-ons.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-ecs-vs-eks"></a>

## Aula 24.50 — ECS vs EKS

**Conceito e fundamento**

ECS é mais simples e integrado ao ecossistema AWS. EKS oferece o ecossistema e a portabilidade do Kubernetes, mas aumenta complexidade operacional. Eu escolheria EKS quando existe necessidade real de Kubernetes; caso contrário, ECS pode ser suficiente.

**Aplicação prática e aprofundamento**

Compare ECS e EKS para equipe pequena e necessidade de portabilidade/ecossistema. Inclua custo e complexidade operacional.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-ecs-vs-lambda"></a>

## Aula 24.51 — ECS vs Lambda

**Conceito e fundamento**

ECS é mais apropriado para serviços long-running e workloads containerizados com maior controle do runtime. Lambda é adequada para execução orientada a eventos e curta duração. A escolha depende do modelo de execução, duração, dependências e operação.

**Aplicação prática e aprofundamento**

Compare API de tráfego contínuo em ECS e processamento por evento em Lambda. Avalie duração, cold start, escala e custo.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-api-gateway"></a>

## Aula 24.52 — API Gateway

**Conceito e fundamento**

API Gateway fornece gerenciamento de APIs com roteamento, autenticação, throttling e integração com Lambda ou backends HTTP. É especialmente comum em arquiteturas serverless. Para serviços containerizados simples, um ALB pode ser mais direto.

**Aplicação prática e aprofundamento**

Exponha endpoint por API Gateway com autenticação, limites e integração. Defina timeout e contrato sem presumir que substitui o domínio.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-api-gateway-vs-alb"></a>

## Aula 24.53 — API Gateway vs ALB

**Conceito e fundamento**

API Gateway oferece API management, throttling, authorization e integração serverless. ALB é um load balancer HTTP de camada 7 e costuma ser mais simples para rotear tráfego a ECS ou EC2. A escolha depende das funcionalidades necessárias.

**Aplicação prática e aprofundamento**

Compare API Gateway e ALB por recursos de gerenciamento de API, roteamento HTTP, latência e modelo de custo.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sqs"></a>

## Aula 24.54 — SQS

**Conceito e fundamento**

SQS é uma fila gerenciada para desacoplamento assíncrono. Produtores enviam mensagens e consumidores processam independentemente. É útil para absorver picos, retry e reduzir acoplamento temporal entre serviços.

**Aplicação prática e aprofundamento**

Modele processamento assíncrono de pedidos em SQS com worker Java. Defina ACK via DeleteMessage, retry e idempotência.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sqs-standard-vs-fifo"></a>

## Aula 24.55 — SQS Standard vs FIFO

**Conceito e fundamento**

SQS Standard oferece entrega pelo menos uma vez e ordenação best-effort. FIFO ordena por grupo de mensagens e oferece deduplicação dentro de suas condições, mas o consumidor ainda deve tolerar reprocessamento, por exemplo após falha antes da exclusão da mensagem.

**Aplicação prática e aprofundamento**

Compare Standard com entrega pelo menos uma vez e ordem de melhor esforço, e FIFO com ordem por grupo e deduplicação limitada. Proteja efeitos externos.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sqs-visibility-timeout"></a>

## Aula 24.56 — SQS Visibility Timeout

**Conceito e fundamento**

Visibility Timeout esconde temporariamente uma mensagem após ela ser recebida. Se o consumidor não a remover antes do timeout, ela pode ficar disponível novamente. O valor precisa considerar o tempo esperado de processamento.

**Aplicação prática e aprofundamento**

Configure visibility timeout maior que processamento típico e extensão quando necessário. Simule mensagem reaparecendo antes de conclusão.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sqs-dlq"></a>

## Aula 24.57 — SQS DLQ

**Conceito e fundamento**

Dead Letter Queue recebe mensagens que falharam repetidamente após o limite configurado. Ela evita retry infinito e facilita inspeção, mas precisa de processo de análise e redrive.

**Aplicação prática e aprofundamento**

Defina redrive policy para DLQ e alarme. Investigue causa antes de reprocessar, com controle de duplicidade.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sqs-long-polling"></a>

## Aula 24.58 — SQS Long Polling

**Conceito e fundamento**

Long polling espera por mensagens durante um intervalo em vez de retornar imediatamente vazio. Isso reduz requests desnecessários e custo quando a fila tem baixo volume.

**Aplicação prática e aprofundamento**

Use long polling no consumidor para reduzir respostas vazias. Ajuste timeout do cliente acima da espera configurada.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sns"></a>

## Aula 24.59 — SNS

**Conceito e fundamento**

SNS é um serviço pub/sub. Um publisher envia uma mensagem para um tópico e múltiplos subscribers podem recebê-la. É adequado para fan-out.

**Aplicação prática e aprofundamento**

Publique PedidoCriado em SNS para múltiplos assinantes. Defina filtros, permissões e tratamento de falha de entrega.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sns-sqs"></a>

## Aula 24.60 — SNS + SQS

**Conceito e fundamento**

Combinar SNS com SQS permite fan-out com isolamento por consumidor. Cada serviço recebe sua própria fila, podendo processar em ritmo diferente e aplicar retry e DLQ independentemente.

**Aplicação prática e aprofundamento**

Desenhe fan-out SNS → filas SQS independentes de faturamento e analytics. Explique isolamento, retenção e escala por consumidor.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-eventbridge"></a>

## Aula 24.61 — EventBridge

**Conceito e fundamento**

EventBridge é um event bus gerenciado com regras de roteamento baseadas no conteúdo do evento e integração ampla com serviços AWS e SaaS. É útil quando o roteamento é mais rico que um simples fan-out.

**Aplicação prática e aprofundamento**

Roteie eventos por regras no EventBridge e defina targets. Avalie evolução de contrato, retry e DLQ conforme integração.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sns-vs-eventbridge"></a>

## Aula 24.62 — SNS vs EventBridge

**Conceito e fundamento**

SNS é excelente para pub/sub e fan-out simples. EventBridge oferece regras de roteamento, event buses e integração ampla. Eu escolho conforme necessidade de filtragem, roteamento e governança.

**Aplicação prática e aprofundamento**

Compare SNS para pub/sub e EventBridge para roteamento por padrões de eventos. Considere integração, filtragem e garantias.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-sqs-vs-kafka"></a>

## Aula 24.63 — SQS vs Kafka

**Conceito e fundamento**

SQS é uma fila gerenciada simples, ótima para desacoplamento com baixa operação. Kafka oferece log particionado, replay, consumer groups e streaming de alto throughput. Escolho Kafka quando preciso de histórico, replay e múltiplos consumidores independentes; SQS quando uma fila de trabalho é suficiente.

**Aplicação prática e aprofundamento**

Compare SQS para tarefas e Kafka para log particionado com replay e grupos. Defina critérios operacionais e de ordenação.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-aws-amazon-msk"></a>

## Aula 24.64 — Amazon MSK

**Conceito e fundamento**

Amazon MSK oferece Apache Kafka gerenciado, reduzindo parte da operação do cluster. A aplicação ainda precisa definir partições, retenção, segurança, chaves, commits e idempotência; serviço gerenciado não elimina o design do fluxo de eventos.

**Aplicação prática e aprofundamento**

Projete Kafka em Amazon MSK com rede, autenticação e monitoramento. Diferencie serviço gerenciado de responsabilidade por tópicos e consumidores.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-cloudwatch"></a>

## Aula 24.65 — CloudWatch

**Conceito e fundamento**

CloudWatch centraliza métricas, logs, alarms e dashboards de serviços AWS. Em produção, monitoro latência, taxa de erro, saturação, throttling, filas, CPU, memória quando disponível e métricas de negócio.

**Aplicação prática e aprofundamento**

Crie alarmes para P99, erros, saturação e backlog usando CloudWatch. Controle cardinalidade, retenção de logs e custo.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-cloudtrail"></a>

## Aula 24.66 — CloudTrail

**Conceito e fundamento**

CloudTrail registra eventos de API e atividades na conta AWS. É fundamental para auditoria, investigação de mudanças e segurança. Não substitui logs de aplicação.

**Aplicação prática e aprofundamento**

Use CloudTrail para investigar chamada administrativa e alteração de IAM. Diferencie trilha de auditoria de logs de aplicação.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-kms"></a>

## Aula 24.67 — KMS

**Conceito e fundamento**

KMS gerencia chaves criptográficas e integra com diversos serviços AWS. Eu uso para criptografia de dados e secrets, controlando quem pode usar cada chave através de IAM e key policies.

**Aplicação prática e aprofundamento**

Modele criptografia com KMS e envelope encryption. Diferencie permissões IAM, key policy, rotação e uso de chaves.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-secrets-manager-vs-parameter-store"></a>

## Aula 24.68 — Secrets Manager vs Parameter Store

**Conceito e fundamento**

Secrets Manager é focado em secrets e oferece recursos como rotação integrada em vários cenários. Parameter Store é útil para configuração e também pode armazenar valores seguros. Eu escolho considerando rotação, integração e custo.

**Aplicação prática e aprofundamento**

Compare Secrets Manager para credenciais com rotação e Parameter Store para configuração e segredos conforme necessidade. Avalie cache e permissões.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-waf"></a>

## Aula 24.69 — WAF

**Conceito e fundamento**

AWS WAF aplica regras de camada 7 para proteger aplicações web contra padrões maliciosos, bots e ataques comuns. Pode ser associado a serviços como CloudFront e ALB. Ele complementa, mas não substitui segurança da aplicação.

**Aplicação prática e aprofundamento**

Defina regras WAF para tráfego web malicioso e rate-based rules. Teste falsos positivos e preserve autorização da aplicação.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-cloudformation"></a>

## Aula 24.70 — CloudFormation

**Conceito e fundamento**

CloudFormation permite declarar infraestrutura como código usando templates. Isso melhora repetibilidade, versionamento e automação. O trade-off é lidar com ciclo de vida e dependências dos stacks.

**Aplicação prática e aprofundamento**

Modele VPC e serviço por stack CloudFormation. Revise change set, dependências, rollback e drift antes de aplicar.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-aws-cdk"></a>

## Aula 24.71 — AWS CDK

**Conceito e fundamento**

AWS CDK permite definir infraestrutura usando linguagens de programação e sintetiza templates de CloudFormation. Ele melhora abstração e reutilização, mas continua baseado no modelo de recursos e deployment do CloudFormation.

**Aplicação prática e aprofundamento**

Modele infraestrutura CDK e sintetize template. Separe lógica de geração de infraestrutura de execução do deploy.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-infrastructure-as-code"></a>

## Aula 24.72 — Infrastructure as Code

**Conceito e fundamento**

IaC torna infraestrutura versionável, reproduzível e auditável. Eu evito alterações manuais em produção porque geram drift. Seja com Terraform, CloudFormation ou CDK, o objetivo é manter infraestrutura dentro do processo de entrega.

**Aplicação prática e aprofundamento**

Versione IaC, valide alterações e trate drift. Defina ambientes, estado quando aplicável, revisão e menor privilégio.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-rto-e-rpo"></a>

## Aula 24.73 — RTO e RPO

**Conceito e fundamento**

RTO é quanto tempo o sistema pode ficar indisponível até recuperação. RPO é quanto de dados pode ser perdido em termos de tempo. Esses requisitos determinam estratégia de backup, replicação, failover e custo.

**Aplicação prática e aprofundamento**

Defina RTO e RPO para pedidos e pagamentos e traduza em backup, replicação e testes de restauração.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-disaster-recovery"></a>

## Aula 24.74 — Disaster Recovery

**Conceito e fundamento**

Estratégias de DR variam de backup/restore até warm standby e active-active. Quanto menores RTO e RPO, maior o custo e a complexidade. Eu começo pelos requisitos de negócio antes de escolher a estratégia.

**Aplicação prática e aprofundamento**

Compare backup/restore, pilot light, warm standby e ativo-ativo. Escolha por objetivos e custo; realize exercício de recuperação.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-well-architected-framework"></a>

## Aula 24.75 — Well-Architected Framework

**Conceito e fundamento**

O AWS Well-Architected Framework organiza boas práticas em pilares como excelência operacional, segurança, confiabilidade, eficiência de performance, otimização de custos e sustentabilidade. Eu o uso como estrutura para justificar decisões, não como checklist decorado.

**Aplicação prática e aprofundamento**

Revise arquitetura pelos pilares de excelência operacional, segurança, confiabilidade, eficiência de performance, otimização de custos e sustentabilidade.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-cost-optimization"></a>

## Aula 24.76 — Cost Optimization

**Conceito e fundamento**

Otimização de custo envolve right sizing, autoscaling, desligar recursos ociosos, storage adequado, compromissos de uso quando a carga é previsível e atenção a data transfer. A arquitetura mais barata é a que atende requisitos sem excesso.

**Aplicação prática e aprofundamento**

Analise custo por requisição, computação ociosa, transferência, storage e logs. Otimize após medir utilização e impacto no SLO.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-nat-gateway-cost"></a>

## Aula 24.77 — NAT Gateway Cost

**Conceito e fundamento**

NAT Gateway possui custo por hora e por volume processado. Em arquiteturas com muito acesso a serviços AWS, VPC Endpoints podem reduzir tráfego pelo NAT e melhorar segurança, dependendo do padrão de uso.

**Aplicação prática e aprofundamento**

Compare tráfego privado via NAT e endpoints para serviços AWS. Avalie custo horário, por GB, entre AZs e resiliência sem usar preços desatualizados.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="aws-resposta-completa-de-entrevista-aws"></a>

## Aula 24.78 — Resumo de Entrevista

**Conceito e fundamento**

Escolho serviços AWS pelos requisitos de computação, rede, dados e integração. Uso IAM e credenciais temporárias, considero redundância e recuperação e automatizo infraestrutura. Serviços gerenciados reduzem trabalho operacional, mas continuam exigindo atenção a segurança, capacidade, consistência e custo.

**Aplicação prática e aprofundamento**

Defenda arquitetura AWS para API Java com RDS, mensageria e observabilidade. Justifique rede, identidade, escala, HA, custos e plano de recuperação.

[↑ Sumário do tópico](#aws-aws-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-cicd-sumario"></a>

# 25. CI/CD

**87 aulas**

## Sumário do tópico

[↑ Sumário geral](#sumario-geral)

- [25.01 — Visão Geral — CI/CD](#cicd-visao-geral-ci-cd)
- [25.02 — Continuous Integration](#cicd-continuous-integration)
- [25.03 — Continuous Delivery vs Continuous Deployment](#cicd-continuous-delivery-vs-continuous-deployment)
- [25.04 — Pipeline CI/CD](#cicd-pipeline-ci-cd)
- [25.05 — Fail Fast](#cicd-fail-fast)
- [25.06 — Maven em CI/CD](#cicd-maven-em-ci-cd)
- [25.07 — Gradle em CI/CD](#cicd-gradle-em-ci-cd)
- [25.08 — Maven Wrapper e Gradle Wrapper](#cicd-maven-wrapper-e-gradle-wrapper)
- [25.09 — Build Reprodutível](#cicd-build-reprodutivel)
- [25.10 — Artefato Imutável](#cicd-artefato-imutavel)
- [25.11 — Nexus e Artifactory](#cicd-nexus-e-artifactory)
- [25.12 — Versionamento de Artefato](#cicd-versionamento-de-artefato)
- [25.13 — Snapshot vs Release](#cicd-snapshot-vs-release)
- [25.14 — Git Strategy](#cicd-git-strategy)
- [25.15 — Trunk-Based Development](#cicd-trunk-based-development)
- [25.16 — Pull Request e Code Review](#cicd-pull-request-e-code-review)
- [25.17 — Branch Protection](#cicd-branch-protection)
- [25.18 — Testes Unitários na Pipeline](#cicd-testes-unitarios-na-pipeline)
- [25.19 — Testes de Integração](#cicd-testes-de-integracao)
- [25.20 — Testcontainers](#cicd-testcontainers)
- [25.21 — Contract Testing](#cicd-contract-testing)
- [25.22 — End-to-End Tests](#cicd-end-to-end-tests)
- [25.23 — Test Pyramid](#cicd-test-pyramid)
- [25.24 — Flaky Tests](#cicd-flaky-tests)
- [25.25 — Quality Gate](#cicd-quality-gate)
- [25.26 — SonarQube](#cicd-sonarqube)
- [25.27 — Cobertura de Testes](#cicd-cobertura-de-testes)
- [25.28 — SAST](#cicd-sast)
- [25.29 — SCA](#cicd-sca)
- [25.30 — DAST](#cicd-dast)
- [25.31 — SBOM](#cicd-sbom)
- [25.32 — Supply Chain Security](#cicd-supply-chain-security)
- [25.33 — Secrets no Pipeline](#cicd-secrets-no-pipeline)
- [25.34 — Docker Build em CI](#cicd-docker-build-em-ci)
- [25.35 — Multi-stage Docker Build](#cicd-multi-stage-docker-build)
- [25.36 — Imagem Docker Imutável](#cicd-imagem-docker-imutavel)
- [25.37 — Image Scanning](#cicd-image-scanning)
- [25.38 — Registry](#cicd-registry)
- [25.39 — Environment Promotion](#cicd-environment-promotion)
- [25.40 — Configuração por Ambiente](#cicd-configuracao-por-ambiente)
- [25.41 — Feature Flag](#cicd-feature-flag)
- [25.42 — Rolling Deployment](#cicd-rolling-deployment)
- [25.43 — Blue-Green Deployment](#cicd-blue-green-deployment)
- [25.44 — Canary Deployment](#cicd-canary-deployment)
- [25.45 — Rolling vs Blue-Green vs Canary](#cicd-rolling-vs-blue-green-vs-canary)
- [25.46 — Rollback](#cicd-rollback)
- [25.47 — Roll Forward](#cicd-roll-forward)
- [25.48 — Database Migration](#cicd-database-migration)
- [25.49 — Flyway e Liquibase](#cicd-flyway-e-liquibase)
- [25.50 — Zero-Downtime Database Migration](#cicd-zero-downtime-database-migration)
- [25.51 — Expand and Contract](#cicd-expand-and-contract)
- [25.52 — Backward Compatibility no Deploy](#cicd-backward-compatibility-no-deploy)
- [25.53 — Health Check Pós-Deploy](#cicd-health-check-pos-deploy)
- [25.54 — Smoke Test](#cicd-smoke-test)
- [25.55 — Observabilidade Pós-Deploy](#cicd-observabilidade-pos-deploy)
- [25.56 — Automated Rollback](#cicd-automated-rollback)
- [25.57 — Approval Gate](#cicd-approval-gate)
- [25.58 — Pipeline as Code](#cicd-pipeline-as-code)
- [25.59 — Jenkins](#cicd-jenkins)
- [25.60 — GitHub Actions](#cicd-github-actions)
- [25.61 — GitLab CI](#cicd-gitlab-ci)
- [25.62 — Runner Self-hosted vs Hosted](#cicd-runner-self-hosted-vs-hosted)
- [25.63 — Cache na Pipeline](#cicd-cache-na-pipeline)
- [25.64 — Paralelismo na Pipeline](#cicd-paralelismo-na-pipeline)
- [25.65 — Artifacts entre Jobs](#cicd-artifacts-entre-jobs)
- [25.66 — Idempotência do Deploy](#cicd-idempotencia-do-deploy)
- [25.67 — Infraestrutura como Código no CI/CD](#cicd-infraestrutura-como-codigo-no-ci-cd)
- [25.68 — GitOps](#cicd-gitops)
- [25.69 — CI/CD em Kubernetes](#cicd-ci-cd-em-kubernetes)
- [25.70 — CI/CD em ECS](#cicd-ci-cd-em-ecs)
- [25.71 — Java e Container Memory](#cicd-java-e-container-memory)
- [25.72 — Graceful Shutdown](#cicd-graceful-shutdown)
- [25.73 — Readiness e Liveness](#cicd-readiness-e-liveness)
- [25.74 — Deploy de Java com Migração de Banco](#cicd-deploy-de-java-com-migracao-de-banco)
- [25.75 — Dependency Management](#cicd-dependency-management)
- [25.76 — Pipeline para Microsserviços](#cicd-pipeline-para-microservicos)
- [25.77 — Pipeline Monorepo](#cicd-pipeline-monorepo)
- [25.78 — Pipeline Failure — Como Investigar](#cicd-pipeline-failure-como-investigar)
- [25.79 — Lead Time](#cicd-lead-time)
- [25.80 — Deployment Frequency](#cicd-deployment-frequency)
- [25.81 — Change Failure Rate](#cicd-change-failure-rate)
- [25.82 — MTTR e Failed Deployment Recovery Time](#cicd-mttr)
- [25.83 — Deployment Rework Rate](#cicd-cicd-deployment-rework-rate)
- [25.84 — DORA Metrics](#cicd-dora-metrics)
- [25.85 — CI/CD e Segurança](#cicd-ci-cd-e-seguranca)
- [25.86 — CI/CD e Compliance](#cicd-ci-cd-e-compliance)
- [25.87 — Resumo de Entrevista](#cicd-resposta-completa-de-entrevista-ci-cd)

---

<a id="cicd-visao-geral-ci-cd"></a>

## Aula 25.01 — Visão Geral — CI/CD

**Conceito e fundamento**

CI/CD automatiza integração, validação, empacotamento e entrega de software. Para Java, eu penso no fluxo completo: checkout, build Maven ou Gradle, testes, análise estática, geração do artefato, criação da imagem, publicação em registry e deployment. O objetivo é reduzir risco, feedback time e trabalho manual, mantendo releases reproduzíveis e auditáveis.

**Aplicação prática e aprofundamento**

Desenhe fluxo commit → build → testes → imagem → deploy → verificação. Defina evidências e critérios de bloqueio em cada etapa.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-continuous-integration"></a>

## Aula 25.02 — Continuous Integration

**Conceito e fundamento**

Continuous Integration significa integrar mudanças pequenas e frequentes em uma branch compartilhada, executando build e validações automaticamente. O foco é detectar regressões cedo. Para Java, normalmente incluo compilação, testes unitários, análise estática e, quando necessário, testes de integração.

**Aplicação prática e aprofundamento**

Integre mudanças pequenas frequentemente e execute validações automáticas. Identifique custo de branches longas e feedback tardio.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-continuous-delivery-vs-continuous-deployment"></a>

## Aula 25.03 — Continuous Delivery vs Continuous Deployment

**Conceito e fundamento**

Continuous Delivery mantém o software sempre em estado implantável, mas o deploy em produção pode depender de aprovação. Continuous Deployment leva isso adiante e promove automaticamente para produção quando todos os gates passam. A diferença principal é o último passo de promoção.

**Aplicação prática e aprofundamento**

Compare artefato sempre implantável com deploy automático de toda mudança aprovada tecnicamente. Identifique gates humanos e automáticos.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-pipeline-ci-cd"></a>

## Aula 25.04 — Pipeline CI/CD

**Conceito e fundamento**

Uma pipeline típica para Java tem estágios como checkout, build, testes unitários, análise estática, testes de integração, empacotamento, publicação do artefato ou imagem, deployment e validação pós-deploy. Eu separo stages para falhar cedo e economizar tempo e recursos.

**Aplicação prática e aprofundamento**

Modele estágios com dependências, entradas, saídas e políticas de falha. Evite reconstruir artefato na etapa de produção.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-fail-fast"></a>

## Aula 25.05 — Fail Fast

**Conceito e fundamento**

Fail fast significa executar primeiro as validações mais rápidas e baratas. Por exemplo, compilar e rodar testes unitários antes de testes de integração ou deploy. Isso reduz feedback time e custo de pipeline.

**Aplicação prática e aprofundamento**

Ordene lint e unitários rápidos antes de integrações caras, mantendo verificações obrigatórias. Meça tempo até primeiro feedback útil.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-maven-em-ci-cd"></a>

## Aula 25.06 — Maven em CI/CD

**Conceito e fundamento**

Em projetos Maven, eu costumo usar comandos reprodutíveis como `mvn clean verify` para compilar, testar e executar verificações configuradas. Também uso Maven Wrapper quando disponível para garantir a versão esperada da ferramenta no ambiente de CI.

**Aplicação prática e aprofundamento**

Execute `./mvnw -B verify` em ambiente limpo; confirme Surefire/Failsafe, versão do JDK e relatórios arquivados.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-gradle-em-ci-cd"></a>

## Aula 25.07 — Gradle em CI/CD

**Conceito e fundamento**

Com Gradle, prefiro usar o Gradle Wrapper, como `./gradlew build`, para garantir versão consistente entre desenvolvedor e CI. Também observo cache, paralelismo e tasks de teste separadas quando a pipeline cresce.

**Aplicação prática e aprofundamento**

Execute `./gradlew check` ou tasks configuradas e analise grafo e cache. Fixe wrapper e toolchain.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-maven-wrapper-e-gradle-wrapper"></a>

## Aula 25.08 — Maven Wrapper e Gradle Wrapper

**Conceito e fundamento**

Wrappers evitam depender da versão instalada globalmente no runner. Isso melhora reprodutibilidade porque a própria aplicação define qual versão do Maven ou Gradle deve ser utilizada.

**Aplicação prática e aprofundamento**

Compare versão instalada no runner e versão definida pelo wrapper. Verifique integridade da distribuição e controle de alterações.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-build-reprodutivel"></a>

## Aula 25.09 — Build Reprodutível

**Conceito e fundamento**

Um build reproduzível deve produzir o mesmo resultado a partir da mesma revisão e configuração. Para isso, fixo versões, uso wrappers, evito dependências dinâmicas, controlo plugins e não dependo de estado local do runner.

**Aplicação prática e aprofundamento**

Compare dois builds do mesmo commit com dependências e ferramentas fixadas. Investigue timestamps, inputs e diferenças de digest.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-artefato-imutavel"></a>

## Aula 25.10 — Artefato Imutável

**Conceito e fundamento**

Eu prefiro construir o artefato uma única vez e promover o mesmo binário ou imagem entre ambientes. Rebuildar em cada ambiente pode gerar diferenças de dependência ou configuração e quebra a garantia de que o que foi testado é exatamente o que chegou à produção.

**Aplicação prática e aprofundamento**

Publique JAR e imagem com identidade estável; promova o mesmo digest em homologação e produção. Separe configuração externa.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-nexus-e-artifactory"></a>

## Aula 25.11 — Nexus e Artifactory

**Conceito e fundamento**

Nexus e Artifactory são repositórios de artefatos. Em Java, armazenam JARs, BOMs e outros pacotes, além de poderem atuar como proxy de dependências externas. Eles ajudam em versionamento, disponibilidade, auditoria e controle da supply chain.

**Aplicação prática e aprofundamento**

Configure repositório de artefatos para dependências internas e releases. Defina credenciais, retenção e impossibilidade de sobrescrever release.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-versionamento-de-artefato"></a>

## Aula 25.12 — Versionamento de Artefato

**Conceito e fundamento**

Eu evito sobrescrever versões publicadas. Normalmente uso versão única por build, associada a commit ou release. Isso facilita rollback, rastreabilidade e reprodução de incidentes.

**Aplicação prática e aprofundamento**

Relacione versão semântica, commit SHA e digest. Garanta rastreabilidade mesmo em builds intermediários.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-snapshot-vs-release"></a>

## Aula 25.13 — Snapshot vs Release

**Conceito e fundamento**

Em Maven, `SNAPSHOT` representa uma versão em desenvolvimento que pode mudar ao longo do tempo, enquanto uma release deve ser imutável. Para produção, uso versões imutáveis e rastreáveis.

**Aplicação prática e aprofundamento**

Compare artefato SNAPSHOT mutável e versão release fixa. Evite dependência não determinística em produção.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-git-strategy"></a>

## Aula 25.14 — Git Strategy

**Conceito e fundamento**

A estratégia de Git deve reduzir branches longas e integração tardia. Trunk-based development favorece branches curtas e integração frequente. Git Flow pode funcionar em alguns contextos, mas adiciona mais branches e coordenação. Eu escolho de acordo com frequência de release e maturidade do time.

**Aplicação prática e aprofundamento**

Compare Git Flow e trunk-based para frequência de releases e múltiplas versões mantidas. Defina estratégia de hotfix.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-trunk-based-development"></a>

## Aula 25.15 — Trunk-Based Development

**Conceito e fundamento**

Trunk-based development incentiva branches pequenas e curtas, integradas rapidamente ao trunk. Isso reduz divergência, conflitos e tempo até integração. Feature flags ajudam quando funcionalidades ainda não estão prontas para exposição.

**Aplicação prática e aprofundamento**

Use branches curtas e integração frequente com feature flags. Discuta testes, compatibilidade e remoção de flags antigas.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-pull-request-e-code-review"></a>

## Aula 25.16 — Pull Request e Code Review

**Conceito e fundamento**

Pull Request serve como gate técnico e de colaboração. Eu combino review com validações automáticas para evitar depender apenas de revisão humana. Branch protection deve impedir merge quando build, testes ou checks obrigatórios falham.

**Aplicação prática e aprofundamento**

Revise PR pequeno considerando comportamento, segurança, transações e testes. Evite avaliar apenas formatação.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-branch-protection"></a>

## Aula 25.17 — Branch Protection

**Conceito e fundamento**

Branch protection normalmente exige review, checks verdes e bloqueia push direto em branches críticas. Isso reduz mudanças não auditadas e garante que a política de qualidade seja aplicada de forma consistente.

**Aplicação prática e aprofundamento**

Configure checks obrigatórios e revisão antes de merge. Restrinja bypass e documente caminho de emergência auditado.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-testes-unitarios-na-pipeline"></a>

## Aula 25.18 — Testes Unitários na Pipeline

**Conceito e fundamento**

Testes unitários devem rodar cedo porque são rápidos e dão feedback imediato. Eles validam comportamento isolado e ajudam a impedir regressões antes de etapas mais caras.

**Aplicação prática e aprofundamento**

Execute unitários sem banco real para feedback rápido. Publique resultados e falhe pipeline em regressão.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-testes-de-integracao"></a>

## Aula 25.19 — Testes de Integração

**Conceito e fundamento**

Testes de integração validam interação entre componentes reais, como banco, fila ou serviços. São mais caros e lentos, então normalmente ficam em estágio posterior ao unit test, mas antes de promover o artefato.

**Aplicação prática e aprofundamento**

Execute testes de integração com banco e broker compatíveis, incluindo migrações e constraints. Isole dados e recursos.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-testcontainers"></a>

## Aula 25.20 — Testcontainers

**Conceito e fundamento**

Testcontainers permite subir dependências reais, como PostgreSQL, Kafka ou Redis, durante testes de integração. Isso reduz diferenças entre mock e ambiente real, embora aumente tempo e consumo de recursos da pipeline.

**Aplicação prática e aprofundamento**

Suba dependências com Testcontainers em runner autorizado. Verifique disponibilidade do runtime de containers e limpeza mesmo em falha.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-contract-testing"></a>

## Aula 25.21 — Contract Testing

**Conceito e fundamento**

Contract tests verificam compatibilidade entre produtor e consumidor sem exigir um ambiente end-to-end completo. São úteis em microsserviços para detectar breaking changes cedo e reduzir dependência de testes integrados frágeis.

**Aplicação prática e aprofundamento**

Valide contrato de API e eventos entre consumidor e provedor antes de deploy independente. Identifique versões testadas.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-end-to-end-tests"></a>

## Aula 25.22 — End-to-End Tests

**Conceito e fundamento**

Testes end-to-end validam o fluxo completo, mas são lentos e mais suscetíveis a flakiness. Eu mantenho poucos E2E focados em jornadas críticas e deixo a maior parte da cobertura em testes unitários, integração e contrato.

**Aplicação prática e aprofundamento**

Execute poucos fluxos E2E críticos em ambiente controlado. Defina dados, timeouts, isolamento e evidência de falha.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-test-pyramid"></a>

## Aula 25.23 — Test Pyramid

**Conceito e fundamento**

A test pyramid prioriza muitos testes unitários, uma quantidade menor de integração e poucos end-to-end. O objetivo é equilibrar velocidade, confiança e custo de manutenção.

**Aplicação prática e aprofundamento**

Distribua testes rápidos, integrações e jornadas conforme risco. Não imponha proporção numérica universal.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-flaky-tests"></a>

## Aula 25.24 — Flaky Tests

**Conceito e fundamento**

Teste flaky falha de forma não determinística e reduz confiança na pipeline. Eu trato flakiness como defeito: investigo concorrência, timing, dependência externa ou estado compartilhado em vez de simplesmente adicionar retry indefinido.

**Aplicação prática e aprofundamento**

Investigue falha intermitente por ordem, relógio, concorrência e dependência externa. Não esconda regressões com retries ilimitados.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-quality-gate"></a>

## Aula 25.25 — Quality Gate

**Conceito e fundamento**

Quality gate define condições mínimas para promoção, como testes aprovados, análise estática aceitável e ausência de vulnerabilidades críticas. O gate deve bloquear problemas reais, não virar uma coleção de métricas arbitrárias.

**Aplicação prática e aprofundamento**

Defina quality gate para novos problemas relevantes, testes e segurança. Documente exceções com prazo e responsável.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-sonarqube"></a>

## Aula 25.26 — SonarQube

**Conceito e fundamento**

SonarQube analisa qualidade e segurança do código, como bugs potenciais, code smells e vulnerabilidades. Eu uso como sinal automatizado dentro da pipeline, mas não substituo revisão técnica nem testes.

**Aplicação prática e aprofundamento**

Integre análise SonarQube e trate code smells, vulnerabilidades e cobertura de novo código. Evite considerar aprovação prova de correção.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-cobertura-de-testes"></a>

## Aula 25.27 — Cobertura de Testes

**Conceito e fundamento**

Cobertura mede código executado pelos testes, não qualidade dos testes. Eu uso coverage para identificar áreas sem validação, mas evito metas cegas que incentivem testes sem valor.

**Aplicação prática e aprofundamento**

Use relatório de cobertura para encontrar regras sem teste; combine com análise de qualidade de assertions e mutação quando útil.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-sast"></a>

## Aula 25.28 — SAST

**Conceito e fundamento**

SAST analisa código-fonte ou bytecode procurando vulnerabilidades sem executar a aplicação. É útil cedo na pipeline para detectar padrões inseguros.

**Aplicação prática e aprofundamento**

Execute SAST para identificar padrões inseguros no código sem rodar a aplicação. Faça triagem de falsos positivos.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-sca"></a>

## Aula 25.29 — SCA

**Conceito e fundamento**

Software Composition Analysis identifica vulnerabilidades conhecidas em dependências e componentes de terceiros. Em Java é especialmente relevante por causa do grande ecossistema Maven e Gradle.

**Aplicação prática e aprofundamento**

Execute SCA em dependências diretas e transitivas. Avalie vulnerabilidade, alcance, versão corrigida e política de exceção.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-dast"></a>

## Aula 25.30 — DAST

**Conceito e fundamento**

DAST testa a aplicação em execução, simulando ataques ou comportamentos maliciosos. Normalmente roda em ambiente implantado e complementa SAST e SCA.

**Aplicação prática e aprofundamento**

Execute DAST em ambiente autorizado e isolado. Diferencie comportamento observado externamente de análise estática.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-sbom"></a>

## Aula 25.31 — SBOM

**Conceito e fundamento**

SBOM é uma lista estruturada dos componentes e dependências que formam o software. Ajuda a responder rapidamente se uma aplicação usa uma biblioteca vulnerável e melhora rastreabilidade da supply chain.

**Aplicação prática e aprofundamento**

Gere SBOM do artefato final, incluindo dependências e versões. Vincule ao digest e use para análise de exposição.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-supply-chain-security"></a>

## Aula 25.32 — Supply Chain Security

**Conceito e fundamento**

Segurança da supply chain inclui dependências, plugins, imagens, runners, registry e processo de build. Eu evito binários não verificados, mantenho dependências controladas, aplico scanning e protejo credenciais do pipeline.

**Aplicação prática e aprofundamento**

Proteja proveniência, dependências, runners e credenciais. Assine artefatos quando apropriado e valide antes de deploy.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-secrets-no-pipeline"></a>

## Aula 25.33 — Secrets no Pipeline

**Conceito e fundamento**

Secrets nunca devem ficar hardcoded no repositório ou nos logs. Uso secret stores da plataforma de CI/CD ou serviços como Secrets Manager e Vault e limito acesso por ambiente e job.

**Aplicação prática e aprofundamento**

Use identidade federada/credenciais temporárias e cofre de segredos. Evite logs e acesso de código não confiável a segredos.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-docker-build-em-ci"></a>

## Aula 25.34 — Docker Build em CI

**Conceito e fundamento**

Na pipeline, construo a imagem Docker depois que código e testes passam. A imagem deve ser versionada de forma imutável, por exemplo com tag de commit, e publicada em registry.

**Aplicação prática e aprofundamento**

Construa imagem Java na CI com base fixada e contexto mínimo. Registre digest, resultados de scan e metadados.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-multi-stage-docker-build"></a>

## Aula 25.35 — Multi-stage Docker Build

**Conceito e fundamento**

Multi-stage build permite separar a etapa de compilação da imagem final. Em Java, posso compilar com Maven ou Gradle em uma etapa e copiar apenas o JAR e runtime necessário para a imagem final, reduzindo tamanho e superfície de ataque.

**Aplicação prática e aprofundamento**

Separe estágio de compilação do runtime. Verifique que ferramentas e segredos de build não permanecem na imagem final.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-imagem-docker-imutavel"></a>

## Aula 25.36 — Imagem Docker Imutável

**Conceito e fundamento**

Eu não reutilizo a mesma tag mutável para representar builds diferentes em produção. Prefiro tags imutáveis por commit ou versão e, quando possível, referência por digest.

**Aplicação prática e aprofundamento**

Publique imagem por digest e trate tags como referências potencialmente mutáveis. Defina política de imutabilidade e retenção.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-image-scanning"></a>

## Aula 25.37 — Image Scanning

**Conceito e fundamento**

Image scanning identifica vulnerabilidades conhecidas no sistema operacional e nas dependências da imagem. Eu incluo esse check antes da promoção e também reavalio imagens já publicadas porque novas CVEs surgem depois do build.

**Aplicação prática e aprofundamento**

Analise vulnerabilidades na base e camadas da imagem. Priorize risco explorável e reconstrua com base corrigida de forma controlada.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-registry"></a>

## Aula 25.38 — Registry

**Conceito e fundamento**

Registry armazena imagens versionadas, como ECR ou outro registry. Além do armazenamento, considero políticas de retenção, scanning, permissões e imutabilidade de tags.

**Aplicação prática e aprofundamento**

Use registry autenticado com controle de acesso, retenção e scan. Diferencie push do pipeline e pull do ambiente de execução.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-environment-promotion"></a>

## Aula 25.39 — Environment Promotion

**Conceito e fundamento**

Eu promovo o mesmo artefato entre dev, staging e produção, mudando apenas configuração externa. Isso mantém rastreabilidade e reduz diferenças entre ambientes.

**Aplicação prática e aprofundamento**

Promova mesmo digest por ambientes após evidência de testes. Registre versão e aprovação sem recompilar para produção.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-configuracao-por-ambiente"></a>

## Aula 25.40 — Configuração por Ambiente

**Conceito e fundamento**

Configuração específica de ambiente deve ser externa ao artefato, por exemplo variáveis, ConfigMap, Secrets ou serviço de configuração. O código e a imagem devem permanecer iguais.

**Aplicação prática e aprofundamento**

Externalize URLs, limites e credenciais; valide configuração antes de iniciar. Evite embutir segredos ou profile fixo na imagem.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-feature-flag"></a>

## Aula 25.41 — Feature Flag

**Conceito e fundamento**

Feature flag desacopla deploy de release. Posso colocar código em produção desabilitado e ativá-lo gradualmente. O cuidado é evitar flags permanentes e combinações demais, que aumentam complexidade.

**Aplicação prática e aprofundamento**

Libere funcionalidade por flag separada do deploy. Teste estados ligado/desligado, controle acesso e remova flag após estabilização.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-rolling-deployment"></a>

## Aula 25.42 — Rolling Deployment

**Conceito e fundamento**

Rolling deployment substitui instâncias gradualmente. Tem baixo custo de infraestrutura e é simples, mas versões antiga e nova coexistem durante o rollout, então compatibilidade entre versões é importante.

**Aplicação prática e aprofundamento**

Configure rolling update com capacidade e readiness. Teste coexistência de versões e limites de indisponibilidade.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-blue-green-deployment"></a>

## Aula 25.43 — Blue-Green Deployment

**Conceito e fundamento**

Blue-Green mantém dois ambientes: o atual e o novo. Após validação, o tráfego é trocado para o novo ambiente. O rollback é rápido, mas exige capacidade duplicada durante a transição.

**Aplicação prática e aprofundamento**

Mantenha dois ambientes compatíveis e alterne tráfego após validação. Avalie custo duplicado e compatibilidade do banco compartilhado.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-canary-deployment"></a>

## Aula 25.44 — Canary Deployment

**Conceito e fundamento**

Canary envia uma pequena parcela do tráfego para a nova versão e aumenta gradualmente se as métricas estiverem saudáveis. Reduz blast radius, mas exige bom roteamento e observabilidade.

**Aplicação prática e aprofundamento**

Envie parcela de tráfego à nova versão; compare erro e latência com baseline. Defina amostra mínima, duração e critério de abortar.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-rolling-vs-blue-green-vs-canary"></a>

## Aula 25.45 — Rolling vs Blue-Green vs Canary

**Conceito e fundamento**

Rolling é simples e econômico, mas mistura versões. Blue-Green facilita rollback rápido com custo de capacidade duplicada. Canary reduz risco expondo progressivamente, porém exige automação e métricas maduras. Eu escolho conforme criticidade, custo e capacidade operacional.

**Aplicação prática e aprofundamento**

Compare as três estratégias por custo, risco, velocidade de reversão e coexistência de schemas. Escolha por requisitos mensuráveis.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-rollback"></a>

## Aula 25.46 — Rollback

**Conceito e fundamento**

Rollback retorna rapidamente para uma versão conhecida. Para funcionar, o artefato anterior deve estar disponível e mudanças de banco precisam ser compatíveis. Nem todo incidente permite rollback simples, principalmente quando dados já foram transformados.

**Aplicação prática e aprofundamento**

Reverta para digest anterior e verifique compatibilidade de banco e eventos. Não suponha que efeitos externos são desfeitos.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-roll-forward"></a>

## Aula 25.47 — Roll Forward

**Conceito e fundamento**

Roll forward corrige o problema com uma nova versão em vez de voltar. É útil quando rollback de schema ou dados é arriscado. Em sistemas modernos, muitas equipes preferem roll forward para mudanças irreversíveis.

**Aplicação prática e aprofundamento**

Crie correção compatível em versão nova quando voltar for inviável. Avalie risco, tempo e evidências antes de promover.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-database-migration"></a>

## Aula 25.48 — Database Migration

**Conceito e fundamento**

Migração de banco deve fazer parte do processo de entrega, usando ferramentas como Flyway ou Liquibase. Eu versiono scripts, executo de forma controlada e evito mudanças destrutivas incompatíveis com versões ainda em execução.

**Aplicação prática e aprofundamento**

Versione migrações de schema e dados; teste em cópia representativa. Planeje locks, tempo e compatibilidade com aplicação anterior.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-flyway-e-liquibase"></a>

## Aula 25.49 — Flyway e Liquibase

**Conceito e fundamento**

Flyway e Liquibase versionam mudanças de schema e permitem aplicar migrations de forma automatizada. O objetivo é tratar banco como parte versionada da aplicação e evitar alterações manuais em produção.

**Aplicação prática e aprofundamento**

Compare migrations SQL versionadas e changelogs de Liquibase. Valide histórico, checksum e política de correção sem editar migração aplicada.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-zero-downtime-database-migration"></a>

## Aula 25.50 — Zero-Downtime Database Migration

**Conceito e fundamento**

Para zero downtime, faço mudanças backward compatible em etapas. Primeiro adiciono coluna ou estrutura nova sem remover a antiga, depois atualizo aplicação para usar o novo formato, migro dados e só por último removo o legado quando nenhuma versão depende dele.

**Aplicação prática e aprofundamento**

Adicione coluna compatível, preencha em lotes e só depois imponha restrição. Avalie lock e comportamento do SGBD.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-expand-and-contract"></a>

## Aula 25.51 — Expand and Contract

**Conceito e fundamento**

Expand and Contract é uma estratégia de evolução de schema em duas fases. Expand adiciona estruturas compatíveis; Contract remove estruturas antigas somente depois que todos os consumidores migraram. É essencial em rolling deployments.

**Aplicação prática e aprofundamento**

Expanda schema, migre leitores/escritores e contraia após remover dependências antigas. Defina gates para cada fase.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-backward-compatibility-no-deploy"></a>

## Aula 25.52 — Backward Compatibility no Deploy

**Conceito e fundamento**

Durante rollout, versões antiga e nova podem rodar juntas. Por isso APIs, eventos e schema precisam permanecer compatíveis durante a transição. Breaking changes exigem estratégia em múltiplas etapas.

**Aplicação prática e aprofundamento**

Teste versão antiga e nova contra schema expandido e contratos de eventos. Não retire campos antes de confirmar consumidores migrados.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-health-check-pos-deploy"></a>

## Aula 25.53 — Health Check Pós-Deploy

**Conceito e fundamento**

Depois do deployment, verifico readiness, liveness e health checks relevantes. O objetivo é confirmar que a nova versão está apta a receber tráfego e que dependências críticas estão funcionando.

**Aplicação prática e aprofundamento**

Após deploy, verifique readiness, versão ativa, métricas e dependências essenciais. Não confunda health 200 com sucesso de negócio.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-smoke-test"></a>

## Aula 25.54 — Smoke Test

**Conceito e fundamento**

Smoke test é um conjunto pequeno de testes após o deploy para validar fluxos essenciais. Ele detecta rapidamente problemas de configuração, rota, banco ou dependência antes de liberar tráfego completo.

**Aplicação prática e aprofundamento**

Execute criação e consulta de pedido sintético após deploy em tenant de teste. Limpe dados e evite efeitos financeiros reais.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-observabilidade-pos-deploy"></a>

## Aula 25.55 — Observabilidade Pós-Deploy

**Conceito e fundamento**

Deployment não termina quando o container sobe. Eu observo erro, latência, p95/p99, CPU, memória, GC, pool de conexões e métricas de negócio para confirmar que a nova versão está saudável.

**Aplicação prática e aprofundamento**

Compare erros, P95/P99, saturação e métricas de negócio antes/depois do rollout. Considere tráfego, janela e baseline.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-automated-rollback"></a>

## Aula 25.56 — Automated Rollback

**Conceito e fundamento**

Rollback automático pode ser disparado quando métricas ou health checks ultrapassam limites durante canary ou rollout. Eu uso com critérios bem definidos para evitar rollback por ruído.

**Aplicação prática e aprofundamento**

Configure critério de rollback por métricas sustentadas com amostra suficiente. Verifique segurança de reversão e evite oscilação.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-approval-gate"></a>

## Aula 25.57 — Approval Gate

**Conceito e fundamento**

Approval gate adiciona aprovação manual antes de promover para ambiente crítico. Faz sentido em organizações reguladas ou quando o risco exige controle adicional. Em fluxos maduros e bem automatizados, o objetivo pode ser reduzir gates manuais desnecessários.

**Aplicação prática e aprofundamento**

Defina gate de aprovação para risco elevado ou ambiente regulado. Registre aprovador, evidência e mudança autorizada.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-pipeline-as-code"></a>

## Aula 25.58 — Pipeline as Code

**Conceito e fundamento**

Pipeline as Code mantém a definição da pipeline versionada junto do código ou em repositório controlado. Isso facilita review, histórico, reprodução e evolução do processo de entrega.

**Aplicação prática e aprofundamento**

Versione pipeline junto ao código; revise mudanças em jobs, permissões e dependências. Teste pipeline em contexto isolado.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-jenkins"></a>

## Aula 25.59 — Jenkins

**Conceito e fundamento**

Jenkins é um servidor de automação flexível e extensível. Permite pipelines complexas via Jenkinsfile, mas exige operação, atualização de plugins, segurança e manutenção de agentes.

**Aplicação prática e aprofundamento**

Modele Jenkinsfile declarativo com stages, agent e post actions. Proteja credenciais e plugins e arquive evidências.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-github-actions"></a>

## Aula 25.60 — GitHub Actions

**Conceito e fundamento**

GitHub Actions integra workflows diretamente ao repositório. É conveniente para CI/CD e automação, mas eu considero segurança de actions de terceiros, permissões do token, secrets e custo dos runners.

**Aplicação prática e aprofundamento**

Modele workflow GitHub Actions com jobs, needs, permissões e environments. Fixe ações confiáveis e use OIDC quando adequado.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-gitlab-ci"></a>

## Aula 25.61 — GitLab CI

**Conceito e fundamento**

GitLab CI define pipelines em arquivo versionado e integra build, test e deploy à plataforma. O conceito é semelhante a outras ferramentas: stages, jobs, runners, artifacts e environments.

**Aplicação prática e aprofundamento**

Modele `.gitlab-ci.yml` com stages, rules e artifacts. Restrinja variáveis protegidas e runners de produção.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-runner-self-hosted-vs-hosted"></a>

## Aula 25.62 — Runner Self-hosted vs Hosted

**Conceito e fundamento**

Runner hospedado simplifica operação. Self-hosted oferece mais controle de rede, performance e ferramentas, mas aumenta responsabilidade de patching, isolamento e segurança.

**Aplicação prática e aprofundamento**

Compare runner hospedado e próprio por isolamento, acesso à rede, custo e manutenção. Não execute PR não confiável em runner privilegiado.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-cache-na-pipeline"></a>

## Aula 25.63 — Cache na Pipeline

**Conceito e fundamento**

Cache acelera pipelines reaproveitando dependências ou outputs intermediários. Em Java, cache de Maven ou Gradle pode reduzir bastante o tempo. O cuidado é evitar cache incorreto ou não invalidado, que pode mascarar problemas.

**Aplicação prática e aprofundamento**

Cacheie dependências com chave de lockfile, JDK e ferramenta. Diferencie cache descartável de artefato que deve ser preservado.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-paralelismo-na-pipeline"></a>

## Aula 25.64 — Paralelismo na Pipeline

**Conceito e fundamento**

Stages independentes podem rodar em paralelo, como testes unitários, análise estática e scanning. Isso reduz lead time, desde que não aumente excessivamente custo ou competição por recursos.

**Aplicação prática e aprofundamento**

Paralelize testes independentes e garanta isolamento dos dados. Meça caminho crítico, capacidade e overhead.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-artifacts-entre-jobs"></a>

## Aula 25.65 — Artifacts entre Jobs

**Conceito e fundamento**

Artifacts permitem transportar outputs de um estágio para outro, como JAR, relatórios ou pacotes. Prefiro passar o artefato construído em vez de reconstruí-lo em cada job.

**Aplicação prática e aprofundamento**

Transfira JAR ou relatórios entre jobs como artifacts. Valide checksum e diferencie retenção de cache.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-idempotencia-do-deploy"></a>

## Aula 25.66 — Idempotência do Deploy

**Conceito e fundamento**

Deploy idempotente significa que executar o mesmo processo novamente leva ao mesmo estado desejado sem efeitos colaterais indevidos. Isso é importante para retries automáticos e recuperação de falhas.

**Aplicação prática e aprofundamento**

Execute deploy duas vezes com mesma versão e observe estado desejado. Evite migrações ou efeitos repetidos não idempotentes.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-infraestrutura-como-codigo-no-ci-cd"></a>

## Aula 25.67 — Infraestrutura como Código no CI/CD

**Conceito e fundamento**

IaC integra mudanças de infraestrutura ao mesmo processo de review e automação. Eu executo validação e plan antes de aplicar mudanças, mantendo auditabilidade e reduzindo drift manual.

**Aplicação prática e aprofundamento**

Inclua validação, plano e aprovação de IaC no pipeline. Restrinja identidade de aplicação de mudanças e detecte drift.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-gitops"></a>

## Aula 25.68 — GitOps

**Conceito e fundamento**

GitOps usa Git como fonte declarativa do estado desejado e um controlador aplica mudanças no ambiente. É comum em Kubernetes. O benefício é auditabilidade e reconciliação contínua; o trade-off é adicionar outro modelo operacional.

**Aplicação prática e aprofundamento**

Modele Git como fonte de estado desejado e reconciliador no cluster. Compare pull-based GitOps com push direto do pipeline.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-ci-cd-em-kubernetes"></a>

## Aula 25.69 — CI/CD em Kubernetes

**Conceito e fundamento**

Em Kubernetes, a pipeline normalmente constrói e publica a imagem e depois atualiza manifests, Helm chart ou configuração GitOps. O rollout deve considerar readiness, strategy, recursos, autoscaling e rollback.

**Aplicação prática e aprofundamento**

Promova imagem por digest e observe rollout status, events e probes. Defina RBAC de deploy e reversão compatível.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-ci-cd-em-ecs"></a>

## Aula 25.70 — CI/CD em ECS

**Conceito e fundamento**

Em ECS, a pipeline publica a imagem no registry, cria uma nova task definition e atualiza o service. Eu acompanho health checks e deployment status e mantenho revisão anterior disponível para rollback.

**Aplicação prática e aprofundamento**

Registre task definition ECS com nova imagem, observe rollout e saúde ALB. Configure estratégia de falha e capacidade.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-java-e-container-memory"></a>

## Aula 25.71 — Java e Container Memory

**Conceito e fundamento**

Ao implantar Java em containers, considero o limite total de memória, heap, metaspace, stacks e memória nativa. `-Xmx` não deve consumir todo o limite do container porque a JVM precisa de memória fora da heap.

**Aplicação prática e aprofundamento**

Teste limite de memória do container com carga Java representativa. Reserve espaço para heap e memória nativa, observe OOMKilled.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-graceful-shutdown"></a>

## Aula 25.72 — Graceful Shutdown

**Conceito e fundamento**

Graceful shutdown permite que a instância pare de aceitar novas requisições e termine trabalho em andamento antes de encerrar. É importante em rolling deploys para evitar requests interrompidas.

**Aplicação prática e aprofundamento**

Envie SIGTERM durante deploy e confirme drenagem e encerramento do consumidor/HTTP. Respeite grace period e efeitos em andamento.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-readiness-e-liveness"></a>

## Aula 25.73 — Readiness e Liveness

**Conceito e fundamento**

Readiness indica se a instância está pronta para receber tráfego. Liveness indica se o processo está saudável o suficiente para continuar vivo. Confundir os dois pode causar reinícios desnecessários ou tráfego para instâncias não prontas.

**Aplicação prática e aprofundamento**

Configure readiness para receber tráfego e liveness para recuperar processo travado. Use startup probe quando inicialização for lenta.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-deploy-de-java-com-migracao-de-banco"></a>

## Aula 25.74 — Deploy de Java com Migração de Banco

**Conceito e fundamento**

Eu separo mudança de schema destrutiva da mudança de aplicação. Primeiro aplico schema compatível, depois implanto código novo, valido a execução e só removo estruturas antigas em uma release posterior.

**Aplicação prática e aprofundamento**

Execute migração compatível antes de rollout quando necessário. Controle concorrência de migrations e planeje falha parcial.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-dependency-management"></a>

## Aula 25.75 — Dependency Management

**Conceito e fundamento**

Em Java, mantenho versões controladas por BOM ou dependency management, evito ranges dinâmicos e monitoro vulnerabilidades. Reprodutibilidade depende de saber exatamente quais versões entraram no build.

**Aplicação prática e aprofundamento**

Use BOM, wrapper, lock quando suportado e análise de árvore de dependências. Teste upgrade e registre versão exata entregue.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-pipeline-para-microservicos"></a>

## Aula 25.76 — Pipeline para Microsserviços

**Conceito e fundamento**

Cada microsserviço deve ter pipeline independente sempre que possível. Um deploy de um serviço não deveria exigir rebuild de todos os outros. Contratos, testes e versionamento devem permitir autonomia.

**Aplicação prática e aprofundamento**

Modele pipelines independentes por serviço, com contratos e templates reutilizáveis. Não force deploy conjunto sem dependência real.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-pipeline-monorepo"></a>

## Aula 25.77 — Pipeline Monorepo

**Conceito e fundamento**

Em monorepo, evito rebuildar tudo quando apenas um módulo mudou. Posso detectar paths impactados e executar pipelines seletivas, mantendo também uma validação global quando necessário.

**Aplicação prática e aprofundamento**

Detecte módulos afetados por mudança em monorepo e execute verificações de dependentes. Evite ignorar impactos transitivos.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-pipeline-failure-como-investigar"></a>

## Aula 25.78 — Pipeline Failure — Como Investigar

**Conceito e fundamento**

Eu identifico primeiro o estágio que falhou: build, teste, análise, publicação ou deploy. Depois separo erro de código de erro de infraestrutura, verifico logs, artefatos, versão das ferramentas, credenciais e diferenças de ambiente. Evito simplesmente reexecutar até passar sem entender a causa.

**Aplicação prática e aprofundamento**

Investigue primeiro estágio que falhou, logs, inputs, runner e mudanças recentes. Reproduza localmente quando possível e preserve evidências.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-lead-time"></a>

## Aula 25.79 — Lead Time

**Conceito e fundamento**

Lead time mede quanto tempo uma mudança leva desde o commit até produção. Pipelines lentas aumentam batch size e atrasam feedback. Eu reduzo lead time com fail fast, paralelismo, cache e testes bem distribuídos.

**Aplicação prática e aprofundamento**

Meça tempo entre mudança de código e deploy bem-sucedido conforme definição adotada. Identifique filas, reviews e gargalos de pipeline.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-deployment-frequency"></a>

## Aula 25.80 — Deployment Frequency

**Conceito e fundamento**

Deployment frequency mostra com que frequência o time consegue colocar mudanças em produção. Frequência alta normalmente depende de automação, testes confiáveis e mudanças pequenas.

**Aplicação prática e aprofundamento**

Conte implantações bem-sucedidas em produção por período com regra consistente. Não otimize frequência sacrificando confiabilidade.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-change-failure-rate"></a>

## Aula 25.81 — Change Failure Rate

**Conceito e fundamento**

Change failure rate mede a proporção de deploys que causam incidente, rollback ou correção urgente. É um indicador importante da qualidade do processo de entrega.

**Aplicação prática e aprofundamento**

Calcule fração de deploys que causam falha exigindo intervenção. Defina o denominador e critérios de incidente.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-mttr"></a>

## Aula 25.82 — MTTR e Failed Deployment Recovery Time

**Conceito e fundamento**

MTTR é uma medida genérica de tempo médio de recuperação, cujo escopo precisa ser definido. DORA usa Failed Deployment Recovery Time para a recuperação de deploys que falham e exigem intervenção imediata; distingo esse recorte dos demais incidentes operacionais.

**Aplicação prática e aprofundamento**

Meça tempo de recuperação de deploy com falha; diferencie de MTTR genérico de incidentes. Registre início e fim conforme metodologia.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-cicd-deployment-rework-rate"></a>

## Aula 25.83 — Deployment Rework Rate

**Conceito e fundamento**

Mede a proporção de deploys não planejados realizados em consequência de incidentes em produção. Complementa a taxa de falha ao mostrar quanto da atividade de entrega está sendo consumida por recuperação e correções urgentes.

**Aplicação prática e aprofundamento**

Identifique deploys não planejados decorrentes de incidentes de produção segundo metodologia DORA usada. Não confunda retrabalho com toda correção de código.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-dora-metrics"></a>

## Aula 25.84 — DORA Metrics

**Conceito e fundamento**

O modelo DORA considera cinco métricas: change lead time, deployment frequency, failed deployment recovery time, change failure rate e deployment rework rate. Avalio entrega e instabilidade no contexto de uma aplicação ou serviço, evitando usá-las como ranking individual. [Referência](https://dora.dev/guides/dora-metrics/)

**Aplicação prática e aprofundamento**

Combine métricas de vazão e estabilidade para melhoria de processo, não ranking individual. Confirme definições na metodologia vigente.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-ci-cd-e-seguranca"></a>

## Aula 25.85 — CI/CD e Segurança

**Conceito e fundamento**

Pipeline possui acesso a código, artefatos, ambientes e credenciais, então é parte da superfície de ataque. Eu aplico least privilege, runners isolados, actions ou plugins confiáveis, secrets protegidos, branch protection e auditoria.

**Aplicação prática e aprofundamento**

Proteja identidade, código, dependências, artefatos e ambientes com menor privilégio. Teste controles e resposta a comprometimento.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-ci-cd-e-compliance"></a>

## Aula 25.86 — CI/CD e Compliance

**Conceito e fundamento**

Em ambientes regulados, a pipeline pode registrar aprovações, artefatos, evidências de testes, versão implantada e histórico de mudanças. Automação melhora auditabilidade quando cada passo deixa evidência rastreável.

**Aplicação prática e aprofundamento**

Registre mudança, revisão, aprovação, evidências e digest implantado. Defina retenção e acesso conforme requisitos regulatórios.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

<a id="cicd-resposta-completa-de-entrevista-ci-cd"></a>

## Aula 25.87 — Resumo de Entrevista

**Conceito e fundamento**

CI/CD automatiza build, testes, segurança, empacotamento e entrega. Promovo o mesmo artefato, evoluo schemas de forma compatível e escolho a estratégia de deploy conforme risco e observabilidade. Após implantar, verifico comportamento e mantenho uma estratégia viável de recuperação.

**Aplicação prática e aprofundamento**

Defenda pipeline Java de ponta a ponta com build reproduzível, testes, segurança, migração compatível, rollout e recuperação. Mostre como medir resultados.

[↑ Sumário do tópico](#cicd-cicd-sumario) · [↑ Sumário geral](#sumario-geral)

---

