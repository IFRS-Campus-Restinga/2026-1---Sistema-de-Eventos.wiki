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