# Configuração e Administração do Servidor DHCP no Windows Server 2019

O Serviço de Configuração Dinâmica de Hosts (DHCP) no Windows Server 2019 facilita a administração de endereços IP em sua rede. Vamos explorar como configurar e administrar o DHCP neste guia detalhado.

## 1. Instalação

Antes de começar, desative a interface de rede que estava em modo Bridge para evitar conflitos. No Painel de Controle, vá para "Network and Internet" > "Network Connections", selecione a interface de rede e clique em "Disable this network device".

1. Abra o Dashboard do Gerenciador do Servidor e clique em "Manage", depois selecione "Add roles and features".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-03.png)

2. Escolha "Role-based or feature-based installation" e clique em "Next".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-04.png)

3. Selecione o servidor e clique em "Next".


4. Marque "DHCP Server" em "Server Roles" e clique em "Next".
5. Clique em "Next" nas páginas seguintes até chegar em "Confirmation".
6. Clique em "Install" e, após a instalação, em "Complete DHCP configuration".
7. Siga o assistente e clique em "Commit" e "Close".

## 2. Adicionando Novo Escopo DHCP

1. No Dashboard do Gerenciador do Servidor, vá para "Tools" > "DHCP".
2. Clique com o botão direito em "IPv4" no menu lateral e selecione "New Scope...".
3. Siga o assistente para configurar o escopo:
   - Nome e descrição do escopo.
   - Intervalo de endereços IP, máscara de sub-rede e gateway padrão.
   - Duração do leasing e configurações de DHCP.
4. Ative o escopo ao final do assistente.

## 3. Adicionando uma Reserva DHCP

1. Na página de gerenciamento do DHCP, clique com o botão direito em "Reservations" no menu lateral.
2. Selecione "New Reservation..." e configure o nome e o endereço IP da reserva.

## 4. Visualizando as Estatísticas

1. Na página de gerenciamento do DHCP, clique com o botão direito em "IPv4" no menu lateral.
2. Selecione "Display Statistics..." para visualizar as estatísticas do servidor DHCP.

## 5. Desabilitando o DHCP

1. Na página de gerenciamento do DHCP, clique com o botão direito no escopo DHCP no menu lateral.
2. Selecione "Deactivate" e confirme a ação.

Com esses passos, você configurou e está pronto para administrar seu Servidor DHCP no Windows Server 2019.