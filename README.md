# lab-de-testes-seguros

# Laboratório de força bruta com Kali Linux e Medusa

## Sobre o projeto

Este projeto documenta um laboratório prático de auditoria de senhas utilizando Kali Linux, Medusa, Metasploitable 2 e DVWA.

Foram estudados três cenários:

- Ataque de dicionário contra o serviço FTP;
- Automação de tentativas de autenticação no DVWA;
- Password spraying contra o serviço SMB, após enumeração de usuários.

> [!CAUTION]
> Todos os testes foram realizados em máquinas virtuais próprias, intencionalmente vulneráveis e conectadas a uma rede isolada. Não execute esses procedimentos contra sistemas sem autorização expressa.

## Objetivos

- Compreender o funcionamento de ataques de força bruta;
- Utilizar o Medusa em serviços de rede;
- Criar e testar wordlists pequenas;
- Entender a diferença entre força bruta, ataque de dicionário e password spraying;
- Validar resultados sem extrapolar o escopo do laboratório;
- Identificar controles de prevenção e detecção;
- Documentar uma atividade técnica no GitHub.

## Conceitos estudados

### Força bruta

Consiste em testar diversas combinações de usuário e senha até encontrar uma credencial válida. Uma força bruta exaustiva pode testar todas as combinações possíveis.

### Ataque de dicionário

Utiliza uma lista limitada de senhas prováveis, normalmente formada por palavras comuns, padrões e credenciais conhecidas no contexto do laboratório.

### Password spraying

Testa uma quantidade pequena de senhas contra vários usuários. Diferentemente da força bruta concentrada em uma conta, essa técnica procura reduzir a quantidade de falhas consecutivas por usuário.

## Ambiente utilizado

| Componente | Finalidade |
|---|---|
| VirtualBox | Execução das máquinas virtuais |
| Kali Linux | Máquina de auditoria |
| Metasploitable 2 | Alvo vulnerável controlado |
| DVWA | Aplicação web vulnerável |
| Medusa | Testes de autenticação |
| Nmap | Descoberta e enumeração de serviços |
| SMBClient | Validação controlada de acesso SMB |
| Python | Automação didática do formulário web |

## Arquitetura do laboratório

```text
┌──────────────────────┐       Rede host-only       ┌──────────────────────┐
│ Kali Linux           │ <------------------------> │ Metasploitable 2     │
│ Máquina de auditoria │                            │ FTP, SMB e DVWA      │
└──────────────────────┘                            └──────────────────────┘
```

Exemplo de endereçamento:

| Máquina | Endereço |
|---|---|
| Kali Linux | `192.168.56.10` |
| Metasploitable 2 | `192.168.56.20` |

Os endereços acima são exemplos. Eles devem ser substituídos pelos endereços reais do laboratório.

## Configuração segura

As duas máquinas foram configuradas em uma rede **host-only**, sem exposição direta dos serviços vulneráveis à internet.

Antes dos testes, foram adotados os seguintes cuidados:

- Uso exclusivo de máquinas próprias;
- Rede separada da rede doméstica ou corporativa;
- Snapshot das VMs antes dos experimentos;
- Nenhum redirecionamento de portas no roteador;
- Wordlists pequenas para reduzir tráfego e ruído;
- Registro do endereço IP e do horário de cada teste;
- Desligamento da VM vulnerável após a atividade.

## Descoberta do ambiente

Para identificar os endereços locais:

```bash
ip addr
ip route
```

Para verificar a conectividade com o alvo:

```bash
ping -c 4 192.168.56.20
```

A enumeração foi limitada aos serviços usados no projeto:

```bash
nmap -sV -p 21,80,139,445 192.168.56.20
```

Resultado esperado:

- Porta `21/tcp`: FTP;
- Porta `80/tcp`: servidor web com DVWA;
- Portas `139/tcp` e `445/tcp`: SMB/Samba.

As versões e os resultados reais devem ser registrados na seção de evidências, sem inventar informações que não tenham aparecido no laboratório.

## Wordlists

O arquivo `wordlists/users.txt` contém apenas usuários presentes no ambiente de testes:

```text
msfadmin
user
admin
```

O arquivo `wordlists/passwords.txt` contém poucas senhas de demonstração:

```text
password
123456
admin
msfadmin
```

O arquivo `wordlists/smb-users.txt` pode ser preenchido com os usuários encontrados durante a enumeração autorizada:

```text
msfadmin
user
```

Wordlists públicas muito grandes não foram necessárias. O objetivo foi compreender o processo, e não gerar uma quantidade excessiva de tentativas.

## Cenário 1 - Ataque de dicionário em FTP

### Verificação do serviço

