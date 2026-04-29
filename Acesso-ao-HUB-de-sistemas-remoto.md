# Guia para acesso ao hub de sistemas em uma VM por meio do Google Cloud.

## Instalação Windows
Primeiramente, acesso o [link](https://docs.cloud.google.com/sdk/docs/install-sdk). Aqui vc pode seguir dois caminhos. Clicar em **Download the Google Cloud CLI installer** na página ou executar o comando que eles disponibilizam para realizar a instalação.

Comando:
```ps
(New-Object Net.WebClient).DownloadFile("https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe", "$env:Temp\GoogleCloudSDKInstaller.exe")

& $env:Temp\GoogleCloudSDKInstaller.exe
```

Irá abrir esta janela

<img width="501" height="386" alt="image" src="https://github.com/user-attachments/assets/8b50e5fd-3329-46a1-916b-246671a3fdff" />

Clique em **next**, **I Agree**. 

<img width="490" height="388" alt="image" src="https://github.com/user-attachments/assets/b2f30c06-a3a2-4c4e-a24f-bd7228412161" />


Selecione se você quer a instalação global ou apenas para seu usuário.

<img width="497" height="379" alt="image" src="https://github.com/user-attachments/assets/cd889a7f-95f2-40eb-a230-807e002bfb95" />

Selecione o local da instalação

<img width="493" height="382" alt="image" src="https://github.com/user-attachments/assets/7cb189e3-5149-4643-a6d6-cb76d9d0c3ea" />

Clique em **Install**. O processo pode demorar um pouco. 

<img width="495" height="378" alt="image" src="https://github.com/user-attachments/assets/550b6588-e907-4de3-8c2c-876d6091ba55" />

Após instalado, clique em **next**

<img width="485" height="378" alt="image" src="https://github.com/user-attachments/assets/f04fa9fe-a5b2-4f56-ab1a-d20ca4d3d285" />

Por padrão essas opções vem marcadas. Se **não** quiser criar ícones ou atalhos, desmarque as duas primeiras opções.

<img width="490" height="380" alt="image" src="https://github.com/user-attachments/assets/cd1653a3-e5ea-46cc-83ad-32caafc9b2c2" />

Clique em **Finish**.

## Execução inicial
Agora que o CLI foi instalado, se você marcou a opção de iniciar antes de clicar em finish ele irá abrir automaticamente. Caso não tenha, procure nos seus aplicativos.

Com o CLI aberto ele irá mostrar as seguintes mensagens:

<img width="975" height="346" alt="image" src="https://github.com/user-attachments/assets/14b2fd16-ad6b-40a8-865b-dc350e002d3e" />

Digite Y e de enter. A mensagem diz respeito ao login com sua conta Google. Selecione uma conta e tenha em mente qual foi selecionada. Vai ser necessária.

Após ter feito login uma mensagem de criação de projeto aparecerá. Digite n, informando que não quer criar um projeto.

<img width="969" height="274" alt="image" src="https://github.com/user-attachments/assets/2d6bef08-2d30-4620-8876-99cb740b4062" />

A próxima mensagem será essa indicando que até aqui está tudo certo:

<img width="971" height="301" alt="image" src="https://github.com/user-attachments/assets/99472cb8-0bb5-410a-bf39-9a3d90936777" />

Agora para adicionar a VM rode o seguinte comando e na mensagem de confirmação digit y:
```ps
gcloud config set project project-182f56e1-8cf8-4a6b-afe
```

<img width="970" height="134" alt="image" src="https://github.com/user-attachments/assets/56f8fc93-6c76-4186-a4f2-a9578ab47457" />

Confirme se o projeto foi adicionado digitando:
```ps
gcloud config get-value project
```
Deve retornar o id do projeto:
<img width="961" height="45" alt="image" src="https://github.com/user-attachments/assets/6a19585b-ab85-4b8e-a2ee-f2ea5ff21440" />

Agora com o projeto adicionado é necessário contatar o grupo que você deseja ter acesso. No discord ou whatsapp informe seu email utilizado anteriormente para logar no gcloud para ganhar as permissões.

Quando informado que você teve acesso, rode o seguinte comando:
```ps
gcloud compute ssh hub --zone=us-central1-a --ssh-flag="-L 5173:localhost:5173" --ssh-flag="-L 8000:localhost:8000"
```

Este comando é o responsável por fazer a comunicação. `--ssh-flag="-L 5173:localhost:5173" --ssh-flag="-L 8000:localhost:8000` Mapeiam as portas 5173 e 8000 da VM para seu computador. 

Caso não tenha um chaveiro ssh  aparecerá essa mensagem:
<img width="959" height="186" alt="image" src="https://github.com/user-attachments/assets/439c71ba-e3d8-442c-ad4e-8bb18e0901ea" />

Confirme com y.

Caso você não tenha contatado alguém, seu email não terá permissão de acesso e mostrará essa mensagem de erro.
<img width="966" height="76" alt="image" src="https://github.com/user-attachments/assets/df876924-a194-4a2d-aa05-aa13aa941b01" />

Se tiver conseguido as permissões esse texto será exibido:

<img width="962" height="312" alt="image" src="https://github.com/user-attachments/assets/e9b3b62c-78ac-42c2-b212-4d5df9871f33" />

Uma janela do PUTTY será aberta, onde vc já terá acesso a VM.
<img width="657" height="415" alt="image" src="https://github.com/user-attachments/assets/21c3591f-4857-4ef6-8843-f22a3be7596a" />

Para iniciar o HUB rode o comando `dchub` que é um alias para subir o container do projeto hub.
<img width="644" height="139" alt="image" src="https://github.com/user-attachments/assets/cfa074b6-d357-4f32-89b0-64d04f309ba4" />

Agora acesse http://localhost:8000/ e entre como servidor. Você entrará numa fila de espera; contate alguém do grupo para aceitar você como servidor. 

Depois de aceito, você poderá rodar seu projeto normalmente. Lembre-se de rodar nas portas 5174 e 8001 para não haver conflitos com o HUB.

OBS: Caso você ja tenha rodado o HUB localmente anterioremente e tenha logado com um usuário de servidor e escolheu a mesma conta, isso fará o hub exibir uma mensagem de usuário já cadastrado. Para resolver faça o seguinte:
* Delete seu usuario do sistema de eventos no django admin.
* Faca login novamente para criar o usuario
* No Django admin encontre seu usuario e coloque-o no grupo de administrador.
* Salve e faca logout e login novamente.

