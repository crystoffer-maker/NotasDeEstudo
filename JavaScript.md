# JavaScript

É uma linguagem de programaçao usada para por interatividade e comportamentos a pagina web

# Introdução a JS→ alerts e prompts

### Linguagem de programação- Classificação

- Paradigma de programação- Procedural, orientado a objetos, funcional, etc.;
- Nível de abstração- Baixo, médio e alto nível;
- Finalidade- Geral ou específica;

Alert→ exibi uma mensagem

prompt→ mostrar uma pergunta ou receber uma resposta do usuário. Toda resposta é texto (string)


### como guardar as respostas→ criar uma variável:

*let:* declara uma variável com escopo de bloco, que pode ser retribuída, mas não redeclarada no mesmo espaço. 

*const:* declara uma variável com escopo de bloco que não pode ser retribuída, apenas seu conteúdo interno pode mudar

# Funções JS

- Interatividade e dinamismo
- Manipulação do *DOM* (Document Object Model)→ representação estrutural do documento HTML, facilita navegação)
- Validação de formulários
- Comunicação assíncrona (espera por uma resposta)

```
getElementByld
```

função: Retorna uma referência ao elemento pelo seu ID

uso principal: selecionar elementos unicos em uma página para manipulação 
```
.addEventListener('',() => {})
```
um conteudo→ main

dois ou mais→ section

href += src

// function // getElementById // addEventListener

EXEMPLO DE QUESTÃO

```
function questao1() {
 
    const numero = Number(prompt("Digite um número:"))
    const Outronumero = Number(prompt("Digite outro número:"))
    alert(numero+Outronumero)
}
const buttonquestao1 = document.getElementById("questao1")
buttonquestao1.addEventListener('click', () => { questao1() })
```
Outro exemplo
```
function exercicio1() {
 
   alert("digite dois numeros")
    const numero = Number(prompt("digite um numero"))
    const outronumero = Number(prompt("digite outro numero"))

    const resultado = outronumero + numero

    alert("a soma é" + resultado)
}
const ButtonExercicio1 = document.getElementById("exercicio1")
ButtonExercicio1.addEventListener('click', () => { exercicio1() })
```


# Estrutura de condição

permite que o programa tome decisões com base em um conjunto de informações

igual a

```
== (o que está dentro) ou === (verifica se a “ação” é igual ) | (= atribuição)
```

diferente de

```
<> ou != ou !==
```

maior que

```
>
```

menor que

```
<
```

maior ou igual

```
>=
```

menor ou igual

```
<=
```

se  toda as condições forem verdade

```
&& (and/e)
```

Se ao menos uma condição for verdade

```
|| (or/ou)
```

inverter o valor

```
! (not/não)
```

se

```
if
```

senão

```
else
```

senão se 

```
else if
```

# Funções JS

- Interatividade e dinamismo
- Manipulação do *DOM* (Document Object Model)→ representação estrutural do documento HTML, facilita navegação)
- Validação de formulários
- Comunicação assíncrona (espera por uma resposta)

```
getElementByld
```
função: Retorna uma referência ao elemento pelo seu ID

uso principal: selecionar elementos unicos em uma página para manipulação 

```
.addEventListener('',() => {})
```

um conteudo→ main

dois ou mais→ section

href += src

 function -> getElementById -> addEventListener


