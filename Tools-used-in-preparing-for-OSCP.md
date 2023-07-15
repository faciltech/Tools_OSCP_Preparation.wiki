# Programas instalados no kali.

Neste arquivo, vou nomear todos os programas e utilitários que instalei nessa maquina, viabilizando uma possibilidade futura de reinstala-los.
Eu utilizei essa mesma maquina para realizar as certificações OSCP e DCPT.
### **1 - seclists:** 
> Pacote com muitas wordlists: https://github.com/danielmiessler/SecLists
```txt
apt install seclists 
```
### **2 - Ipcalc:**
>Calcular mascara de Rede: https://github.com/nmav/ipcalc
```txt
apt install ipcalc
```
### **3 - gobuster:**
>Enumerar diretórios e arquivos:https://github.com/OJ/gobuster
```
apt install gobuster
```
### **4 - dirsearch:**  
>Enumerar diretórios e arquivos:https://github.com/maurosoria/dirsearch
```
apt install dirsearch
```
### **5 - rlwrap:** 
>Para melhorar o shell: https://github.com/hanslub42/rlwrap
```
apt install rlwrap
```
### **6 - Pure-FTPd:** 
Cria um servidor FTP: https://github.com/jedisct1/pure-ftpd
```
sudo apt install pure-ftpd
```
### **7 - xsstrike:** 
>Script para encontrar vulnerabilidades de XSS: https://github.com/s0md3v/XSStrike
### **8 - msf-pattern_create**: 
- Quando executar esse comando, ele vai pedir para baixar e instalar, não vem como padrão nessa versão 2022.
### **9 - Crowbar:** 
>Brute Force em acesso remoto: https://github.com/galkan/crowbar
```
sudo apt install crowbar
```
### **10 - php-curl:**  
>Precisamos desse modulo para utilizar em chamadas do curl (alguns exploits usam ele): https://github.com/php-curl-class/php-curl-class
```
sudo apt-get install php-curl
```
**11 - powercat:** 
>Serve como o powershell: https://github.com/besimorhino/powercat
```
apt install powercat
```
**12 - masscan:**  
>Varrer a rede (muito rápido): https://github.com/robertdavidgraham/masscan
```
sudo apt install masscan
```
**13 - commix:**  
>Serve para automatizar CMDi (comando injection): https://github.com/commixproject/commix
```
sudo apt install commix
```
**14 - Nessus:** Baixamos no site e instalamos com o dpkg.

**15 - Beef-xss:**  

>Buscar por vulnerabilidades: https://github.com/beefproject/beef
```
sudo apt install beef-xss
```
**16 - mingw-w64:**  
>Compilador de arquivos C: https://github.com/mirror/mingw-w64
```
sudo apt install mingw-w64
```
**17 - duf:** 
>Alternativa ao df (mostra as partições): https://github.com/muesli/duf
```
apt install duf
```
**18 - shellter:**  
>Evasao de antivirus: https://github.com/ParrotSec/shellter
```
sudo apt install shellter
```
**19 - wine:** 
>Emulador de windows: https://github.com/wine-mirror/wine
```
apt install wine
```
**20 - veil:**  
>Evasão de antivírus ( precisa ser dado também o comando 
/usr/share/veil/config/setup.sh --force --silent) - https://github.com/Veil-Framework/Veil
```
apt -y install veil
```
**21 - rinetd:**  
>Tunelamento: https://github.com/samhocevar/rinetd
```
sudo apt update && sudo apt install rinetd
```
**22 - powershell-empire:** 
> https://github.com/EmpireProject/Empire
```
sudo apt install powershell-empire
```
**23 - Legion:** 
> Programa para Enumeração:https://github.com/GoVanguard/legion

**24 - Autorun:** 
> Programa para Enumeração: https://github.com/topics/autorun

**25 - kerberoast:** 
> Quebrar hash de tickts do AD: https://github.com/nidem/kerberoast

**26 - Joomscan:** 
> Scan de sistemas joomla: https://github.com/OWASP/joomscan

**27 - WPScan:** 
> Enumeração de CMS Wordpress: https://github.com/wpscanteam/wpscan

**28 - html2text:** 
> Reenderizar textos em html: https://github.com/aaronsw/html2text

**29 - slapd:** 
>Criar um servidor LDAP não autorizado: https://github.com/openldap/openldap
```
sudo apt-get update && sudo apt-get -y install slapd ldap-utils && sudo systemctl enable slapd
```
**30 - Furious:** Scan de portas 
>https://github.com/liamg/furious
>( instalar antes o modulo libpcap com o pip) 
>Instalar também o gccgo
```
sudo apt install gccgo-go
```
> Instalar o golang: https://github.com/go-git/go-git
```
sudo apt install golang-go
```
> Instalar o go: https://github.com/go-git/go-git
```
go install github.com/liamg/furious@latest
```
**31 - steghide:**  
>Serve para estenografar arquivos: https://github.com/StefanoDeVuono/steghide
```
sudo apt-get install steghide -y 
```
**32 - foremost:**  
>Serve para extrair dados de arquivo: https://github.com/jonstewart/foremost
**33- exiftool:**  
>Extrair dados de arquivo: https://github.com/exiftool/exiftool
```
apt install exiftool
```
**34 - putty-tools:**  
>Para converter chaves ssh em puttygen (windows) Conversão será feita com puttygen KEYFILE -o OUTPUT_KEY.ppk
>https://github.com/topics/putty-tools
```
sudo apt install putty-tools
```
**35 - BlooHound:** 
>Programa para mapear rede AD: https://github.com/BloodHoundAD/BloodHound 
```
iniciar neo4j console
```
**36 - Windows Exploit Suggester:** 
>Escalação de privilégio: https://github.com/AonCyberLabs/Windows-Exploit-Suggester
````
pip install wesng
````
**37 - SSF:**  
>Criar túnel entre (Tunelamento): https://securesocketfunneling.github.io/ssf/#download

**38 - Hoaxshell:** 
>Receber um shell interativo:https://github.com/t3l3machus/hoaxshell

Plugins Instalados:
* instalei no mozilla o  **wappalyze**r -> para analise de sites
* instalei no mozilla o  **foxproxy** -> automatizar o burp Suit
* instalei no mozilla o  **cookie-editor** -> ver os cookies

## Estrutura da maquina.

Modifiquei a senha padrão de `kali` para `S3nh@`
Criei um outro usuário chamado `amaral` coloquei ele no grupo `sudors` com a senha padrao `Am@ral2022`
OBS: Agora tudo que criar será dentro de `/home/amaral`

Criei na raiz do usuario a medida que eu for criando vou atualizando este arquivo.