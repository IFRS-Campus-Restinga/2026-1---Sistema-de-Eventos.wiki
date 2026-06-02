# Preparação do Repositório
O projeto utiliza a branch de desenvolvimento para novas implementações.
Clone o repositório:
```git
git clone https://github.com/IFRS-Campus-Restinga/sistemas.git
```
# Acesse a branch correta:
📌 Nota: Certifique-se de estar na branch staging antes de iniciar.
```py
git checkout staging
```

# Configuração de Ambiente (`.env`)
O sistema depende de variáveis de ambiente para conectar-se ao banco de dados e serviços de autenticação.
## Credenciais: 
O Cássio forneceu um arquivo `.env` que está disponível numa postagem no discord. 
Usando aquele arquivo mude apenas `INITIAL_ADMIN_EMAIL`.
Colar o arquivo .env aqui na pasta backend.
## Variáveis Críticas:
`INITIAL_ADMIN_EMAIL`: Insira o e-mail que você usará para o primeiro acesso administrativo.

# Inicialização via Docker
Siga a sequência de comandos para preparar o banco de dados e subir os containers.
## Gerar migrações:
```
docker compose run --rm backend python manage.py makemigrations
``` 

## Aplicar migrações:
```
docker compose run --rm backend python manage.py migrate
``` 

## Subir o sistema:
``` 
docker compose up --build
```

# HUB de Sistemas do IFRS (inicio na Fábrica de Software):
O Sistema nasceu da necessidade de informações básicas serem universais a todos os sistemas desenvolvidos no IFRS, para sistemas futuros(como o nosso) ter unicidade de dados, ao invés de cada sistema guardar as próprias informações de usuários acadêmicos e administrativos.

## Responsabilidades do “HUB de Sistemas do IFRS”:

* Autenticação (via Google e geração dos Tokens JWT/Cookies)
* Persistência centralizada de dados básicos dos usuários (perfis de alunos, professores, servidores)
* Distribuição via API de todos esses dados para os sistemas clientes (como o de Progressões e o nosso futuro sistema).

## Fluxo feliz do Login (criação/gerenciamento dos cookies JWT):  
O “Sistema de Progressões usa o middleware da “HUB de Sistemas do IFRS” para o autorizar o usuário:  

1. Cliente/Navegador faz a requisição via Axios de login com email+senha ou Google.


1. O “HUB de Sistemas do IFRS” responde enviando um pacote para o front-end com um par de cookies(access/refresh) HTTP-only.


1. O navegador guarda os cookies.


1. O back-end do “Sistema de Progressões” intercepta o pacote com o próprio middleware  
Atenção: Middleware instalado do “Sistema de Progressões” (não o middleware do HUB).


1. Daqui para frente o usuário está logado até o refresh expirar.


**Informações adicionais sobre o middleware do “Sistema de Progressões”:**  
Faz a extração do access_token da requisição, e decodifica com a chave secreta(deve ser a mesma do HUB).


Verifica se o token não está expirado(caso esteja expirado: o front percebe e via  o Axios faz uma requisição para o middleware do Hub para validar o refresh_token).
Obs: Enquanto não expira o middleware não se comunica com o HUB.


Verifica se a permissão descrita no token realmente existe na view, middleware então repassa a request recebida e libera a view do backend.


***


# Sistema de Progressões

Entender a história do Sistema de Progressões facilita o entendimento do contexto do HUB de Sistemas do IFRS.  
**Definições mais comuns (termos):**

No meio acadêmico a forma correta de se referenciar a matéria ou disciplina é o termo “componente matricular”.  
No resumo coloquei disciplina em tudo por ser mais óbvio/direto.

PPT = Progressão Parcial em Turma.  
PED = Planos de Estudos Dirigidos.

Modalidade = Existem 2 contextos:  
1. No contexto do “Aluno” se refere a se o aluno é EMI ou ProEJA;  ## 
1. No contexto de “Progressão Parcial” se refere a forma de progressão(PPT ou PED);

Coordenadores = Existem 4 contextos: 
1. No contexto de “Como Desenvolvedor” o Cássio está geralmente falando da Eliana, Ricardo e Jezer.  

1. No contexto de “Coordenador de curso” ele tem permissão para registrar e visualizar acompanhamentos para todas as progressões vinculadas ao seu curso específico.  

1. No contexto de “Grupo de Usuário”, ele é um grupo no sistema onde os usuários farão relacionamentos para ter permissões.  

1. No contexto de “Coordenação de Registros Escolares”, ele é do setor administrativo, no sistema sua função é Mudar Status do PPT de “Criada” para “Em Andamento” e depois inserir a nota final no sistema.  

## Linha do tempo (esclarecer ordem e tempo dos acontecimentos):

* **1º Fase:**  
No 1º semestre de 2024 - **Fábrica de software(Bolsa)** - Explicitamente 3 pessoas, talvez mais membros.  
Foi criado: Planejamento, Telas no FIGMA + Backlog(Similar ao nosso).  

