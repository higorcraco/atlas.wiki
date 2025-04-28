## 1 - Criar EC2

* Na AWS Console ➔ EC2 ➔ "Launch Instance".

* Escolha:
   * Amazon Linux 2023 ou Ubuntu 22.04.

   * Um tipo de instância pequena tipo t2.micro (grátis no Free Tier).

* Abra essas portas no Security Group:

   * 22 (SSH) — para conexão do GitHub Actions.

   * 80 (HTTP) — para seu backend/front servir APIs/páginas.

   * 443 (HTTPS) — se for usar SSL futuramente.

* Depois da criação:

   * Guarde o IP público da EC2.

   * Baixe a chave PEM (ela será usada para SSH).



## 2 - Instalar Docker na EC2


Conecte via SSH

`ssh -i seu-arquivo.pem ec2-user@seu-ip-publico`

Atualizar e instalar docker

`sudo yum update -y`

`sudo yum install docker -y`

Habilitar e iniciar o Docker

`sudo systemctl enable docker`

`sudo systemctl start docker`

(Opcional) Permitir usuário ec2-user rodar docker sem sudo

`sudo usermod -aG docker ec2-user`

Logout e login novamente se quiser testar o docker sem sudo

Testar:

`docker run hello-world`

