Olá, Seja bem vindo! Este é um repositório que criei para concluir um desafio de um curso de Git e Github na plataforma [DIO](https://web.dio.me). Pretendo aproveitá-lo para resumir tudo que sei a respeito do Git e do Github, além de informações relacionadas.

## O que é Git e Github

Para começar, é importante entender o que são as duas ferramentas utilizadas para controle de versão e colaboração de código:

### Git
1. **O que é**: 
	- **Sistema de controle de versões distribuído**.
	- Permite que os desenvolvedores acompanhem e gerenciem mudanças no código-fonte de um projeto ao longo do tempo, garantindo que diferentes versões de um software possam ser armazenadas e recuperadas.
2. **Função**: 
	- Facilita o trabalho em equipe, permitindo que vários desenvolvedores trabalhem simultaneamente no mesmo projeto sem conflitos.
	- Gerencia 
		- *branches* (ramificações);
		- *Commits* (alterações);
		- *Merges* (integrações).
1. **Tipo de plataforma**:
	- **Ferramenta de controle de versões** classificada como um **sistema de versionamento de código**.
		- Version Control System (VCS).
### GitHub
1. **O que é**:
	- Plataforma de hospedagem de repositórios Git na nuvem
	- Oferece uma interface web para gerenciamento de projetos Git, além de recursos como 
		- Colaboração em equipe;
		- Issues (relatório de problemas);
		- Pull requests (solicitação de integração de código);
		- Integração com outros serviços (CI/CD).
1. **Função**:
	- Hospedar repositórios Git;
	- Facilitar a 
		- colaboração;
		- revisão de código; 
	- Permitir que projetos open-source sejam compartilhados publicamente ou privados;
	- Serve como uma espécie de rede social para desenvolvedores.
1. **Tipo de plataforma**: 
	- **Plataforma de hospedagem de código e colaboração** para projetos Git.
### Em resumo...
- **Git** é uma ferramenta de controle de versão local e distribuída.
- **GitHub** é uma plataforma baseada na web para armazenar, compartilhar e colaborar em projetos Git.

## Funcionamento

Esse desenho que fiz no excalidraw explica bem o funcionamento de maneira resumida:

![image](https://github.com/user-attachments/assets/e3d38493-fdab-4903-9130-ef148dfeba29)

- Primeiro um novo repositório é criado localmente com o comando **git init** pelo git ou lá no site do github de maneira remota.
	- O git pode ser instalado [aqui](https://git-scm.com/download/win). 
		- Uma vez instalado, você só precisa criar um repositório, entrar nele, apertar o botão direito do mouse e clicar em abrir "abrir git bash aqui" para começar a brincadeira.
- Feito isso, o repositório já é criado automaticamente na **branch principal: a branch main**
- A partir daí, cada contribuinte do projeto já pode **clonar** o repositório em uma máquina afim de trabalhar no código **localmente** ou editar pelo próprio github **remotamente** através do github.dev.
- Também é possível que usuários do Github façam um **fork** se o repositório for público. Quando um fork é feito, um clone do repositório original é feito no perfil do usuário.
- Uma outra habilidade possibilitada é criação de outras **branchs** além da main. Tais branchs podem ser utilizadas para desenvolvimento paralelo, sendo muito mais seguro fazer alterações arriscadas nela do que na principal, por exemplo.
	- Isso torna possível fazer alterações drásticas sem afetar o código da main.
	- Mais branchs normalmente são criadas para correção de algum bug ou adição de recursos.
		- Bugs e necessidade de adição de recursos são descritos em **issues**, que são mensagens que podem ser escritas para que a equipe lembre de resolver algum problema.
- Quando uma branch perde o sentido de existência ela pode ser mesclada com outra branch, mas antes um **pull request** precisa ser criado. O pull request só será aceito se as alterações nas branchs não entrarem em conflito.
	- Caso dê conflito, ele deve ser eliminado antes.
- Quando o pull request é aceito o **merge**(mesclagem) pode ser efetuado.