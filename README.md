# Fundamentos de Kotlin
> 📘 Repositório de estudo · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

Fundamentos de criação da linguagem Kotlin 

## O que pratiquei aqui
- Classes, `companion object` e atributos com acesso (`atributosacessos/Car.kt`)
- Coleções: `ArrayList`, `Set`, `Map`, mutáveis e imutáveis (`collections/`)
- Estrutura em pacotes (`fundamentos/`, `classe/`)

## Stack
- Kotlin 1.7.21 (jvmTarget 1.8) · Gradle (Kotlin DSL) · kotlin-test

## Como rodar
```bash
./gradlew build
```
É um conjunto de exemplos: abra no IntelliJ e rode a `main` de cada arquivo.

## Por onde começar a ler
- [`src/main/kotlin/fundamentos/CompanionObject.kt`](src/main/kotlin/fundamentos/CompanionObject.kt) — companion object
- [`src/main/kotlin/fundamentos/collections/Mutable.kt`](src/main/kotlin/fundamentos/collections/Mutable.kt) — coleções mutáveis
- [`src/main/kotlin/fundamentos/atributosacessos/Car.kt`](src/main/kotlin/fundamentos/atributosacessos/Car.kt) — atributos e acesso

## O que eu faria diferente hoje
- Transformar os exemplos em testes com kotlin-test e subir a versão do Kotlin.
- Usar `data class` e `sealed class` nos exemplos de modelagem.
