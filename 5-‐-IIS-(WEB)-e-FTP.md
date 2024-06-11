# Guia de Configuração do Servidor Web e FTP no Windows Server 2019

Bem-vindo ao guia completo sobre como configurar um Servidor Web, conhecido como IIS (Internet Information Service), e um Servidor FTP no Windows Server 2019. O IIS e o Servidor FTP são essenciais para hospedar sites, aplicativos web e facilitar a transferência segura de arquivos pela internet.

## Introdução

O Windows Server 2019 oferece uma plataforma robusta para implantar e gerenciar facilmente um ambiente de hospedagem web e compartilhamento de arquivos eficiente e seguro. O IIS proporciona recursos poderosos para hospedar sites dinâmicos e estáticos, enquanto o Servidor FTP permite a transferência rápida e confiável de arquivos entre clientes e servidores.

## Instalação do Servidor Web (IIS)

Para instalar o Servidor Web (IIS):

1. Abra o Dashboard do Gerenciador do Servidor e clique em "Manage", e então em "Add roles and features".
2. Siga o assistente de instalação, selecionando "Role-based or feature-based installation" e marcando "Web Server (IIS)".
3. Certifique-se de incluir as funcionalidades necessárias para o Servidor Web.
4. Após a instalação, verifique se o servidor está funcionando acessando o localhost no navegador.

## Alterando o Site Padrão do IIS

Para modificar o site padrão do IIS:

1. Abra o Gerenciador do Servidor e navegue até o "Internet Information Service (IIS) Manager".
2. Localize o "Default Web Site" e edite os arquivos conforme desejado.

## Configurações de Restrição e Filtragem

Configure as restrições de endereço IP, domínio e filtragem de requisição do IIS para garantir a segurança do servidor.

## Configuração do Servidor FTP

Para configurar o Servidor FTP:

1. Abra o "Internet Information Service (IIS) Manager" no Gerenciador do Servidor.
2. Adicione um novo site FTP e defina as opções de autenticação e permissões de acesso.
3. Verifique se o servidor está funcionando corretamente acessando-o pelo navegador ou explorador de arquivos.

## Configurações Avançadas

Ajuste as configurações de autenticação, restrição de IP e domínio, logging e filtragem de requisição do Servidor FTP conforme necessário para garantir a segurança e eficiência do serviço.

## Conclusão

Parabéns por completar este guia! Agora você está preparado para implementar e administrar um ambiente de hospedagem web e compartilhamento de arquivos no Windows Server 2019. Ao aplicar essas técnicas, você garantirá a integridade e segurança dos dados em sua rede.