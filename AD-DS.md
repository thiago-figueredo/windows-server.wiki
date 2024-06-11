Explore o guia completo sobre a configuração e administração do Active Directory Domain Services (AD DS) no Windows Server 2019. O AD DS é uma ferramenta essencial para a gestão eficiente de redes, fornecendo uma estrutura hierárquica segura para armazenar e disponibilizar informações sobre os objetos na rede.

## 1. Instalação

Antes de começar, desative qualquer interface de rede que esteja em modo Bridge para evitar conflitos.

1. Abra o Dashboard do Gerenciador do Servidor e selecione "Add roles and features".
2. Marque "Role-based or feature-based installation" e siga as etapas do assistente.
3. Selecione o servidor e adicione o "Active Directory Domain Services" como uma função.
4. Complete a instalação e siga o assistente para promover o servidor a um controlador de domínio.

## 2. Adicionando Novo Escopo DHCP

1. No Dashboard do Gerenciador do Servidor, acesse "Tools" > "Active Directory Sites and Services".
2. Crie uma nova subnet para refletir a topologia física da rede.

## 3. Adicionando Unidades Organizacionais

1. Acesse "Tools" > "Active Directory Users and Computers".
2. Crie unidades organizacionais para organizar usuários, grupos e computadores.

## 4. Adicionando Usuários em uma Unidade Organizacional

1. Crie novos usuários e atribua-os a unidades organizacionais específicas.

## 5. Adicionando Objeto de Política de Grupo (GPO)

1. Acesse "Tools" > "Group Policy Management" e crie uma nova política de grupo para aplicar configurações aos usuários e computadores.

## 6. Concebendo Permissões para Adicionar Computadores ao Domínio

1. Atribua permissões específicas a usuários ou grupos para adicionar computadores ao domínio.

## 7. Testando AD DS em um Computador Cliente

1. Instale um sistema operacional cliente e configure-o para se juntar ao domínio do AD DS.
2. Verifique a conexão e as configurações do cliente usando o comando ipconfig.
3. Experimente acessar recursos e aplicativos para garantir que as permissões estejam corretamente configuradas.

Com esses passos, você estará pronto para gerenciar efetivamente o Active Directory Domain Services em sua rede. Se surgir alguma dúvida ou precisar de assistência adicional, não hesite em perguntar!