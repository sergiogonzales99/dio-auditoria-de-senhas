# Auditoria de Senhas com Kali Linux

Projeto desenvolvido durante o curso de Cybersecurity da DIO, com o objetivo de entender como funcionam os ataques de força bruta e como podemos nos proteger deles.

## Preparando o ambiente

Utilizei o VirtualBox com duas máquinas virtuais, Kali Linux e Metasploitable 2. Configurei ambas em uma rede Host-Only para realizar os testes em um ambiente isolado.

![Ambiente](images/01_configuracao_de_rede.png)

## Identificando os serviços

Depois de confirmar a comunicação entre as máquinas, utilizei o Nmap para identificar as portas abertas e os serviços disponíveis.

```bash
nmap -sV -p 21,22,80,139,445 192.168.56.101
```

Encontrei serviços como FTP, SSH, HTTP e SMB.

![Nmap](images/02_resultado_nmap.png)

## FTP

Realizei uma conexão FTP para verificar o funcionamento do serviço e seu processo de autenticação.

![Conexão FTP](images/03_invadir_ftp.png)

Validei o acesso utilizando as credenciais conhecidas do laboratório.

![Login realizado com sucesso](images/04_login_sucesso.png)

## DVWA

Acessei o formulário de login do DVWA pelo Firefox no Kali Linux. Tive algumas dificuldades inicialmente, mas consegui verificar a comunicação com o servidor utilizando o curl e acessar a página.

![DVWA](images/05_formulario.png)

## SMB

Utilizei o SMBClient para verificar os compartilhamentos disponíveis na máquina vulnerável com uma credencial conhecida do laboratório.

![SMB](images/06_smb.png)

## Aprendizados

Durante as aulas, aprendi sobre o Medusa, ataques de força bruta, ataques de dicionário e password spraying.

Adicionei também um exemplo de wordlist para representar uma lista de possíveis senhas. Optei por documentar os ataques automatizados de forma teórica e realizar na prática a validação dos serviços.

## Como podemos nos proteger?

- Utilizar senhas fortes e diferentes.
- Ativar a autenticação em dois fatores.
- Limitar tentativas de login.
- Manter os sistemas atualizados.
- Monitorar acessos suspeitos.

## Conclusão

Apesar de algumas dificuldades durante a configuração das máquinas e dos testes, consegui entender melhor como os serviços de rede funcionam e como uma configuração insegura pode comprometer um sistema.

Foi uma experiência importante para colocar em prática parte do que aprendi nas aulas e entender melhor a importância da prevenção na área de cibersegurança.
