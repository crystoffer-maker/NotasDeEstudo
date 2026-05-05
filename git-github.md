//-------------O que é?-------------//
Git é basicamente é uma ferramenta pra controleversionamento 

salva o estado de cada arquivo na hora do versionamento

caso o arquivo nao sofra a alteraçao ele cria um link simbolico
//-------------configrurando-------------//

vc abre o CMD, shell ou PowerShell e digite : git --version

configurar o git local tambem com o seguintes comandos : 
git config --global user.name "meu nome"
git config --global user.email "seuEmail@gmail.com"

//-------------GitHub-------------//

O que é GitHub?

GitHub é um repositório remoto onde armazenamos projetos no git 

Configuração do ambiente

Para começar a programar, precisamos configurar algumas ferramentas:

Etapas principais:

1. Instalar o Git
2. Criar conta no GitHub
3. Configurar chave SSH
4. Instalar VSCode
5. Criar e clonar repositório


Verificando Git

No terminal:

bash git --version 

Se aparecer a versão  está instalado 

Configurando SSH (GitHub)

Passos:

1. Verificar se já existe chave:

bash ls -al ~/.ssh 

2. Criar nova chave:

bash ssh-keygen -t ed25519 -C "seu_email" 

3. Iniciar agente:

bash eval "$(ssh-agent -s)" 

4. Adicionar chave:

bash ssh-add ~/.ssh/id_ed25519 

5. Copiar chave:

bash clip < ~/.ssh/id_ed25519.pub 

6. Adicionar no GitHub:

- Settings → SSH and GPG keys → New SSH key

7. Testar conexão:

bash ssh -T git@github.com 

//-----------Repositorios / VScode----------//

Repositórios

- Criar repositório no GitHub
- Clonar para sua máquina
- Abrir no VSCode


 VSCode

Editor de código que usamos para programar

Atalhos:

- Ctrl + / → comentar código
- Alt + Shift + F → formatar
- Ctrl + Space → sugestões