# Instalação dos Serviços de Impressão e Documentos

Vamos agora configurar os Serviços de Impressão e Documentos no seu Windows Server 2019.

## 1. Instalação

1. Abra o Dashboard do Gerenciador do Servidor e clique em "Manage", depois em "Add roles and features".
2. Na página "Server Selection", escolha o servidor desejado e clique em "Next".
3. Em "Server Roles", marque a opção "Print and Document Services" e adicione as features necessárias. Clique em "Next".
4. Na página "Features", clique em "Next".
5. Em "Print and Document Services", clique em "Next".
6. Na página "Role Services", marque "Print Server" e clique em "Next".
7. Na página "Confirmation", clique em "Export configuration settings" para salvar as configurações, depois em "Install" para iniciar a instalação.
8. Após a instalação, confirme se todas foram bem-sucedidas e clique em "Close".

## 2. Adicionando a Primeira Impressora

1. No Dashboard do Gerenciador do Servidor, vá para "Tools" > "Print Management".
2. No menu lateral, vá para "Print Servers" > "{NOME-DO-SERVIDOR}" > "Printers".
3. Clique com o botão direito na área central e selecione "Add Printer...".
4. Escolha o método de instalação e clique em "Next".
5. Marque "Install a new driver" e clique em "Next".
6. Clique em "Windows Update" para ver mais modelos de impressoras.
7. Selecione a marca e o modelo desejados e clique em "Next".
8. Insira o nome da impressora e o nome de compartilhamento e clique em "Next".
9. Confirme as informações e clique em "Next" para iniciar a instalação.
10. Após a instalação, clique em "Finish".

## 3. Testando a Instalação

1. Abra o Executar do Windows (tecla Windows + R).
2. Digite "\127.0.0.1" e clique em "OK".
3. Você verá o nome da impressora que acabou de instalar.