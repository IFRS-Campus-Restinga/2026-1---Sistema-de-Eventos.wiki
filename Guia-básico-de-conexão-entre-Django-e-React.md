Na imagem temos o fluxo de um pacote de dados criado e enviado pelo React e a resposta do mesmo pacote retornando depois de passar pelo Django.

<img width="936" height="716" alt="image" src="https://github.com/user-attachments/assets/97339d4a-03b6-490f-89dd-68557a2b1fdb" />

<br/>

## Objetivo do guia.
O objetivo desse guia é explicar a comunicação entre o React e Django seguindo o fluxo de uma informação percorrendo o caminho saindo do React passando pelo Django e retornando ao React.<br/>
O ponto de partida será do **React** com uma requisição simples.
<br/><br/>

## Atualiza ou Recebe Informação:<br/>
Evento ocorre e o React recebe uma informação que inicia toda requisição.

<img width="591" height="268" alt="image" src="https://github.com/user-attachments/assets/e12f1ed2-c0f3-4227-b808-2c229a00bf03" />
<br/><br/>

**Código Exemplo:** temos uma requisição sendo iniciada pelo `fetch`, onde o JavaScript esperará sua resposta.<br/>
```js
const response = await fetch('http://localhost:8000/api/csrf/')
```
**Código Exemplo:** Junto da função `fetch` as especificações do pacote são feitas (ex: o método da requisição será `POST` e usará determinado `Token`)
```js
const cadastrarLivro = async (evento) => {
  evento.preventDefault()
  const response = await fetch('http://localhost:8000/api/livros/Cria', {
    method: 'POST',
    headers: {
     'Content-Type': 'application/json',
     'X-CSRFToken': csrfToken
    },
   body: JSON.stringfy({titulo, ano_lancamento: anoLancamento})
})

```

## (React) Cria PayLoad JSON

Com `JSON.stringify` é iniciado a simplificação do objeto JavaScript onde o mesmo é convertido para uma versão simplificada para transporte em rede chamado de PayLoad JSON.

**Observações:**<br/>
`JSON.stringify()` não precisa ser importado pois é nativo do JavaScript.<br/>
No lado do Django,o seu Equivalente é o Django Rest Framework(DRF)

## Await Fetch
Após o objeto ser convertido em texto puro no padrão `JSON(PayLoad JSON)` o React dispara uma requisição HTTP para o Django.

<img width="909" height="236" alt="image" src="https://github.com/user-attachments/assets/6f31a99a-1231-47bc-95ab-e0f05bfb17a8" />

## Django-cors-headers
Faz a verificação se o solicitante da requisição (no nosso caso, a aplicação React) está na lista de acesso autorizados (White List). <br/>
Em código no arquivo `settings.py` a lista `CORS_ALLOWED_ORIGINS` guarda as origens autorizadas.<br/>
```py
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
    "http://127.0.0.1:5173",
]
```

**Segurança em formulários:**
No `settings.py` é colocado `CORS_ALLOWED_ORIGINS = True` para que cookies de segurança trafeguem entre os servidores.

View para EndPoint onde o Django Distribui o Token para o React:<br/>
```py
def get_csrf_token(request):
    return JsonResponse({'csrfToken': get_token(request)})
```

No React o estado `csrfToken` guarda o `Token`, a função `pegarTokenCrsf` acessa o EndPoint Django e o `useEffect` carrega uma vez por sessão o Token:<br/>
```js
const [csrfToken, setCsrfToken] = useState('')
// Arrow Funciton: Carrega o csrfToken
const pegarTokenCsrf = async () => {
  const response = await fetch('http://localhost:8000/api/csrf/')
  const data = await response.json()
  setCsrfToken(data.csrfToken)
}

// Tudo aqui dentro é carregado apenas 1 vez
useEffect(() => {
  pegarTokenCsrf()
}, [])
```


## Receber PayLoad JSON
O backend recebe o pacote de dados. Neste momento, a informação ainda é apenas um texto bruto no padrão JSON.

## Sistema de Rotas/URL
Django direciona para a rota (também chamada de EndPoint) correta onde a view é executada. <br/>

<img width="333" height="298" alt="image" src="https://github.com/user-attachments/assets/210daadf-a48d-4280-909d-8e475a5dde68" />

