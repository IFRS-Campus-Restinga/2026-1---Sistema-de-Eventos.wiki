# Guia básico de conexão entre Django e React
<br/>
Na imagem temos o fluxo de um pacote de dados criado e enviado pelo React e a resposta do mesmo pacote retornando depois de passar pelo DJANGO.

<img width="936" height="716" alt="image" src="https://github.com/user-attachments/assets/97339d4a-03b6-490f-89dd-68557a2b1fdb" />

<br/>

### Objetivo
O objetivo desse guia é explicar a comunicação entre o React e Django no processo de transportar uma informação de forma simples.<br/>
O ponto de partida será do REACT com uma requisição simples.
<br/><br/>

## Atualiza ou Recebe Informação:<br/>
Evento ocorre e o React recebe uma informação que inicia a toda requisição.

<img width="591" height="268" alt="image" src="https://github.com/user-attachments/assets/e12f1ed2-c0f3-4227-b808-2c229a00bf03" />
<br/><br/>

Código Exemplo: temos uma requisição sendo iniciada pelo fetch, onde o javascript esperará sua resposta.<br/>
<img width="503" height="24" alt="image" src="https://github.com/user-attachments/assets/d5897e17-e697-4167-a0a3-a313e95f18dc" /> <br/>
Código Exemplo: Junto da função fetch as especificações do pacote são feitas(ex:o metodo da requisição será Post e usará determinado Token)
<img width="580" height="202" alt="image" src="https://github.com/user-attachments/assets/7083dd54-7c01-4e69-aecc-d754186cf467" />

## (React) Cria PayLoad JSON

Com JSON.stringify é iniciado a simplificação do objeto javascript onde o mesmo é convertido para uma versão simplificada para transporte em rede chamado de PayLoad JSON.

Observações:<br/>
JSON.stringify() não precisa ser importado pois é nativo do javascript.<br/>
No lado do Django seu Equivalente é o Django Rest Framework(DRF)

## Await Fetch
Após o objeto ser convertido em texto puro no padrão JSON(PayLoad JSON) o React dispara uma requisição HTTP para o django.

<img width="909" height="236" alt="image" src="https://github.com/user-attachments/assets/6f31a99a-1231-47bc-95ab-e0f05bfb17a8" />

## Django-cors-headers
Faz a verificação se o solicitante da requisição(no nosso caso o servidor React) está na lista de acesso autorizados(White List). <br/>
Em código no arquivo settings.py a lista "CORS_ALLOWED_ORIGINS" guarda as Origens autorizadas.<br/>
<img width="245" height="103" alt="image" src="https://github.com/user-attachments/assets/3a52f1b8-e1ad-4925-94e8-1120cb09a2a0" />

## Receber PayLoad JSON
O backend recebe o pacote de dados. Neste momento, a informação ainda é apenas um texto bruto em formato JSON.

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

Com as informações em mãos as pesquisas SQL são feitas pelo Django pelo código ORM, para ler, criar, atualizar e excluir registros.

