# Exercício — LESS (EBAC)

Este projeto faz parte do exercício do módulo de LESS do curso da EBAC. O objetivo é converter um projeto originalmente desenvolvido em CSS para LESS, aplicando corretamente os recursos apresentados ao longo do módulo.

## Objetivos do exercício

- Converter o CSS fornecido no material de apoio para LESS  
- Utilizar os recursos do LESS:
  - Variáveis
  - Divisão de arquivos
  - Escapings
  - Maps
  - Media queries
- Organizar o projeto conforme o padrão apresentado nas aulas
- Compilar o LESS para CSS via terminal
- Versionar o projeto utilizando uma branch específica (`exercicio_less`)

## Estrutura do projeto

exercicio_less/
├── icon/
│   ├── github.svg
│   ├── instagram.svg
│   ├── linkedin.svg
│   └── mail.svg
├── less/
│   ├── src/
│   │   └── styles/
│   │       ├── main.less
│   │       ├── variaveis.less
│   │       └── mapas.less
│   ├── dist/
│   │   └── styles/
│   │       └── main.css
│   ├── node_modules/
│   ├── package.json
│   └── package-lock.json
├── index.html
└── README.md

## Organização dos arquivos LESS

O arquivo variaveis.less contém variáveis globais utilizadas no projeto, como cores, espaçamentos, fonte principal e raio de borda, facilitando a manutenção e reutilização dos estilos.

O arquivo mapas.less utiliza maps do LESS para armazenar valores relacionados, principalmente cores, permitindo o consumo desses dados através da sintaxe de colchetes.

O arquivo main.less é o arquivo principal do projeto. Nele são importados os demais arquivos LESS e definidos os estilos globais, estilos do header, menu, seção de produtos, layout com CSS Grid e regras de responsividade.

## Responsividade

O projeto utiliza media queries com escapings para adaptar o layout a diferentes tamanhos de tela. Em resoluções de tablet, o layout de produtos passa a ter duas colunas e o container tem sua largura reduzida. Em resoluções mobile, os produtos passam a ser exibidos em coluna única com espaçamento vertical entre os itens.

## Scripts e compilação

Para instalar as dependências do projeto:
npm install

Para compilar o LESS manualmente:
npm run less

Para compilar automaticamente utilizando watch:
npm run watch

O arquivo CSS final é gerado em:
less/dist/styles/main.css

## Tecnologias utilizadas

- HTML5  
- CSS3  
- LESS  
- Node.js  
- npm  
- Git e GitHub  

## Branch do exercício

O exercício foi desenvolvido e entregue na branch:
exercicio_less

## Status

Exercício finalizado, com estrutura conforme o modelo apresentado em aula, LESS compilando corretamente e projeto pronto para entrega na plataforma da EBAC.
