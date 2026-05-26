# Guia de Acesso ao Hub de Sistemas via VM no Google Cloud

Este guia descreve o processo completo para instalar o Google Cloud CLI, configurar o acesso à VM e iniciar o Hub de Sistemas.

---

## 1. Instalação do Google Cloud CLI (Windows)

Acesse a [documentação oficial](https://docs.cloud.google.com/sdk/docs/install-sdk) e escolha uma das opções abaixo:

- **Opção A:** Clique em *Download the Google Cloud CLI installer* diretamente na página.
- **Opção B:** Execute o seguinte comando no PowerShell:

```ps
(New-Object Net.WebClient).DownloadFile("https://dl.google.com/dl/cloudsdk/channels/rapid/GoogleCloudSDKInstaller.exe", "$env:Temp\GoogleCloudSDKInstaller.exe")

& $env:Temp\GoogleCloudSDKInstaller.exe
```

O instalador será aberto:

![Tela inicial do instalador](https://github.com/user-attachments/assets/8b50e5fd-3329-46a1-916b-246671a3fdff)

Clique em **Next** e depois em **I Agree** para aceitar os termos.

![Aceitação dos termos](https://github.com/user-attachments/assets/b2f30c06-a3a2-4c4e-a24f-bd7228412161)

Escolha se a instalação será para todos os usuários da máquina ou apenas para o seu usuário atual.

![Seleção de escopo da instalação](https://github.com/user-attachments/assets/cd889a7f-95f2-40eb-a230-807e002bfb95)

Selecione o diretório de instalação desejado.

![Seleção do diretório](https://github.com/user-attachments/assets/7cb189e3-5149-4643-a6d6-cb76d9d0c3ea)

Clique em **Install** e aguarde — o processo pode levar alguns minutos.

![Instalação em andamento](https://github.com/user-attachments/assets/550b6588-e907-4de3-8c2c-876d6091ba55)

Ao concluir, clique em **Next**.

![Instalação concluída](https://github.com/user-attachments/assets/f04fa9fe-a5b2-4f56-ab1a-d20ca4d3d285)

Na tela final, você pode desmarcar as duas primeiras opções caso não queira criar ícones ou atalhos na área de trabalho.

![Opções finais de instalação](https://github.com/user-attachments/assets/cd1653a3-e5ea-46cc-83ad-32caafc9b2c2)

Clique em **Finish** para encerrar o instalador.

---

## 2. Configuração Inicial do CLI

Após a instalação, o CLI será aberto automaticamente (se a opção correspondente estava marcada) ou pode ser localizado no menu de aplicativos.

Ao iniciar, o CLI exibirá a seguinte mensagem:

![Mensagem inicial do CLI](https://github.com/user-attachments/assets/14b2fd16-ad6b-40a8-865b-dc350e002d3e)

Digite `Y` e pressione **Enter** para fazer login com sua conta Google. **Anote qual conta foi utilizada** — ela será necessária nas próximas etapas.

Em seguida, o CLI perguntará se deseja criar um projeto. Digite `N` para recusar.

![Recusar criação de projeto](https://github.com/user-attachments/assets/2d6bef08-2d30-4620-8876-99cb740b4062)

Se tudo ocorreu corretamente, esta mensagem de confirmação será exibida:

![Confirmação de sucesso](https://github.com/user-attachments/assets/99472cb8-0bb5-410a-bf39-9a3d90936777)

---

## 3. Adicionando o Projeto da VM

Execute o comando abaixo para associar o projeto correto ao seu CLI:

```ps
gcloud config set project project-182f56e1-8cf8-4a6b-afe
```

Confirme com `Y` quando solicitado.

![Configuração do projeto](https://github.com/user-attachments/assets/56f8fc93-6c76-4186-a4f2-a9578ab47457)

Para verificar se o projeto foi adicionado corretamente, execute:

```ps
gcloud config get-value project
```

O ID do projeto deverá ser retornado conforme abaixo:

![Verificação do projeto](https://github.com/user-attachments/assets/6a19585b-ab85-4b8e-a2ee-f2ea5ff21440)

---

## 4. Solicitando Acesso à VM

Com o projeto configurado, você precisa solicitar permissão de acesso. Entre em contato com o grupo responsável via **Discord ou WhatsApp**, informando o **e-mail utilizado no login do gcloud**. Aguarde a confirmação de que as permissões foram concedidas antes de prosseguir.

---

## 5. Conectando-se à VM

Após receber a confirmação de acesso, execute o comando abaixo para iniciar a conexão SSH com a VM:

```ps
gcloud compute ssh hub-sistemas --zone=us-central1-b --ssh-flag="-L 5173:localhost:5173" --ssh-flag="-L 8000:localhost:8000"
```

> As flags `--ssh-flag="-L 5173:localhost:5173"` e `--ssh-flag="-L 8000:localhost:8000"` redirecionam as portas 5173 e 8000 da VM para o seu computador local.

**Primeira execução — criação do chaveiro SSH:**

Caso ainda não possua um par de chaves SSH configurado, o CLI solicitará confirmação para criá-lo. Digite `Y` para confirmar.

![Criação de chave SSH](https://github.com/user-attachments/assets/439c71ba-e3d8-442c-ad4e-8bb18e0901ea)

**Sem permissão de acesso:**

Caso as permissões ainda não tenham sido concedidas, o seguinte erro será exibido:

![Erro de permissão](https://github.com/user-attachments/assets/df876924-a194-4a2d-aa05-aa13aa941b01)

Nesse caso, entre em contato com o grupo e aguarde a liberação antes de tentar novamente.

**Conexão bem-sucedida:**

Se o acesso foi concedido corretamente, este texto será exibido no terminal:

![Conexão estabelecida](https://github.com/user-attachments/assets/e9b3b62c-78ac-42c2-b212-4d5df9871f33)

Uma janela do **PuTTY** será aberta, indicando que você já está dentro da VM:

![Janela PuTTY](https://github.com/user-attachments/assets/21c3591f-4857-4ef6-8843-f22a3be7596a)

---

## 6. Iniciando o Hub

Dentro da VM, execute o alias abaixo para subir o container do Hub:

```bash
dchub
```

![Iniciando o Hub](https://github.com/user-attachments/assets/cfa074b6-d357-4f32-89b0-64d04f309ba4)

Acesse **http://localhost:8000/** e entre como servidor. Você entrará em uma fila de espera — solicite a alguém do grupo **Discord** ou **WhatsApp** que aceite sua entrada.

Após ser aceito, você poderá rodar seu projeto normalmente. **Utilize as portas 5174 e 8001** para evitar conflitos com o Hub.

<img width="1600" height="799" alt="image" src="https://github.com/user-attachments/assets/df59c9bf-ea57-454a-8d59-f2c2e5c528cf" />

---

## Solução de Problemas

**Mensagem de "usuário já cadastrado" ao fazer login no Sistema de Eventos:**

Isso ocorre quando você já havia feito login localmente com o mesmo usuário. Para resolver:

1. Acesse o Django Admin e **delete seu usuário** do sistema de eventos.
2. Faça login novamente para recriar o usuário.
3. No Django Admin, localize seu usuário e adicione-o ao **grupo de administrador**.
4. Salve as alterações e faça logout/login novamente.