* **2º Fase:**  
No 2º semestre de 2024 - **Dev 2** - com 8 integrantes da turma incluindo o Cássio.  

* **3º Fase:**  
Em 2025, de Maio até Dezembro - **Fábrica de software(Bolsa)** - Cássio solo, 
Desenvolveu: “Hub de Sistemas do IFRS”.  

* **4º Fase:**  
Finalizado em Dezembro de 2025 - **TCC do Cássio** - refatorar o código do “Sistema de Progressões” desenvolvido em Dev 2 aplicando boas práticas e componentização das funções do sistema, finalizou os 40% de funções não entregues e fez a integração entre o “HUB de Sistemas do IFRS” com o “Sistema de Progressões”.  

## O que é o Sistema de Progressões?

**Uma automatização para quando:**  
O aluno é reprovado em no máximo duas disciplinas, então automaticamente o aluno entra para a Progressão Parcial, como o nome indica, não é completa, ou seja o aluno não de fato “passou”, 


Com a Progressão Parcial o aluno vai para o próximo período, mas, com Pendências a serem cumpridas. 


**Quando isso é definido?**  
No conselho de classe(para EMI a cada 12 meses, para ProEJA  a cada 6 meses) os alunos que precisarão recuperar notas são definidos e associados às disciplinas que eles terão pendência no próximo período ou Plano de Estudo para o próximo período.
 
**Como serão as pendências? depende do tipo de aluno:**  
para alunos EMI: Progressão Parcial em Turma (PPT) e Planos de Estudos Dirigidos (PED).
para alunos ProEJA: Apenas Planos de Estudos Dirigidos (PED)


**Pendências na prática:**  
* Modalidade PPT(Aluno EMI): Funcionário vai matricular o aluno em turmas com disciplinas que ele reprovou.  

* Modalidade PED(Aluno EMI): O professor faz um Plano de Estudo para o aluno, pode ser separado por Trimestre.  
Exemplo: o aluno foi aprovado no primeiro trimestre, mas reprovado nos outros 2, então ele recupera apenas os outros 2, se ele rodar em todos os trimestres ele será marcado para recuperar todo o ano letivo.  

* Modalidade PED(Aluno ProEJA): O professor faz um Plano de Estudo para o aluno, pode ser separado por todo o semestre ou conteúdo parcial do semestre.
Exemplo: o aluno rodou em 2 conteúdos do semestre mas passou em todos os outros, ele pode recuperar especificamente os conteúdos que não foi aprovado.  

  Detalhes: O aluno vai ter sua forma de progressão registrada por Disciplina, ou seja, se o aluno EMI rodou em 2 disciplinas uma pode ser PPT e outra PED, a forma de recuperar é decidida pelo conselho de classe, não pelo aluno.


**Dores dos funcionários/alunos/clientes antes do sistema:**  
Todas as associações eram feitas por Excel.  
Não existia um sistema que centralizasse tudo que estava ocorrendo, logo, o acompanhamento era difícil via planilhas do Excel.



**Remoção do Eventos e nascimento do “HUD de Sistemas do IFRS”:**  
Durante o Dev 2 do Cássio, com mais 8 pessoas, o sistema fazia o gerenciamento dessa parte de registro de eventos, porém, com o tempo o sistema de eventos foi removido do “Sistema de Progressões” e movido para o “HUD de Sistemas do IFRS” (segmentação foi feita no TCC do Cássio), nesse momento nasceu a ideia do sistema que nós estamos consumindo no nosso projeto, o chamado “HUB de Sistemas do IFRS”, que o próprio "Sistema de Progressões" consome para gerenciar informações básicas do usuário.

## Tecnologias do Sistema de Progressões:
> Projeto: git e github: versionamento, armazenamento e distribuição.



### Backend(bibliotecas que não são nativas estão com *):
> Básico: Python, Django, ***Django Rest Framework** 
> Persistência de dados: SQLite.  
> Organização do Banco/Arquitetura: Padrão Django MVT (com a ressalva de que atua como API entregando JSON).  
> Autenticação: Conjunto de dependências ***FS_auth_middleware** (lida com os cookies JWT).  
> Integração Google: Biblioteca ***google-auth**  
> Geração de Relatórios/Documentos: ***WeasyPrint** (cria PDFs a partir de HTML/CSS). Requer pacote GIMP Toolkit 3 Runtime instalado no servidor.  
> Traduções: gettext (tradução de expressões e permissões em tempo de execução).

### Frontend:
> Básico: Javascript, ***React Js**, CSS3.
> Comunicação com Backend: ***Axios** (envia as requisições e anexa os cookies HTTP-only automaticamente).
> Gerenciamento de páginas/rotas: ***React-Router**
> Gerenciar Alertas/ Mensagens Dinâmicas de Ações do Usuário: ***React-Toastify** (mensagens dinâmicas de ações do usuário).

Para Rodar a aplicação entre no github:
[HUB de Sistemas do IFRS Branch Staging](https://github.com/IFRS-Campus-Restinga/sistemas/tree/staging)
