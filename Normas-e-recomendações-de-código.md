# Normas e recomendações de código

Este documento estabelece regras para a utilização do repositório. Para estar em conformidade com o funcionamento do projeto, siga as instruções estabelecidas aqui.

## Da nomenclatura de arquivos:

### Backend

* Nomes em português, pois foi definido como idioma oficial do repositório.  
* Os arquivos devem seguir a nomenclatura `snake_case` (minúsculo com \_ ao separar palavras).

### Frontend

* Nomes em português, pois foi definido como idioma oficial do repositório.  
* Os arquivos devem seguir a nomenclatura `PascalCase` (primeira letra maiúscula, não há separação de palavras, devem ser unidas com a primeira letra sempre maiúscula).  
* Na declaração do componente, o nome da função deve ser sempre o mesmo do arquivo.  
* Para componentes que forem específicos na pasta `components/` deve ser criada uma pasta com o nome do componente, porém seguindo a nomenclatura `snake_case`.  
* Da nomenclatura para arquivos na pasta hooks:  
  * A nomenclatura do arquivo sempre deve começar com `use` seguido do restante do nome, exemplo: `useLivros`.  
  * Deve ser usada a nomenclatura `camelCase` (primeira letra minúscula, não há separação de palavras, devem ser unidas com a primeira letra sempre maiúscula).
* Da nomenclatura para arquivos na pasta services:  
  * A nomenclatura do arquivo sempre deve terminar com `Service` posteriormente ao restante do nome, exemplo: `livrosService`.  
  * Deve ser usada a nomenclatura `camelCase`.  
* Da nomenclatura para arquivos na pasta context:  
  * A nomenclatura do arquivo sempre deve terminar com `Context` posteriormente ao restante do nome, exemplo: `authContext`.  
  * Deve ser usada a nomenclatura `camelCase`.

## Da definição de tabulações, aspas, terminação e comprimento de linha

Para definir um valores específicos de tabulações, aspas, terminação e comprimento de linha, devem ser instalados obrigatoriamente, para seguir o mesmo padrão em todo o projeto, as seguintes extensões na IDE Visual Studio Code, além de uma dependência no projeto: 

* Prettier (frontend)  
* Ruff (backend)

## Tutorial de instalação:

### 1. Passo: Abra o VS Code e vá até o ícone de Extensions (Ctrl+Shift+X).   
  <img width="172" height="443" alt="image" src="https://github.com/user-attachments/assets/1e16443b-6ca9-4e54-8815-494496f1701a" />
<br/>

### 2. Passo: Pesquise e instale as extensões Ruff e Prettier:  

<img width="1474" height="538" alt="image" src="https://github.com/user-attachments/assets/b5d2e4f0-8eb2-4361-8ed9-e8e2e2ffea16" />

<br/>

<img width="1654" height="459" alt="image" src="https://github.com/user-attachments/assets/16ef7ee8-f469-4b18-97ef-c93195344077" />
<br/>
<br/>

### 3. Passo: Configurando o VS Code como "Format on Save"

Para garantir que o código seja formatado automaticamente ao salvar, precisamos ajustar as configurações globais ou do workspace.

* Pressione `Ctrl + ,` (vírgula) para abrir as **Settings**.  
* Pesquise por `Editor: Default Formatter` e certifique-se de que um formatador esteja selecionado (pode deixar o Ruff como padrão global).
<br/>

<img width="1654" height="459" alt="image" src="https://github.com/user-attachments/assets/5e87088c-68c0-46c5-b53f-a0c1032acb21" />
<br/>

* Pesquise por `Format on Save` e marque a caixa de seleção.
<br/>

<img width="1654" height="459" alt="image" src="https://github.com/user-attachments/assets/7da72b47-afe7-43e9-b5d6-61830f065db4" />
<br/>

### 4. Passo: Configuração Específica por Linguagem

Para que o VS Code saiba qual ferramenta usar em cada arquivo, adicione as seguintes linhas ao seu arquivo `settings.json` (aperte F1, digite `Open User Settings (JSON)` e tecle Enter):
<br/>

<img width="1362" height="424" alt="image" src="https://github.com/user-attachments/assets/d78035f3-0d8d-45fb-935c-d6f6a437c329" />
<br/><br/>


