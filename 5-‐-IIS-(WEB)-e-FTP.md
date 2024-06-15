# Guia de Configuração do Servidor Web e FTP no Windows Server 2019

Bem-vindo ao guia completo sobre como configurar um Servidor Web, conhecido como IIS (Internet Information Service), e um Servidor FTP no Windows Server 2019. O IIS e o Servidor FTP são essenciais para hospedar sites, aplicativos web e facilitar a transferência segura de arquivos pela internet.

## Introdução

O Windows Server 2019 oferece uma plataforma robusta para implantar e gerenciar facilmente um ambiente de hospedagem web e compartilhamento de arquivos eficiente e seguro. O IIS proporciona recursos poderosos para hospedar sites dinâmicos e estáticos, enquanto o Servidor FTP permite a transferência rápida e confiável de arquivos entre clientes e servidores.

## Instalação do Servidor Web (IIS)

Para instalar o Servidor Web (IIS):

1. Abra o Dashboard do Gerenciador do Servidor e clique em "Manage", e então em "Add roles and features".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-01.png)

2. Siga o assistente de instalação, selecionando "Role-based or feature-based installation" e marcando "Web Server (IIS)".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-02.png)

3. Certifique-se de incluir as funcionalidades necessárias para o Servidor Web.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-03.png)

4. Após a instalação, verifique se o servidor está funcionando acessando o localhost no navegador.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-04.png)

## Alterando o Site Padrão do IIS

Para modificar o site padrão do IIS:

1. Abra o Gerenciador do Servidor e navegue até o "Internet Information Service (IIS) Manager".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-05.png)

2. Localize o "Default Web Site" e edite os arquivos conforme desejado.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-06.png)

## Configurações de Restrição e Filtragem

Configure as restrições de endereço IP, domínio e filtragem de requisição do IIS para garantir a segurança do servidor.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-07.png)

## Configuração do Servidor FTP

Para configurar o Servidor FTP:

1. Abra o "Internet Information Service (IIS) Manager" no Gerenciador do Servidor.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-08.png)

2. Adicione um novo site FTP e defina as opções de autenticação e permissões de acesso.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-09.png)

3. Verifique se o servidor está funcionando corretamente acessando-o pelo navegador ou explorador de arquivos.}

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-10.png)

## Configurações Avançadas

Ajuste as configurações de autenticação, restrição de IP e domínio, logging e filtragem de requisição do Servidor FTP conforme necessário para garantir a segurança e eficiência do serviço.