```bash
nmap -sV -p 21 192.168.56.20
```

### Teste com Medusa

```bash
medusa \
  -h 192.168.56.20 \
  -U wordlists/users.txt \
  -P wordlists/passwords.txt \
  -M ftp \
  -t 1 \
  -f \
  -v 6
```

Parâmetros utilizados:

| Parâmetro | Descrição |
|---|---|
| `-h` | Endereço do alvo autorizado |
| `-U` | Arquivo com nomes de usuário |
| `-P` | Arquivo com senhas |
| `-M ftp` | Módulo FTP |
| `-t 1` | Uma tarefa simultânea |
| `-f` | Interrompe após localizar uma combinação válida |
| `-v 6` | Exibe informações do teste |

O uso de apenas uma tarefa reduziu a carga sobre a VM e facilitou a análise dos registros.

### Validação

Quando o Medusa indicar uma credencial válida, ela poderá ser confirmada manualmente:

```bash
ftp 192.168.56.20
```

A validação deve se limitar ao login e, quando necessário, à listagem básica do diretório:

```text
ls
quit
```

Não é necessário alterar, excluir ou enviar arquivos.

### Resultado

Preencher depois da execução:

```text
Data e horário:
IP do alvo:
Serviço e versão:
Quantidade de usuários testados:
Quantidade de senhas testadas:
Resultado observado:
Método de validação:
Captura de tela:
```

## Cenário 2 - Tentativas no formulário do DVWA

### Preparação

1. Acessar o DVWA pelo navegador;
2. Realizar o login no laboratório;
3. Ajustar o nível de segurança para `Low`;
4. Abrir o módulo `Brute Force`;
5. Identificar o método HTTP e os nomes dos campos;
6. Copiar o cookie de sessão somente da própria sessão de laboratório.

O endereço pode variar conforme a instalação:

```text
http://192.168.56.20/dvwa/
```

### Automação didática

O script `scripts/dvwa_test.py` realiza tentativas sequenciais usando uma lista pequena de senhas.

Antes da execução, devem ser ajustados:

- Endereço do DVWA;
- Cookie `PHPSESSID`;
- Parâmetro `security`;
- Texto que identifica uma falha de autenticação.

```bash
python3 scripts/dvwa_test.py
```

O script usa intervalo entre tentativas, encerra após o primeiro resultado positivo e não implementa paralelismo.

### Resultado

```text
Data e horário:
URL testada:
Nível de segurança do DVWA:
Quantidade de tentativas:
Indicador usado para identificar falha:
Resultado observado:
Captura de tela:
```

### Limitações

Esse exemplo foi desenvolvido para fins didáticos. Aplicações reais podem utilizar:

- Tokens CSRF;
- CAPTCHA;
- JavaScript;
- Requisições JSON;
- Autenticação multifator;
- Limitação por IP ou conta;
- Respostas com conteúdo dinâmico.

## Cenário 3 - Password spraying em SMB

### Enumeração inicial

A disponibilidade do SMB pode ser verificada com:

```bash
nmap -sV -p 139,445 192.168.56.20
```

Para listar compartilhamentos que aceitem sessão anônima:

```bash
smbclient -L //192.168.56.20/ -N
```

Uma enumeração complementar, quando autorizada e disponível no Kali, pode ser executada com:

```bash
enum4linux -U 192.168.56.20
```

Somente usuários efetivamente observados no ambiente devem ser adicionados a `wordlists/smb-users.txt`.

### Password spraying com Medusa

Para testar **uma única senha** contra vários usuários:

```bash
medusa \
  -h 192.168.56.20 \
  -U wordlists/smb-users.txt \
  -p password \
  -M smbnt \
  -t 1 \
  -f \
  -v 6
```

Antes da execução, é possível consultar as opções suportadas pelo módulo instalado:

```bash
medusa -M smbnt -q
```

O nome e a compatibilidade do módulo podem variar conforme a versão do Medusa e a configuração SMB do alvo.

Para simular mais de uma rodada, cada senha deve ser testada separadamente e com intervalo entre as execuções. Isso representa melhor a lógica de password spraying do que testar uma grande lista de senhas consecutivamente em cada usuário.

### Validação

Se uma credencial for encontrada, a validação poderá ser feita listando os compartilhamentos:

```bash
smbclient -L //192.168.56.20/ -U USUARIO
```

Caso seja necessário acessar um compartilhamento específico:

```bash
smbclient //192.168.56.20/COMPARTILHAMENTO -U USUARIO
```

Após o login:

```text
ls
quit
```

A validação deve evitar modificações no conteúdo.

### Resultado

