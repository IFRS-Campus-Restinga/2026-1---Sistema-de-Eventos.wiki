Na imagem temos o fluxo de um pacote de dados criado e enviado pelo React e a resposta do mesmo pacote retornando depois de passar pelo DJANGO.

<img width="936" height="716" alt="image" src="https://github.com/user-attachments/assets/97339d4a-03b6-490f-89dd-68557a2b1fdb" />

<br/>

## Objetivo do guia.
O objetivo desse guia é explicar a comunicação entre o React e Django seguindo o fluxo de uma informação percorrendo o caminho saindo o React passando pelo Django e retornando ao React.<br/>
O ponto de partida será do REACT com uma requisição simples.
<br/><br/>

## Atualiza ou Recebe Informação:<br/>
Evento ocorre e o React recebe uma informação que inicia a toda requisição.

<img width="591" height="268" alt="image" src="https://github.com/user-attachments/assets/e12f1ed2-c0f3-4227-b808-2c229a00bf03" />
<br/><br/>

**Código Exemplo:** temos uma requisição sendo iniciada pelo fetch, onde o javascript esperará sua resposta.<br/>
<img width="503" height="24" alt="image" src="https://github.com/user-attachments/assets/d5897e17-e697-4167-a0a3-a313e95f18dc" /> <br/>
**Código Exemplo:** Junto da função fetch as especificações do pacote são feitas(ex:o metodo da requisição será Post e usará determinado Token)
<img width="580" height="202" alt="image" src="https://github.com/user-attachments/assets/7083dd54-7c01-4e69-aecc-d754186cf467" />

## (React) Cria PayLoad JSON

Com JSON.stringify é iniciado a simplificação do objeto javascript onde o mesmo é convertido para uma versão simplificada para transporte em rede chamado de PayLoad JSON.

**Observações:**<br/>
JSON.stringify() não precisa ser importado pois é nativo do javascript.<br/>
No lado do Django seu Equivalente é o Django Rest Framework(DRF)

## Await Fetch
Após o objeto ser convertido em texto puro no padrão JSON(PayLoad JSON) o React dispara uma requisição HTTP para o django.

<img width="909" height="236" alt="image" src="https://github.com/user-attachments/assets/6f31a99a-1231-47bc-95ab-e0f05bfb17a8" />

## Django-cors-headers
Faz a verificação se o solicitante da requisição(no nosso caso a aplicação React) está na lista de acesso autorizados(White List). <br/>
Em código no arquivo settings.py a lista "CORS_ALLOWED_ORIGINS" guarda as Origens autorizadas.<br/>
<img width="245" height="103" alt="image" src="https://github.com/user-attachments/assets/3a52f1b8-e1ad-4925-94e8-1120cb09a2a0" />

**Segurança em formulários:**
No settings.py é colocado <img width="245" height="29" alt="image" src="https://github.com/user-attachments/assets/29019105-c0f2-4f0a-bd4d-3c0d18109da5" /> para que cookies de segurança trafeguem entre os servidores.

View para EndPoint onde o Django Distribui o Token para o React:<br/>
<img width="472" height="47" alt="image" src="https://github.com/user-attachments/assets/d395e26f-c212-42d8-b501-1469b609885a" />

No React o estado "csrfToken" guarda o Token, a função "pegarTokenCrsf" acessa o EndPoint Django e o useEffect carrega uma vez por sessão o Token:<br/>
<img width="518" height="232" alt="image" src="https://github.com/user-attachments/assets/561e1996-e5e4-47ce-a701-7b8b6f03cce3" />


## Receber PayLoad JSON
O backend recebe o pacote de dados. Neste momento, a informação ainda é apenas um texto bruto no padrão JSON.

## Sistema de Rotas/URL
Django direciona para a rota(também chamada de EndPoint) correta onde a view é executada. <br/>

<img width="333" height="298" alt="image" src="https://github.com/user-attachments/assets/210daadf-a48d-4280-909d-8e475a5dde68" />

Exemplo em código(arquivo urls.py):  <br/>
<img width="674" height="368" alt="image" src="https://github.com/user-attachments/assets/e42cc8ed-1083-4882-bdd5-35b9aec7f037" />


## View é executada

É iniciado o processo de desserialização onde o texto simplificado é transformado em um objeto python para ser usado pelo django, além disso validações do serializer e do django(validators) são executadas.

No código temos uma view simples onde um decorator trata a informação antes de executar a view.<br/>
<img width="460" height="166" alt="image" src="https://github.com/user-attachments/assets/5f630e0a-93d7-4c38-a3df-94028e58b211" />
<br/><br/>

Observações:<br/>
Acessando o Serializer: Importamos o modulo “serializers” do framework “rest_framework” onde acessamos a classe “ModelSerializer”.<br/>
Será armazenado como dicionário no request (ex: request.data.get(“mensagem”))<br/>

## Interação com Banco por ORM:

Com as informações em mãos as pesquisas SQL são feitas pelo Django com código ORM para: ler, criar, atualizar e excluir registros.

<img width="986" height="215" alt="image" src="https://github.com/user-attachments/assets/707d3d6b-3423-42db-b670-d0f03ea243c7" />
<br/><br/>

código exemplo ORM:<br/>
<img width="264" height="40" alt="image" src="https://github.com/user-attachments/assets/fe692047-9fc0-45ad-a1f7-2973ec1a02d8" />

## (Django) Cria PayLoad JSON:

O serializer do DRF transforma a informação resultante em uma versão simplificada em texto para transporte em rede.

## (React) Receber dados em JSON:

O servidor React recebe a resposta com os dados formatados no padrão JSON.

## Leitura do PayLoad JSON

Para capturar a resposta da rede usamos o método nativo fetch do javascript ou bibliotecas externas como axios e React Query, recebendo assim o pacote de informações do Django, em seguida, para realizar a leitura de fato (desempacotar o JSON), utilizamos o método response.json().<br/><br/>
<img width="533" height="287" alt="image" src="https://github.com/user-attachments/assets/2d06f115-c087-47ee-b1aa-6c995c543219" />

No código de exemplo abaixo a variável “response” guarda os dados da resposta pura do Django e a variavel "data" recebe os dados "lidos":<br/>
completando o ciclo REACT -> DJANGO -> REACT:<br/>
<img width="492" height="39" alt="image" src="https://github.com/user-attachments/assets/a6df571f-6200-4027-9377-6867cac35b90" />


## Pontos de Confusão:
**EndPoint:** São as URLs em si, exemplo: http://localhost:8000/api/livros/Cria é um EndPoint para criar livros.<br/> 
**Padrão JSON:** o Arquivo.json é apenas um arquivo que está guardando informações com o padrão JSON, o padrão JSON é a forma de guardar informações, ele pode estar em um arquivo guardado no computador, na memoria RAM em formato de objeto, em um texto puro em rede trafegando, ele é um formato, não uma midia especifica.<br/>
**Aplicação React:** O servidor React que criamos apenas envia os dados para o navegador do usuário uma vez, depois disso ele "reage" de acordo com o que está acontecendo no momento, logo quando o Django se comunica com o React, ele está se comunicando com a aplicação no navegador e não no servidor própriamente dito React.

https://drive.google.com/file/d/1iPzwVL0kr-QHqgaEBprpWjwpk0RHa47I/view?usp=sharing