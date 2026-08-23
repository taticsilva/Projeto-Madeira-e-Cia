# Projeto Madeira e Cia Ltda

## Descrição

Este projeto foi desenvolvido em PHP, HTML e CSS para calcular descontos conforme a forma de pagamento escolhida pelo cliente.

A empresa Madeira e Cia Ltda está realizando uma promoção de aniversário e oferece descontos diferentes de acordo com a forma de pagamento utilizada.

## Regras de Negócio

- Depósito: 10% de desconto
- Boleto: 8% de desconto
- Cartão de Crédito: sem desconto

O sistema recebe os dados do cliente, calcula o desconto automaticamente e apresenta o valor final da compra.

---

## Funcionalidades

- Cadastro do nome do cliente
- Informar valor da compra
- Selecionar forma de pagamento
- Cálculo automático do desconto
- Exibição do desconto aplicado
- Exibição do valor final da compra
- Valores formatados com duas casas decimais
- Interface amigável desenvolvida com HTML e CSS

---

## Tecnologias Utilizadas

- PHP
- HTML5
- CSS3

---

## Análise dos Erros Encontrados

Durante a análise do código fornecido, foram identificados alguns erros na lógica de programação.

### Erro 1

O desconto do boleto estava sendo calculado com 10%.

Código incorreto:

```php
$desconto = $valorCompra * 0.10;
```

Correção:

```php
$desconto = $valorCompra * 0.08;
```

---

### Erro 2

O desconto do depósito estava sendo calculado com 8%.

Código incorreto:

```php
$desconto = $valorCompra * 0.08;
```

Correção:

```php
$desconto = $valorCompra * 0.10;
```

---

### Erro 3

O sistema não exibia o valor final da compra após a aplicação do desconto.

Correção:

```php
$valorFinal = $valorCompra - $desconto;
```

---

### Erro 4

Os valores monetários não estavam formatados corretamente.

Correção:

```php
number_format()
```

para exibição com duas casas decimais.

---

## Testes Realizados

### Teste 1 - Depósito

**Entrada**

- Nome: João
- Valor: R$ 1.000,00
- Pagamento: Depósito

**Resultado Esperado**

- Desconto: R$ 100,00
- Valor Final: R$ 900,00

---

### Teste 2 - Boleto

**Entrada**

- Nome: Maria
- Valor: R$ 1.000,00
- Pagamento: Boleto

**Resultado Esperado**

- Desconto: R$ 80,00
- Valor Final: R$ 920,00

---

### Teste 3 - Cartão de Crédito

**Entrada**

- Nome: José
- Valor: R$ 1.000,00
- Pagamento: Cartão de Crédito

**Resultado Esperado**

- Desconto: R$ 0,00
- Valor Final: R$ 1.000,00

---

# Prints do Projeto

## Teste com Depósito

prints/deposito.png

---

## Teste com Boleto

prints/boleto.png

---

## Teste com Cartão de Crédito

prints/cartao.png

---

## Comentário Reflexivo

Inicialmente foi realizada uma análise detalhada do código fornecido para identificar possíveis falhas na lógica de cálculo dos descontos. Durante essa análise foi observado que os percentuais aplicados às formas de pagamento depósito e boleto estavam invertidos em relação às regras de negócio apresentadas no enunciado.

Após identificar os erros, os cálculos foram corrigidos para que o depósito recebesse desconto de 10% e o boleto desconto de 8%. Em seguida foi implementado o cálculo do valor final da compra, possibilitando ao usuário visualizar o valor atualizado após a aplicação do desconto.

Também foi desenvolvido um formulário personalizado utilizando HTML e CSS com foco em organização visual, facilidade de uso e melhor experiência para o cliente. Por fim, foram realizados testes com todas as formas de pagamento disponíveis para validar os cálculos e garantir o correto funcionamento do sistema.

---

## Autora

Tatiane Carvalho da Silva

