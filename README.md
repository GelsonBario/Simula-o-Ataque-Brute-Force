# Relatório de Teste de Intrusão: Força Bruta via SMB

## 1. Objetivo
### Este documento detalha a Prova de Conceito (PoC) de um ataque de força bruta contra o protocolo SMB (Server Message Block). O foco foi validar a comunicação entre sistemas heterogêneos (Kali Linux e Metasploitable 2) e identificar vulnerabilidades de credenciais fracas.

### 2. Topologia e Ambiente de Rede
### Para garantir o isolamento e evitar que o tráfego de ataque interferisse na rede real, utilizamos o VirtualBox em um modo de rede isolada.

### - Atacante: Kali Linux (IP: 10.0.0.1)

### - Alvo: Metasploitable 2 (IP: 10.0.0.2)

### - Modo de Rede: Rede Interna (intnet)

![Texto Alternativo](./images/img-01.png)

## 3. Procedimentos Técnicos
## 3.1. Configuração e Solução de Erros de Rede
### Inicialmente, enfrentamos o erro Network is unreachable. A solução aplicada foi a desativação do Network Manager e a configuração manual das interfaces para garantir que o "túnel" entre as máquinas estivesse ativo.

```
Bash
sudo systemctl stop NetworkManager
sudo ip addr flush dev eth0
sudo ip addr add 10.0.0.1/24 dev eth0
sudo ip link set eth0 up
```
## 3.2. Validação de Conectividade (Reconhecimento)
### Antes do ataque, validamos se o alvo estava "vivo" e se o serviço de compartilhamento de arquivos estava acessível.

### Teste de Ping:

![Texto Alternativo](./images/img-02.jpeg)

# Teste de Serviço (smbclient):
### Ao listar os compartilhamentos, confirmamos que o serviço Samba (SMBv1) estava ativo no alvo.

![Text Alternativo](./images/img-03.jpeg)

# 3.3. Estratégia de Wordlists
## Como futuros desenvolvedores, entendemos que a eficácia de um ataque depende da qualidade dos dados. Criamos dicionários (usuarios.txt e senhas.txt) contendo credenciais comuns e padrões de fábrica.

# 4. Execução do Ataque com Medusa
## Utilizamos a ferramenta Medusa com ajustes de paralelismo para garantir a compatibilidade com o protocolo antigo (SMBv1) do alvo.

## Comando final:
```
medusa -h 10.0.0.2 -U usuarios.txt -P senhas.txt -M smbnt -t 1 -n 445
```
## 4.1. Resultado da Exploração
### A ferramenta processou as combinações e retornou sucesso imediato para o usuário padrão.

![Texto Alternativo](./images/img-04.png)

# 5. Análise de Segurança (Visão ADS)
### Como desenvolvedores e analistas de sistemas, os resultados deste laboratório apontam para três falhas críticas:

### Credenciais Hardcoded/Padrão: O sistema foi invadido porque mantinha o usuário e senha msfadmin.

### Falta de Rate Limiting: O serviço SMB permitiu centenas de tentativas de login sem bloquear o IP do atacante.

### Protocolo Legado: O SMBv1 não possui os mecanismos de segurança modernos, facilitando a interceptação e o brute force.

# Recomendações:
### Implementar políticas de bloqueio de conta após 5 tentativas falhas.

### Exigir a alteração de senhas padrão no primeiro acesso.

### Monitorar logs de autenticação para detectar padrões de ataque volumétricos.

