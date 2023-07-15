# Programas instalados no kali.

Neste arquivo, vou nomear todos os programas e utilitários que instalei nessa maquina, viabilizando uma possibilidade futura de reinstala-los.
Eu utilizei essa mesma maquina para realizar as certificações OSCP e DCPT.
### **1 - seclists:** Pacote com muitas wordlists
```txt
apt install seclists 
```
### **2 - Ipcalc:**  - Calcular mascara de Rede
```txt
apt install ipcalc
```
### **3 - gobuster:**  - Enumerar diretórios e arquivos
```
apt install gobuster
```
### **4 - dirsearch:**  - Enumerar diretórios e arquivos
```
apt install dirsearch
```
### **5 - rlwrap:**  - Para melhorar o shell
```
apt install rlwrap
```
### **6 - Pure-FTPd:**  - Cria um servidor FTP
```
sudo apt install pure-ftpd
```
### **7 - xsstrike:** - Script para encontrar vulnerabilidades de XSS
https://github.com/s0md3v/XSStrike
### **8 - msf-pattern_create**: 
- Quando executar esse comando, ele vai pedir para baixar e instalar, não vem como padrão nessa versão 2022.
### **9 - Crowbar:**  - Brute Force em acesso remoto
```
sudo apt install crowbar
```
###  **10 - php-curl:**  
- Precisamos desse modulo para utilizar em chamadas do curl (alguns exploits usam ele)
```
sudo apt-get install php-curl
```
**11 - powercat:**  - serve como o powershell
```
apt install powercat
```
**12 - masscan:**  - Varrer a rede (muito rápido)
```
sudo apt install masscan
```
**13 - commix:**  - Serve para automatizar CMDi (comando injection).
```
sudo apt install commix
```
**14 - Nessus:** Baixamos no site e instalamos com o dpkg.

**15 - Beef-xss:**  - Buscar por vulnerabilidades
```
sudo apt install beef-xss
```
**16 - mingw-w64:**  - Compilador de arquivos C
```
sudo apt install mingw-w64
```
**17 - duf:** - Alternativa ao df (mostra as partições)
```
apt install duf
```
**18 - shellter:**  - Evasao de antivirus
```
sudo apt install shellter
```
**19 - wine:**  -> Emulador de windows
```
apt install wine
```
**20 - veil:**  -> Evasão de antivírus ( precisa ser dado também o comando 
/usr/share/veil/config/setup.sh --force --silent) - https://github.com/Veil-Framework/Veil
```
apt -y install veil
```
**21 - rinetd:**  - Tunelamento
```
sudo apt update && sudo apt install rinetd
```
**22 - powershell-empire:** 
```
sudo apt install powershell-empire
```
**23 - Legion:** -> Programa para Enumeração

**24 - Autorun:** -> Programa para Enumeração

**25 - kerberoast:** -> Quebrar hash de tickts do AD

**26 - Joomscan:** -> Scan de sistemas joomla

**27 - WPScan:** -> Enumeração de CMS Wordpress

**28 - html2text:** -> Reenderizar textos em html

**29 - slapd:** criar um servidor LDAP não autorizado 
```
sudo apt-get update && sudo apt-get -y install slapd ldap-utils && sudo systemctl enable slapd
```
**30 - Furious:** Scan de portas 
( instalar antes o modulo libpcap com o pip) 
- Instalar também o gccgo
```
sudo apt install gccgo-go
```
- Instalar o golang 
```
sudo apt install golang-go
```
- Instalar o go
```
go install github.com/liamg/furious@latest
```
**31 - steghide:**  - Serve para estenografar arquivos
```
sudo apt-get install steghide -y 
```
**32 - foremost:** https://github.com/jonstewart/foremost - Serve para extrair dados de arquivo
**33- exiftool:**  - Extrair dados de arquivo
```
apt install exiftool
```
**34 - putty-tools:**  - Para converter chaves ssh em puttygen (windows) Conversão será feita com puttygen KEYFILE -o OUTPUT_KEY.ppk
```
sudo apt install putty-tools
```
**35 - BlooHound:** https://github.com/BloodHoundAD/BloodHound Programa para mapear rede AD - iniciar neo4j console.

**36 - Windows Exploit Suggester:** pip install wesng - Escalação de privilégio.

**37 - SSF:** https://securesocketfunneling.github.io/ssf/#download - Criar túnel entre (Tunelamento).

**38 - Hoaxshell:** https://github.com/t3l3machus/hoaxshell - Receber um shell interativo.

Plugins Instalados:
* instalei no mozilla o  **wappalyze**r -> para analise de sites
* instalei no mozilla o  **foxproxy** -> automatizar o burp Suit
* instalei no mozilla o  **cookie-editor** -> ver os cookies


## Estrutura da maquina.

Modifiquei a senha padrão de `kali` para `S3nh@`
Criei um outro usuário chamado `amaral` coloquei ele no grupo `sudors` com a senha padrao `Am@ral2022`
OBS: Agora tudo que criar será dentro de `/home/amaral`

Criei na raiz do usuario a medida que eu for criando vou atualizando este arquivo.