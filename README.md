# DIO-BRUTE-FORCE-MEDUSA-KALI-LINUX
Laboratório prático de cibersegurança com Kali Linux, Metasploitable 2, Nmap e Medusa.
Autor: Ramon Isaias Silva

# Introdução
Nesse projeto aprendi como funciona ferramentas importantes para o profissional de cibersegurança, e aprendi os tipos de ataques.
Para fazer os testes usei máquinas virtuais, uma com o Kali linux e outra com o Metasploitable.

# Ambiente

Depois de instalar e fazer algumas configurações nas MV, foi a hora de entrar e conferir o Ip da MV do Metasploitable
```bash
usando o comando ifconfig
```
![Metasploitable](Imagens/01-Metasploitable-configurado.png)

Depois disso entrei no Kali linux e fui testar para ver se as máquinas estavam se conectando 
com o comando
```bash
ping -c 4 numero do ip
```
![Nmap](Imagens/02-Máquinas-conectadas.png)
# Prática FTP

Depois de tudo configurado e funcionando foi a hora de usar o Nmap para descobrir portar
abertas do sistema, usando o comando 

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```
![Nmap](Imagens/03-Portas-com-Nmap.png)

Depois de saber as portas abertas, fui tentar descobrir o login do FTP usando brute force baseado em dicionário,
para isso usamos o comando 

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -m FTP -t 6
```
![FTP](Imagens/04-Descobrindo-usuario-FTP.png)

Com o succes do comando da medusa conseguimos saber qual o login e senha da aplicação,
permitindo assim fazer o login.

![FTP](Imagens/05-Login-FTP.png)

# Prática BRUTE FORCE FORM

Agora vamos tentar outro brute force, só que agora contra uma aplicação de formulário também usando medusa,
para isso precisamos entrar na página que desejamos descobrir, aperta F12 e olhar a parte de network, lá
conseguimos ver o corpo da requisição, o método entre outras informações para construirmos nosso comando, 
depois de tudo isso utilizamos o comando a seguir:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -m http \
-m PAGE: '/dvwa/login.php' \
-m FORM: 'username=^USER^&password=^PASS^&Login=Login' \
-m 'Fail=Login failed' -t 6
```
![FORM](Imagens/06-Brute-force-form.png)

Depois disso se o usuario e a senha estiver dentro dessa wordlist, a medusa já vai nos retornar qual o login,
lembrando que normalmente é o primeiro 'succes' pois depois do primeiro, todos os outros vão dar tambem, por já
estar dentro do sistema.

# Prática BRUTE FORCE SMB

Agora vamos tentar a medusa também para encontrar o login de um servidor SBM, para encontrarmos possíveis nomes
de usuários e outras informações utilizamos uma ferramenta chamada enum4linux com o seguinte comando

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```
Esse arquivo txt é onde será salvo as informações geradas, depois disso é só usar a medusa com algumas wordlist
para tentar descobrir qual o login do usuario, para isso usamos o comando:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```
![SMB](Imagens/07-Descobrindo-usuario-SMB.png)

Se a medusa conseguir descobrir a partir das wordlist, é só fazer o login no servidor, com o comando:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```
![SMB](Imagens/08-Login-SMB.png)




