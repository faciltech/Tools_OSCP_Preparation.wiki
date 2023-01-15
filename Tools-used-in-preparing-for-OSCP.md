Abaixo temos o nome e os comandos utilizados para instalação.

* **1 - seclists:** apt install seclists - Pacote com muitas wordlists
* **2 - Ipcalc:** apt install ipcalc - Calcular mascara de Rede</br>
* **3 - gobuster:** apt install gobuster - Enumerar diretórios e arquivos
* **4 - dirsearch:** apt install dirsearch - Enumerar diretórios e arquivos
* **5 - rlwrap:** apt install rlwrap - Para melhorar o shell
* **6 - Pure-FTPd:** sudo apt install pure-ftpd - Cria um servidor FTP
* **7 - xsstrike:**  https://github.com/s0md3v/XSStrike -> Script para encontrar vulnerabilidades de XSS
* **8 - msf-pattern_create**: Quando executar esse comando, ele vai pedir para baixar e instalar, não vem como padrão nessa versão 2022.
* **9 - Crowbar:** sudo apt install crowbar - Brute Force em acesso remoto
* **10 - php-curl:** sudo apt-get install php-curl - Precisamos desse modulo para utilizar em chamadas do curl (alguns exploits usam ele)
* **11 - powercat:**  apt install powercat - serve como o powershell
* **12 - masscan:** sudo apt install masscan - Varrer a rede (muito rápido)
* **13 - commix:** sudo apt install commix - Serve para automatizar CMDi (comando injection)
* **14 - Nessus:** Baixamos no site e instalamos com o dpkg
* **15 - Beef-xss:** sudo apt install beef-xss - Buscar por vulnerabilidades
* **16 - mingw-w64:** sudo apt install mingw-w64 - Compilador de arquivos C
* **17 - duf:** -apt install duf - Alternativa ao df (mostra as partições)
* **18 - shellter:** sudo apt install shellter - Evasao de antivirus
* **19 - wine:** apt install wine -> Emulador de windows
* **20 - veil:** apt -y install veil -> Evasão de antivírus ( precisa ser dado também o comando /usr/share/veil/config/setup.sh --force --silent) - https://github.com/Veil-Framework/Veil
* **21 - rinetd:** - sudo apt update && sudo apt install rinetd - Tunelamento
* **22 - powershell-empire:** sudo apt install powershell-empire 
* **23 - Legion:** -> Programa para Enumeração
* **24 - Autorun:** -> Programa para Enumeração
* **25 - kerberoast:** -> Quebrar hash de tickts do AD
* **26 - Joomscan:** -> Scan de sistemas joomla
* **27 - WPScan:** -> Enumeração de CMS Wordpress
* **28 - html2texto:** -> Reenderizar textos em html
* **29 - slapd:** criar um servidor LDAP não autorizado (sudo apt-get update && sudo apt-get -y install slapd ldap-utils && sudo systemctl enable slapd)
* **30 - Furious:** Scan de portas ( instalar antes o modulo libpcap com o pip) - Instalar também o 'sudo apt install gccgo-go' e o 'sudo apt install golang-go' por fim 'go install github.com/liamg/furious@latest'
* **31 - steghide:** sudo apt-get install steghide -y  - Serve para estenografar arquivos
* **32 - foremost:** https://github.com/jonstewart/foremost - Serve para extrair dados de arquivo
* **33- exiftool:** apt install exiftool - Extrair dados de arquivo
* **34 - putty-tools:** sudo apt install putty-tools - Para converter chaves ssh em puttygen (windows) Conversão será feita com puttygen KEYFILE -o OUTPUT_KEY.ppk
* **35 - BlooHound:** https://github.com/BloodHoundAD/BloodHound Programa para mapear rede AD - iniciar neo4j console
* **36 - Windows Exploit Suggester:** pip install wesng - Escalação de privilégio
* **37 - SSF:** https://securesocketfunneling.github.io/ssf/#download - Criar túnel entre (Tunelamento)
* **38 - Hoaxshell:** https://github.com/t3l3machus/hoaxshell - Receber um shell interativo
* Plugins Instalados
* instalei no mozilla o  **wappalyze**r -> para analise de sites
* instalei no mozilla o  **foxproxy** -> automatizar o burp Suit
* instalei no mozilla o  **cookie-editor** -> ver os cookies