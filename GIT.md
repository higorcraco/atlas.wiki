### Git
  - Windows: [Baixe](https://git-scm.com/downloads) e instale o git com as opções padrão. (Windows)
  - Ubuntu/Mint: Execute o comando`sudo apt-get install git`
  - Com o `Git Bash` ou `Terminal` aberto, configure o Usuário e Senha:

  ```bash
  git config --global user.name "Nome Completo"
  git config --global user.email "seu.email@email.com"
  ```

  - Ainda com o `Git Bash` aberto, vamos configurar a SSH Key:

  ```
  mkdir ~/.ssh
  cd ~/.ssh
  ssh-keygen -t rsa -C "seu.email@email.com"
  cat ~/.ssh/id_rsa.pub
  ```

  - Copie o conteúdo do arquivo `id_rsa.pub`, e cole no campo `Key` na tela de configuração de chaves SSH do GitHub.
  - Para verificar se a configuração do SSH ficou correta execute o comando abaixo. Ao final você deve ver a mensagem `Welcome to GitLab, SEU_NOME!`

  ```
    ssh -T git@github.com
  ```