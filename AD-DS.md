Explore o guia completo sobre a configuração e administração do Active Directory Domain Services (AD DS) no Windows Server 2019. O AD DS é uma ferramenta essencial para a gestão eficiente de redes, fornecendo uma estrutura hierárquica segura para armazenar e disponibilizar informações sobre os objetos na rede.

## 1. Instalação

Antes de começar, desative qualquer interface de rede que esteja em modo Bridge para evitar conflitos.

1. Abra o Dashboard do Gerenciador do Servidor e selecione "Add roles and features".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-01.png)

2. Marque "Role-based or feature-based installation" e siga as etapas do assistente.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-02.png)

3. Selecione o servidor e adicione o "Active Directory Domain Services" como uma função.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-03.png)

4. Complete a instalação e siga o assistente para promover o servidor a um controlador de domínio.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-04.png)

## 2. Adicionando Novo Escopo DHCP

1. No Dashboard do Gerenciador do Servidor, acesse "Tools" > "Active Directory Sites and Services".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-05.png)

2. Crie uma nova subnet para refletir a topologia física da rede.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-06.png)

## 3. Adicionando Unidades Organizacionais

1. Acesse "Tools" > "Active Directory Users and Computers".

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-07.png)

2. Crie unidades organizacionais para organizar usuários, grupos e computadores.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-08.png)

## 4. Adicionando Usuários em uma Unidade Organizacional

1. Crie novos usuários e atribua-os a unidades organizacionais específicas.

![](https://raw.githubusercontent.com/thiago-figueredo/windows-server/master/images/iis-09.png)

Com esses passos, você estará pronto para gerenciar efetivamente o Active Directory Domain Services em sua rede. Se surgir alguma dúvida ou precisar de assistência adicional, não hesite em perguntar!