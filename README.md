# Desafio---Simula-o-ataque-For-a-Bruta-com-Medusa-e-Kali-Linux
Implementar, documentar e compartilhar um projeto prático utilizando Kali Linux e a ferramenta Medusa, em conjunto com ambientes vulneráveis (por exemplo, Metasploitable 2 e DVWA), para simular cenários de ataque de força bruta e exercitar medidas de prevenção.

Entrega do Desafio
Configurando o ambiente: 
Para este desafio foi utilizado duas VMs (Kali Rolling (2026.3) x64 2026-10-09 e Metasploitable 2 v 2.0.0) no VirtualBox, com rede interna (host-only). (1_vm).
	Após a configuração das VMs foi executado o comando “ip a” para a descoberta dos IPs das máquinas e realizar o acesso. (2_ip-kali, 3_ip-meta).
	Efetuado teste de conectividade confirmando que ambas as VMs estão se comunicando. (4_conectividade).


Executando ataques simulados:

Força bruta em FTP:

	Efetuado etapa de enumeração para descobertas se o serviço “ftp” está ativo no host a ser atacado através do comando “nmap -sV -p 21,22,80,445,139 192.168.56.102”, onde foi constatado que o serviço “ftp” está disponível no host (5_enumeracao) e testes de conectividade na porta ftp utilizando uma senha de teste com o comando “ftp 192.168.56.102”. (6_teste_ftp).
	Após confirmação de acesso a porta ftp foi gerado duas Wordlists com os usuários e senhas para simulação do ataque, através dos comandos:
“echo -e 'user\nmsfadmin\nadmin\nroot' > users.txt”
“echo -e '123456\npassword\nqwerty\nmsfadmin' > pass.txt”

	Após a criação das Wordlists foi executado o comando “medusa -h 192.168.56.102 -U users.txt -P pass.txt -M ftp -t 6” para saber quais usuários estavam liberados para acesso a porta FTP, foi descoberto que o usuário “msfadmin” e senha “msfadmin” estavam disponíveis para acesso (7_user_ftp), efetuado testes de acesso com sucesso a porta FTP (8_ftp_sucess).

Formulário Web (DVWA):

	Utilizando a ferramenta “Medusa” do Kali Linux foi efetuado ataque de automação em formulário web na página “https://192.168.56.102/dvwa/login.php”,  (9_tela_login_DVWA). Com a página aberta foi acessado o modo desenvolvedor “F12”, na aba “Network” foi efetuado uma tentativa de acesso com um usuário desconhecido e assim poder visualizar os dados de login para configuração da ferramenta “Medusa”.
	Durante a tentativa o navegador registrou uma navegação tipo “POST”, selecionado a navegação POST e na aba lateral foi selecionado a informação “Request”, onde detectamos que as informações do formulário necessárias para o ataque são: “username”, “password” e “Login” (10_dados_formulario).
	Para esta versão da página DVWA foi necessário alterar o modo de segurança da página para “low” (11_dvwa_security), após a alteração foi verificado através do modo de desenvolvedor os cookies da página (12_cookies).
	Efetuado a descoberta dos usuários disponíveis no formulário através do comando 

“medusa -h 192.168.56.102 \                                         
  -U users.txt \
  -P pass.txt \
  -M web-form \
  -m FORM:"/dvwa/vulnerabilities/brute/" \
  -m FORM-DATA:"get?username=&password=&Login=Login" \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=fe766fec55ef14f1d68c60060026d9c8; security=low" \
  -m DENY-SIGNAL:"Username and/or password incorrect."”

	Com a resposta do comando foi descoberto que o usuário cadastrado no formulário é “admin” e a senha é “password” (13_login_formulario). Após a descoberta dos usuários cadastrados foi efetuado testes de acesso com sucesso (14_formulario_ok).


Password spraying em SMB:

	Foi efetuado verificação dos usuários cadastrados no sistema alvo utilizando a ferramenta Enum4linux, através do comando "enum4linux –a 192.168.56.102 | tee enum4_output.txt”, gerando também o arquivo para verificação dos dados requeridos (15_users_smb).
	De posse da lista dos usuários foi gerado um arquivo com os possíveis usuários mais vulneráveis de ter senhas fracas ou com padrões comuns utilizando os comandos:

“echo -e 'user\nmsfadmin\nservice' > smb_users.txt”
“echo -e 'password\n123456\nWelcome123\nmsfadmin' > senhas_spray.txt”

	Após a criação das Wordlists foi utilizado a ferramenta Medusa para o ataque com o comando:
“medusa -h 192.168.56.102 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50”
	A ferramenta Medusa retornou com usuário “msfadmin” e senha “msfadmin” (16_senha_smb), de posse destes dados foi efetuado o teste de acesso com sucesso (17_teste_smb) através do comando:

“smb_client –L // 192.168.56.102 –U msfadmin”


Conclusões:

	Diante dos testes executados podemos notar que para uma invasão básica não necessitamos de ferramentas muito poderosas, basta apenas ter um breve conhecimento das ferramentas e técnicas de ataques.
	Para a mitigação de ataques é necessário que o sistema esteja bem configurado com bloqueios de portas e serviços desnecessários, políticas de senhas fortes e principalmente conscientizar o usuário final sobre a importância da prevenção de ataques e utilização de senhas fortes.
