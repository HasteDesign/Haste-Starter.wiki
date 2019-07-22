Nós decidimos usar o npm como nosso task runner ("compilador de tarefas"). Por quê? Porque é fácil de ser configurado, rápido e seguro. Estamos usando algumas tarefas bem simples como compilar o Sass e simplificar ("uglify") o JavaScript, e nós já usamos o npm para instalar alguns módulos como o Bootstrap, então por quê não usar somente o npm?

Mas você não é obrigado a usar os scripts npm, sinta-se à vontade para não usar ou usar o task runner de sua preferência.

# Instalando
Os módulos que serão usados são definidos no arquivo `package.json`, para instalar os pacotes, abra seu terminal de comando, vá para a pasta de temas e digite: `npm install`. Este comando criará uma pasta chamada `node_modules` e irá guardar todos os módulos ali. 

Você precisa instalar globalmente o pacote npm chamado Gnomon, usado para medir o tempo gasto em cada tarefa. Digite `npm install -g gnomon` para instalá-lo. Uma vez instalado os módulos, você pode usar os scripts npm definidos no arquivo `package.json`.

# Comandos

Veja a lista dos possíveis comandos.

## npm run sass

Use `npm run sass` para compilar todos os arquivos .scss na pasta `/src/scss` para .css na pasta `/assets/css`

## npm run uglify

Use `npm run uglify` para juntar e minificar o JavaScript da pasta `/src/js` para a pasta `/assets/js`

## npm run lint

Use `npm run lint` para rodar o eslint para verificar todos os arquivos .js na pasta `/src/js`. As configurações ESlint são definidos no arquivo `.eslintrc.json`. Veja [https://eslint.org/](https://eslint.org/) para saber mais.

## npm run watch

Use `npm run watch` para deixar os scripts procurando constantemente por mudanças nos arquivos js/css e rodando o Sass, compilando o JavaScript, lint e o uglify.