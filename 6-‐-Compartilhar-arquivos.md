# Guia de Configuração e Gerenciamento do Servidor de Arquivos no Windows Server 2019

Bem-vindo ao guia completo sobre como configurar e gerenciar um Servidor de Arquivos no Windows Server 2019. Um Servidor de Arquivos é uma ferramenta essencial para organizar e compartilhar dados em uma rede corporativa ou doméstica.

## 1. Instalação

Para instalar o Servidor de Arquivos:

1. Abra o Dashboard do Gerenciador do Servidor (Server Manager) e clique em "Manage", depois em "Add roles and features".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-01.png)

2. Se você marcou a opção "Skip this page by default" na instalação do Servidor Web, pule a página "Before You Begin".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-02.png)

3. Selecione "Role-based or feature-based installation" na página "Installation Type" e prossiga.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-02.png)

4. Selecione o servidor na página "Server Selection" e avance.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-03.png)

5. Marque as opções relacionadas ao "File Server" e outras funcionalidades necessárias.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-04.png)

6. Após a instalação, confirme se todas foram bem-sucedidas e feche o assistente.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-05.png)

## 2. Configurando Bloqueio de Arquivos Executáveis

Para bloquear arquivos executáveis:

1. Abra o "File Server Resource Manager" no Dashboard do Gerenciador do Servidor.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-06.png)

2. Em "File Screening Management", clique em "File Screen Templates" e selecione "Block Executable Files".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-07.png)

3. Configure as opções conforme necessário, como "Active screening" e os tipos de arquivos a bloquear.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-08.png)

4. Ative a geração de relatórios se desejar.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-09.png)

5. Aplique o template a todas as telas derivadas.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-10.png)

## 3. Criando Pasta Compartilhada

Para criar uma pasta compartilhada:

1. No Dashboard, vá para "File and Storage Services" > "Shares" e inicie o assistente para criar um novo compartilhamento. Selecione "SMB Share - Advanced" e escolha o caminho da pasta a ser compartilhada.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/file-04.png)

3. Defina permissões personalizadas para administradores e usuários. Configure outras propriedades, como criptografia e gerenciamento de cotas, conforme necessário.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/file-05.png)

5. Confirme e crie o compartilhamento.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/file-06.png)

## 4. Criando Pasta de Acesso Restrito

Para criar uma pasta com acesso apenas para administradores:

1. Crie uma nova pasta compartilhada seguindo os passos anteriores.
2. Configure as permissões para permitir apenas acesso de administradores.

## 5. Adicionando Template de Bloqueio em uma Pasta

Para adicionar um template de bloqueio em uma pasta:

1. No "File Server Resource Manager", vá para "File Screening Management" > "File Screens" e inicie o assistente para criar um novo screen.
2. Defina o caminho da pasta e personalize as propriedades do template, como grupos de arquivos a serem bloqueados e geração de relatórios.
3. Salve as propriedades como um novo template, se desejar.