```text
Data e horário:
IP do alvo:
Versão SMB observada:
Origem dos usuários enumerados:
Senha testada:
Quantidade de contas:
Resultado observado:
Método de validação:
Captura de tela:
```

## Evidências

As capturas podem ser armazenadas em `images/` com nomes descritivos:

```text
images/
├── 01-configuracao-rede.png
├── 02-nmap-servicos.png
├── 03-medusa-ftp.png
├── 04-validacao-ftp.png
├── 05-dvwa-teste.png
├── 06-enumeracao-smb.png
└── 07-medusa-smb.png
```

Exemplo de inclusão no README:

```markdown
![Enumeração dos serviços](images/02-nmap-servicos.png)
```

Antes da publicação, as imagens devem ser revisadas para ocultar:

- Senhas que não sejam exclusivamente do laboratório;
- Cookies e tokens de sessão;
- Endereços públicos;
- Nomes reais;
- Informações do computador hospedeiro.

## Mitigações recomendadas

### Controles gerais

- Exigir senhas longas e bloquear senhas comprometidas;
- Adotar autenticação multifator;
- Aplicar limitação de tentativas;
- Implementar atraso progressivo entre falhas;
- Monitorar tentativas distribuídas entre várias contas;
- Alertar sobre falhas de autenticação anormais;
- Desativar contas e serviços desnecessários;
- Manter sistemas e serviços atualizados;
- Restringir serviços por firewall, VPN e segmentação;
- Evitar mensagens que revelem se o usuário existe.

### FTP

- Substituir FTP por SFTP ou outro protocolo protegido;
- Desativar autenticação anônima quando não for necessária;
- Restringir o acesso por rede e firewall;
- Monitorar falhas repetidas;
- Proteger credenciais em trânsito.

O FTP tradicional não protege adequadamente as credenciais durante a transmissão.

### Aplicações web

- Implementar autenticação multifator;
- Utilizar limitação por conta, IP e dispositivo;
- Adotar bloqueios temporários proporcionais;
- Utilizar CAPTCHA quando houver comportamento suspeito;
- Proteger formulários com tokens CSRF;
- Armazenar senhas com algoritmos apropriados, como Argon2id ou bcrypt;
- Registrar eventos sem armazenar senhas nos logs;
- Alertar o usuário sobre acessos e tentativas suspeitas.

### SMB

- Desabilitar SMBv1;
- Restringir as portas `139` e `445` a redes confiáveis;
- Desabilitar compartilhamentos e sessões anônimas;
- Aplicar o princípio do menor privilégio;
- Exigir autenticação moderna;
- Revisar permissões de compartilhamentos;
- Monitorar tentativas contra vários usuários.

## Indicadores defensivos

Os testes mostraram que uma defesa baseada apenas em bloqueio por usuário pode não identificar password spraying. Uma estratégia de detecção deve correlacionar:

- Muitas falhas originadas do mesmo endereço;
- Uma mesma senha provável testada em diversas contas;
- Tentativas em horários incomuns;
- Falhas seguidas por um login bem-sucedido;
- Autenticações em serviços pouco utilizados;
- Aumento repentino de eventos de falha.

## Aprendizados

O laboratório permitiu observar que:

1. Serviços antigos e senhas previsíveis aumentam significativamente o risco;
2. Wordlists pequenas e contextualizadas podem ser mais efetivas do que listas enormes;
3. Enumeração e validação são etapas distintas;
4. Resultados automáticos precisam ser confirmados com cuidado;
5. Password spraying exige detecção diferente da força bruta tradicional;
6. Segmentação, MFA, limitação e monitoramento funcionam melhor em conjunto;
7. Documentar comandos, resultados e limitações torna o experimento reproduzível.

## Dificuldades encontradas

Preencher com a experiência real:

- Configuração da rede host-only;
- Identificação dos endereços IP;
- Inicialização do DVWA;
- Configuração do cookie de sessão;
- Compatibilidade do Medusa com SMB;
- Interpretação de falsos positivos;
- Organização e tratamento das evidências.

## Conclusão

O projeto demonstrou como credenciais fracas podem ser identificadas em diferentes superfícies de autenticação. A atividade também evidenciou que a segurança não depende apenas de senhas fortes: MFA, segmentação, protocolos seguros, limitação de tentativas, atualização e monitoramento são controles complementares essenciais.

Os procedimentos apresentados devem permanecer restritos a ambientes próprios, isolados e expressamente autorizados.

## Referências

- [Kali Linux](https://www.kali.org/)
- [Medusa](https://github.com/jmk-foofus/medusa)
- [DVWA](https://github.com/digininja/DVWA)
- [Nmap](https://nmap.org/book/man.html)
- [VirtualBox](https://www.virtualbox.org/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
