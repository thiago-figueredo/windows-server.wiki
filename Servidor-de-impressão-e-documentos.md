# Instalação dos Serviços de Impressão e Documentos

Vamos agora configurar os Serviços de Impressão e Documentos no seu Windows Server 2019.

## 1. Instalação

1. Abra o Dashboard do Gerenciador do Servidor e clique em "Manage", depois em "Add roles and features".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-03.png)

2. Na página "Server Selection", escolha o servidor desejado e clique em "Next".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-04.png)

3. Em "Server Roles", marque a opção "Print and Document Services" e adicione as features necessárias. Clique em "Next".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-01.png)

4. Na página "Features", clique em "Next".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-02.png)

5. Em "Print and Document Services", clique em "Next".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-03.png)

6. Na página "Role Services", marque "Print Server" e clique em "Next".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-04.png)

7. Na página "Confirmation", clique em "Export configuration settings" para salvar as configurações, depois em "Install" para iniciar a instalação.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-05.png)

8. Após a instalação, confirme se todas foram bem-sucedidas e clique em "Close".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-06.png)

## 2. Adicionando a Primeira Impressora

1. No Dashboard do Gerenciador do Servidor, vá para "Tools" > "Print Management".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-07.png)

2. No menu lateral, vá para "Print Servers" > "{NOME-DO-SERVIDOR}" > "Printers".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-08.png)

3. Clique com o botão direito na área central e selecione "Add Printer...". Escolha o método de instalação e clique em "Next". Marque "Install a new driver" e clique em "Next".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-09.png)

4. Clique em "Windows Update" para ver mais modelos de impressoras. Selecione a marca e o modelo desejados e clique em "Next". Insira o nome da impressora e o nome de compartilhamento e clique em "Next". Confirme as informações e clique em "Next" para iniciar a instalação.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/printer-08.png)

