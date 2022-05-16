(Resetar Senha Unifi Controladora )

Passo 1 - Subir a controladora e usar os comandos para alterar a senha

Passo 2 - Baixar o MogoDB e setar comandos pelo cmd ou shell

Descobrir usuário e senha criptografada
mongo --port 27117 ace --eval "db.admin.find().forEach(printjson);"

Criptografia é um sha-512 com SALT 9Ter1EZ9$lSt6

Criando Hash em PHP

![image](https://user-images.githubusercontent.com/9101840/168616855-3855c48a-f66c-4fce-b478-b681491334ff.png)


![image](https://user-images.githubusercontent.com/9101840/168616959-7af8b7a6-f25e-43d6-b704-aa6c3df41bb6.png)

senha padrão igual a password
mongo --port 27117 ace --eval "db.admin.update( { 'name' : 'rodolfocr' }, { $set : { 'x_shadow' : '$6$9Ter1EZ9$4jCiS7zC2evEYQWdlHsRNdun.oHYmjm77kh8hENa.YtCiZFMWkAdYKwxNU.0tbnOcO7IXWX83B5W.cUxxPFvm0' } } )"