Cole este trecho de código:
<br/>

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "charliermarsh.ruff",
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.codeActionsOnSave": {
      "source.fixAll.ruff": "explicit",
      "source.organizeImports.ruff": "explicit"
    }
  },
  "[javascript]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[typescript]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[html]": { "editor.defaultFormatter": "esbenp.prettier-vscode" },
  "[css]": { "editor.defaultFormatter": "esbenp.prettier-vscode" }
}
```

### Dependência pre-commit:

**Automação de Padrões (obrigatório)**

Para garantir que ninguém suba código fora do padrão, utilizaremos o `pre-commit`.

Instale e rode os comandos abaixo para configurar o **pre-commit**:

```bash
pip install pre-commit
pre-commit install
```
Caso precise rodar as verificações em todos os arquivos sem fazer um commit, use: 
`pre-commit run --all-files`

Como funciona na prática?

* Você faz alterações no código (ex: esquece um ponto e vírgula no React ou deixa uma variável sobrando no Django).  
* Você digita `git commit -m "feat: minha nova funcionalidade"`.  
* O **pre-commit** entra em ação:  
  * Se estiver tudo certo: O commit é concluído.  
  * Se houver erros: Ele para o commit, mostra onde estão os erros e, em muitos casos (como o Ruff), **já corrige o arquivo para você**.  
* Se ele corrigiu algo, você só precisa dar um `git add .` novamente e tentar o commit de novo.

## Personalizando as Regras

Para todos usarem a mesma configuração, já existe no repositório um arquivo `.prettierrc` que define as seguintes regras:

**`"semi": true`**  
 Garante que todas as declarações de código em JavaScript (e outras linguagens) terminem com ponto e vírgula. Se você configurar isso como false, o Prettier não adicionará ponto e vírgula ao final das instruções.

**`"singleQuote": true`**  
 Faz com que o Prettier use aspas simples (') para strings, em vez de aspas duplas ("). Por exemplo, `"hello"` se tornaria `'hello'`.

**`"trailingComma": "all"`**  
 Define que o Prettier deve adicionar uma vírgula no final de objetos, arrays e outras estruturas que permitam múltiplos itens. A opção `"all"` garante que isso seja feito em **todas** as listas, ou seja, até no último item. 

**`"tabWidth": 4`**  
 Define o número de espaços a serem usados para cada nível de indentação (tabulação). Nesse caso, a indentação será de 4 espaços. Se fosse 2, seria usado apenas 2 espaços para cada nível de indentação.

**`"printWidth": 80`**  
 Define a largura máxima da linha antes que o Prettier quebre a linha automaticamente. Nesse caso, quando uma linha de código ultrapassar 80 caracteres, o Prettier tentará quebrá-la em várias linhas para mantê-la dentro do limite.

**`"endOfLine": "auto"`**  
 Essa configuração ajusta o tipo de quebra de linha utilizada. O valor `"auto"` instrui o Prettier a usar o tipo de quebra de linha apropriado para o sistema operacional em que o código está sendo editado. Por exemplo, no Windows, ele usaria `\r\n`, e no Linux ou macOS, ele usaria `\n`.

O repositório também contém o pyproject.toml com as seguintes configurações:

**`[tool.ruff]`**

* Define a seção principal de configuração do Ruff dentro do `pyproject.toml`.

**`line-length = 88`**

* Define o tamanho máximo de linha em 88 caracteres.  
* Isso segue o padrão popular do Black, que também usa 88 por padrão.  
* Ajuda a manter o código mais legível e consistente.

**`target-version = "py311"`**

* Indica que o código é destinado ao Python 3.11.

Isso permite ao Ruff:

* Aplicar regras compatíveis com essa versão.  
* Sugerir melhorias usando recursos mais modernos da linguagem.

**`[tool.ruff.format]`**

* Abre a seção de formatação de código do Ruff.

**`quote-style = "double"`**

* Usar aspas duplas como padrão.

## Da organização dos elementos frontend: 

Para garantir a consistência da estrutura, consulte sempre a documentação do Bootstrap e do React-Bootstrap para verificar se o que você está tentando implementar já está disponível no framework. Ademais, caso seja preciso criar uma estrutura, escolha sempre usar a de **Container\>Row\>Col** com o suporte das classes nativas do Bootstrap. Quando a personalização for necessária para um componente específico, utilize CSS inline por meio do atributo style.

## Recomendações de extensões.

Aqui estão extensões que não são obrigatórias para o desenvolvimento, mas podem ajudar ou melhorar significativamente o desenvolvimento.

### Bootstrap IntelliSense

O Bootstrap IntelliSense é uma extensão para o VS Code que automatiza a sugestão de classes do framework Bootstrap diretamente no seu código. Ele analisa seus arquivos HTML e links de CDN para oferecer autocompletar inteligente, eliminando a necessidade de memorizar nomes de classes ou consultar a documentação constantemente, o que acelera significativamente o desenvolvimento de interfaces responsivas.
<br/>

<img width="1362" height="424" alt="image" src="https://github.com/user-attachments/assets/7c1f7a57-b543-4c23-84df-74c847e0480b" />
<br/>

### Django 

A extensão Django para o VS Code, desenvolvida por Baptiste Darthenay, é a ferramenta padrão para otimizar o desenvolvimento de aplicações Python que utilizam esse framework. Ela foca principalmente na produtividade dentro dos arquivos de template e na navegação do projeto, oferecendo realce de sintaxe especializado, autocompletar para tags e filtros do Django (como `{% if %}` ou `{{ variable }}`) e trechos de código (snippets) que agilizam a escrita de estruturas comuns. Além disso, ela facilita a identificação de erros de indentação e formatação específicos da linguagem de template, integrando-se ao editor para que o desenvolvedor não precise digitar manualmente comandos repetitivos da lógica de backend nas views e templates.
<br/>

<img width="1362" height="424" alt="image" src="https://github.com/user-attachments/assets/ae1ba258-0917-4f87-8c3a-ec3e0d2ff12d" />
<br/>

### ESLint

O ESLint é uma ferramenta de análise estática que identifica e corrige problemas em códigos JavaScript e TypeScript, funcionando como um vigilante da qualidade do software. Ele analisa o seu script em busca de erros de sintaxe, bugs potenciais e violações de padrões de estilo, permitindo que você defina regras personalizadas ou adote guias populares, como o do Airbnb ou do Google. No VS Code, a extensão sinaliza esses problemas em tempo real com sublinhados coloridos e pode até corrigir erros automaticamente ao salvar o arquivo, garantindo um código mais limpo, padronizado e menos propenso a falhas antes mesmo da execução.
<br/>

<img width="1362" height="424" alt="image" src="https://github.com/user-attachments/assets/5615c88a-6780-40a8-b9fe-a7e8f105bea4" />
<br/>

### Markdown all in one

O Markdown All in One é uma extensão indispensável para o VS Code que reúne todas as ferramentas necessárias para a escrita eficiente em Markdown. Ela oferece atalhos de teclado inteligentes (como negrito e itálico), criação automática de sumários (TOC), renderização de pré-visualização em tempo real e formatação automática de listas. Além disso, a extensão facilita a manipulação de tabelas, o gerenciamento de links e permite exportar arquivos para HTML, tornando o fluxo de trabalho com documentação muito mais fluido e profissional.
<br/>

<img width="1362" height="424" alt="image" src="https://github.com/user-attachments/assets/7e1ecddc-6d68-4e23-b900-69192aed8ccb" />
<br/>

### React Bootstrap Snippets

A extensão React Bootstrap Snippets é uma ferramenta de produtividade para o VS Code que fornece uma biblioteca de atalhos rápidos para componentes do framework React Bootstrap. Em vez de digitar manualmente toda a estrutura de componentes complexos, como modais, barras de navegação ou carrosséis, você digita um prefixo curto e a extensão expande o código completo com as importações e sintaxe corretas. Ela é ideal para desenvolvedores que desejam acelerar a montagem de interfaces front-end, garantindo que a estrutura do componente siga as convenções do React (como o uso de className e componentes em PascalCase) de forma instantânea.
<br/>

<img width="1362" height="424" alt="image" src="https://github.com/user-attachments/assets/7769fe3e-b5f7-4657-a432-b637b9fdcda8" />
<br/>

### Vscode Icons

A extensão vscode-icons é uma das mais populares do VS Code para personalização visual, substituindo os ícones genéricos do editor por um conjunto vasto e detalhado de ícones específicos para cada tecnologia. Ela identifica automaticamente a extensão do arquivo ou o nome da pasta (como .js, .py, node\_modules ou src) e aplica um símbolo gráfico correspondente, o que facilita imensamente a navegação visual e a identificação rápida de arquivos em projetos complexos. Com suporte a centenas de formatos e ícones customizáveis, ela transforma a barra lateral em um ambiente muito mais intuitivo e esteticamente organizado.
<br/>

<img width="1362" height="424" alt="image" src="https://github.com/user-attachments/assets/f6c57e7c-f1c8-458f-8224-0bc7bd879624" />
<br/>
