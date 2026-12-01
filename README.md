
# Desafio Itaú API Java

Este projeto é uma API REST para gerenciar transações e calcular estatísticas das transações realizadas nos últimos 60 segundos. A API foi desenvolvida com Java e Spring Boot.




## Pré-requisitos

Para rodar esta aplicação, você precisa de:

- **Java:** JDK 21.
- **Gradle:** 9.9.2 (não precisa instalar, o projeto inclui o Gradle Wrapper, `./gradlew`).
- **Git:** Para clonar o repositório.
- **Docker (opcional):** Caso queira rodar a aplicação em um container.




##  Como Configurar o Projeto

1. Clone o Repositório

2. Compile o Projeto

```bash
./gradlew clean build
```

3. Execute o Projeto

```bash
./gradlew bootRun
```
4. Como Rodar em um Container (Opcional)

4.1. Crie a Imagem Docker
Certifique-se de que o Docker está instalado e execute:

```bash
docker build -t api-transacoes .
```

4.2. Execute o Container

```bash
docker run -p 8080:8080 api-transacoes
```

## Documentação da API

Com a aplicação em execução, acesse o Swagger em:

<http://localhost:8080/swagger-ui/index.html>

#### Receber Transações

```http
  POST /transacao
```

| Parâmetro   | Tipo       | Descrição                           |
| :---------- | :--------- | :---------------------------------- |
| `valor` | `Double` | **Obrigatório**. O valor da transação 
| `dataHora` | `OffsetDateTime` | **Obrigatório**. O horário que a transação ocorreu

#### Limpar Transações

```http
  DELETE /transacao
```

#### Calcular Estatísticas

```http
  GET /estatistica
```

| Parâmetro   | Tipo       | Descrição                                   |
| :---------- | :--------- | :------------------------------------------ |
| `intervaloBusca` | `integer` | **Não Obrigatório** O padrão default é 60s  |


