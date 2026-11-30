# clinicaveterinaria
Um programa para lidar com os cadastros de animais de uma clínica veterinária fictícia.

[![CodeFactor](https://www.codefactor.io/repository/github/hashtop/clinicaveterinaria/badge)](https://www.codefactor.io/repository/github/hashtop/clinicaveterinaria)

## Implementação
Implementado para funcionar com toda a estrutura (vetor principal e quantidade de elementos) gravável com facilidade em arquivos binários.

O sistema possui as seguintes funcionalidades:
- Inclusão de animal
- Pesquisa de animal
- Listagem de animais
- Alteração de animal
- Exclusão de animal

### Estrutura:
***main.c***
- Vetor principal atualizado/realocado conforme as necessidades do programa. Além da contagem de animais.

***sistema.c***
- Funções necessárias ao funcionamento do registro. Todas as que modificam o tamanho do vetor retornam um novo ponteiro Animal e recebem a quantidade atual de animais por referência.

***cabecalho.h***
- Protótipos necessários das funções, declarações de tipos, constantes e algumas funções genéricas/multiplataforma.

## Como compilar
Para compilar é necessário ter o `gcc` instalado, abrir o terminal na mesma pasta do arquivo `comp.sh` e rodá-lo com o comando `bash comp.sh`.

## Como rodar
Abrindo o terminal na mesma pasta do binário compilado ou baixado, use o comando  `./trab2`.

Há também a possibilidade de rodá-lo no modo de depuração (para tentar detectar erros manualmente), para isso use o comando `./trab2 debug`.

#### FUNCIONAMENTO ESPERADO
Se tudo deu certo, o menu deve aparecer da seguinte forma:
![alt text](README/image.png)

Todas as funcionalidades foram desenhadas para serem o mais intuitivas possível, então não deve haver muitos problemas no uso.

A principal questão a se considerar é que ao salvar e carregar, deve-se garantir que está direcionando o programa ao mesmo lugar. Também são permitidos caminhos relativos do tipo `banco1.save` ao invés de `C:\Users\Usuário\Área de Trabalho\banco1.save` (desde que o executável `trab2` esteja na mesma pasta do arquivo `banco1.save`).

## Possíveis melhorias
- Gravação dos animais em lista encadeada (diminui a realocação e cópia de partes significativas da memória).
- Sistema de gravação encriptado.