Exemplo em código (arquivo `urls.py`):  <br/>
```py
from django.urls import path
from . import views

urlpatterns = [
    # Rota simples de informações
    path('teste/', views.teste_comunicacao),

    # Rota de segurança
    path('csrf/', views.get_csrf_token),

    # Rotas CRUD
    path('livros/ReadTodos', views.livros_list), # Leitura Todos Livros
    path('livros/Cria', views.livro_create), # Criar um Livro
    path('livros/Delete/<int:pk>', views.livro_delete), # Deleta um livro
    path('livros/Read/<int:pk>', views.livro_read), # Lê um livro
]
```


## View é executada

É iniciado o processo de desserialização, onde o texto simplificado é transformado em um objeto Python para ser usado pelo Django. Além disso, validações do serializer e do Django `validators` são executadas(devem-se programar no serializer do DRF ou na View para chamar o clean/fullclean, o mais comum é o clean dentro do serializer).
observação sobre o Forms: No Django puro, sem DRF usamos o Form para chamar o clean/fullclean, mas como estamos usando DRF para receber e enviar os pacotes do React o Form perde sua função, servindo apenas para processos internos do Django(Interface de Aministração usa Forms).

No código temos uma view simples, onde um decorator trata a informação antes de executar a view.<br/>
```py
# comportamento do Endpoint: Listar Todos Livros
@api_view(['GET'])
def livros_list(request):
    if request.method == 'GET':
        livros = Livro.objects.all()
        serializer = LivroSerializer(livros, many=True)
        return Response(serializer.data)
```
<br/>

Observações:<br/>
Acessando o Serializer: Importamos o modulo `serializers` do framework `rest_framework` onde acessamos a classe `ModelSerializer`.<br/>
Será armazenado como dicionário no request (ex: `request.data.get(“mensagem”)`)<br/>

## Interação com Banco por ORM:

Com as informações em mãos as pesquisas SQL são feitas pelo Django com código ORM para: ler, criar, atualizar e excluir registros.

<img width="986" height="215" alt="image" src="https://github.com/user-attachments/assets/707d3d6b-3423-42db-b670-d0f03ea243c7" />
<br/><br/>

código exemplo ORM:<br/>
```py
livro = Livro.objects.get(id=pk)
livro.delete()
```

## (Django) Cria PayLoad JSON:

O serializer do DRF transforma a informação resultante em uma versão simplificada em texto para transporte em rede.

## (React) Receber dados em JSON:

O servidor React recebe a resposta com os dados formatados no padrão JSON.

## Leitura do PayLoad JSON

Para capturar a resposta da rede usamos o método nativo `fetch` do JavaScript ou bibliotecas externas como `axios` e `React Query`, recebendo assim o pacote de informações do Django. Em seguida, para realizar a leitura de fato (desempacotar o JSON), utilizamos o método `response.json()`.<br/><br/>
<img width="533" height="287" alt="image" src="https://github.com/user-attachments/assets/2d06f115-c087-47ee-b1aa-6c995c543219" />

No código de exemplo abaixo, a variável `response` guarda os dados da resposta pura do Django e a variável `data` recebe os dados "lidos":<br/>
completando o ciclo REACT -> DJANGO -> REACT:<br/>
```js
const response = await fetch('http:/localhost:8000/api/csrf/')
const data = await response.json()
```


## Pontos de Confusão:
**EndPoint:** Pontos de comunicação entre o cliente (React) e o servidor (Django). 
No caso do Django, são as URLs da API em si, exemplo: http://localhost:8000/api/livros/Cria é um EndPoint para criar livros, já no React, o endpoint é a própria interface rodando no navegador do usuário/cliente, que envia e recebe esses dados.<br/> 
**Padrão JSON:** o Arquivo.json é apenas um arquivo que está guardando informações com o padrão JSON, o padrão JSON é a forma de guardar informações, ele pode estar em um arquivo guardado no computador, na memória RAM em formato de objeto, em um texto puro em rede trafegando. Ele é um formato, não uma mídia específica.<br/>
**Aplicação React:** O servidor React que criamos apenas envia os dados para o navegador do usuário uma vez, depois disso, ele "reage" de acordo com o que está acontecendo no momento. Logo, quando o Django se comunica com o React, ele está se comunicando com a aplicação no navegador e não no servidor propriamente dito React.

Projeto para exemplificar: [arquivo_projeto](https://drive.google.com/file/d/1iPzwVL0kr-QHqgaEBprpWjwpk0RHa47I/view?usp=sharing) <br/>
Observação: O projeto faz o básico corretamente, porem, não deve ser seguido como padrão para o projeto.